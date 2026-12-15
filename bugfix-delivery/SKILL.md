---
name: bugfix-delivery
description: >-
  交付飞书 Project Bug 的个人工作流：在隔离 Worktrunk worktree 中修复、验证、提交、创建
  GitLab MR，并按工作项实时流程自动流转、通知相关人员、合并和清理。
---

# Bugfix Delivery

这是一个**实时状态驱动**的 Bug 交付流程。模板、空间、状态、角色、人员、分支和 transition
都必须从当前系统返回值解析；本文中的名称只描述语义，不是固定配置。不要把某个模板、空间或
状态名称当作通用规则。

## 1. 所有权和安全边界

主 Agent 只负责：

- 确认 Bug URL、当前工作区、已有改动和隔离边界；
- 创建或复用 Worktrunk worktree；
- 在对应 worktree 的 Luvus pane 启动或复用 Pi worker；
- 通过一次不等待的 `agent send` 下发当前阶段任务。

worktree Agent 是交付 owner，负责 Bug 解析、代码修改、测试、提交/push、MR、pipeline、Meegle
评论/流转/回读、合并和清理。主 Agent 发送成功后结束本轮，不等待 worker，不轮询外部系统，
也不在主会话重复执行 worker 的工作。

worker 每次接到新阶段都必须重新读取 Bug、MR、评论、状态、角色和 transition。遇到授权、QA、
pipeline 或权限门禁时，回报 `blocked` 和下一步，不无限轮询，也不绕过门禁。

所有写操作都遵守：

- 只使用实时返回的 ID，不猜 transition、人员、字段或分支；
- 只执行当前任务明确授权，或本 skill 明确规定的自动动作；
- 自动动作只有在目标唯一、权限存在、必填项已有事实可满足时才执行；
- 多个候选、名称无法判断、必填项需要业务决策、权限错误或回读不一致时停止并回报；
- 不伪造 QA 结论，不代 QA 进入“可合并”语义的状态，不覆盖 QA 评论。

## 2. 解析 Bug 和实时流程

worker 取得原始 Bug URL 后，加载 `meegle` skill，按以下顺序解析：

```bash
meegle url decode --url "$BUG_URL" --format json
meegle auth status --format json
meegle project search --project-key "$SIMPLE_NAME" --format json
meegle user me --format json
meegle workitem get --project-key "$PROJECT_KEY" --work-item-id "$BUG_ID" \
  --fields _all --params '{"page_size":100}' --format json
```

保存标题、描述、优先级、工作项类型、报告人、当前状态、模板 id/name 和角色信息。模板只记录，
不用于选择流程。工作项类型也不等于流程模板。

状态流转前必须查询当前操作者可用的实时 transition：

```bash
meegle workflow list-state-transitions \
  --work-item-id "$BUG_ID" \
  --work-item-type "$WORK_ITEM_TYPE" \
  --user-key "$USER_KEY" \
  --project-key "$PROJECT_KEY" --format json
```

同时读取目标状态的 key/name、当前操作者角色和必填项：

```bash
meegle workflow list-state-required \
  --work-item-id "$BUG_ID" \
  --state-key "$STATE_KEY" \
  --project-key "$PROJECT_KEY" --mode unfinished --format json
```

流转只使用上述命令返回的 `transition_id`，执行后必须回读工作项确认状态。

## 3. 通用交付状态机

状态名称和 transition 名称必须使用实时返回值。下面的类别是语义分类，不是固定状态名；如果名称
无法可靠归类，停止并列出全部候选。

| 语义类别 | 识别原则 | 默认动作 |
|---|---|---|
| 工作中 | 表示开发正在处理，且不是测试等待、合入等待或完成态 | 开始处理前，唯一目标时自动进入 |
| 待验证 | 表示 MR/修复已交给测试，且尚未通过测试 | MR 创建并回读后，唯一目标时自动进入并通知下一步人员 |
| 待合入 | 表示测试已通过、等待开发合入，或等价的 QA 门禁完成态 | 只回读测试结论，不代 QA 流转 |
| 其它 | 无法确定语义，或候选互相冲突 | 停止并请求选择/确认 |

识别时优先使用 transition 的结构化字段、角色和必填项；只有 API 只返回名称时，才用名称中的
通用语义关键词判断。不要把某个项目的具体中文状态名、模板名或固定 ID 写进流程规则。

### 3.1 开始处理

worker 开始修改代码前：

1. 重新读取当前状态和可用 transition；
2. 当前状态已经是工作中、待验证或待合入语义时，不回退、不重复流转；
3. 可用目标中恰好一个工作中状态时，自动流转并回读；这一步只改状态，不评论、不 @、不改角色；
4. 没有工作中目标时继续处理；多个目标、权限错误或必填项无法由已有事实满足时停止并回报。

### 3.2 创建 MR 后交给测试

MR 创建并成功回读后，不停在“MR 已创建”：

1. 重新读取当前状态和 transition；
2. 可用目标中恰好一个待验证状态时，自动创建/更新开发侧评论并流转到该状态；
3. 评论说明 MR 已提交，请在**修复分支**上验证，尚未合入目标分支；
4. 不等待 pipeline 作为这次流转的前置条件。pipeline 仍是后续合并门禁；
5. 当前状态已经是待验证时只补齐/更新评论，不重复流转；
6. 没有待验证目标时，不凭经验补状态、不改到其它状态；多个或无法归类时停止。

此自动动作表示“MR 已提交，等待 QA 在修复分支验证”，不是“代码已经合入”。

### 3.3 QA 验收和合入

QA 的验收评论和进入待合入语义的流转由 QA 完成。开发侧继续前必须回读：

- QA 的明确通过结论；
- 当前状态属于待合入语义；
- MR、pipeline 和目标分支门禁满足；
- 当前任务明确授权合并。

开发侧不得根据口头转述代写验收结论或代 QA 流转。若没有经过待验证路径，则只有在任务明确允许、
且当前流程没有要求 QA 前置验收时，才可按“先合并后通知”处理。

满足以上条件后、真正合并前，按第 3.4 节检查 release 目标是否需要更新。

### 3.4 更新的 release 分支

合入前，若当前 MR 目标属于 release 线，先确认有没有更新的 release 分支。release 线按仓库里与当前目标
同一命名族的分支识别，不在 skill 里固化分支名。当前目标不是 release 线，或无法判断是不是 release 线时，
保持原目标，不猜测、不改道。

1. fetch 后列出该命名族的远端分支；
2. “更新”只按分支名里的版本序，取严格高于当前目标的版本；不用创建时间或最新提交时间判断；
3. 恰好一个更高版本，且它是该族当前唯一最新的 release 时：把本工单的修复分支 rebase 到该分支，将 MR
   目标改为它，再用 `--force-with-lease` 只推送这个修复分支；然后重新检查 pipeline 和合入门禁，合入这个新目标，
   不合入旧 release；
4. 没有更高版本时，仍合入原来的目标分支；
5. rebase 有冲突、版本序无法比较、最新候选不唯一、存在多条 release 线、MR 目标改不了，或推送被拒绝时
   停止并回报；不改 release 分支本身，不覆盖不属于本工单的提交；
6. rebase 能干净重放时，不重新代 QA 流转，沿用已回读的通过结论。合入评论写明原目标、新目标和 rebase 结果。

## 4. 人员通知和 @ 规则

评论中的通知对象按以下优先级确定，不能只因为某个角色名称习惯而猜人：

1. 当前任务明确点名的人；
2. 下一步状态/transition 已明确的人员：目标必填的 user/multi-user 字段、被目标状态点名且已有
   owner 的角色，或流转后回读到的新 `current_status_operator`；
3. 上述信息都没有时，Bug 报告人。

如果多个来源返回的人员集合不一致，停止并报告差异，不挑一个。多人全部通知。执行流转的开发者
不会仅因自己是当前操作者就自动成为通知对象。

每个 user key 都要通过 `meegle user search` 转换成唯一 `lark_user_id`；找不到或不唯一时停止，
不写假 mention：

```markdown
@姓名<!-- mention:{"id":"lark_user_id_<id>","cn_name":"姓名","blockType":"AT_USER_BLOCK"} -->
```

评论写入前用 `comment list` 查重。同一 MR 已有开发侧评论时更新它，否则创建。评论创建/更新后
回读确认。不要更新、覆盖或仿写 QA 评论。

## 5. 分支、worktree 和已有改动

目标分支按以下顺序确定：

1. 已有 MR 的实际 target branch；
2. 用户明确指定并确认的分支；
3. fetch 后根据当前分支和 fork-point 推断，并向用户说明依据、取得确认。

分支名称使用仓库现有规范或用户指定值，不在 skill 中固化某个分支名。目标分支不存在时停止，
不回退到其它分支。创建/复用源分支前检查本地、远端和 worktree，避免覆盖已有工作。
合入前若原目标是 release 线且已有更新的 release，按第 3.4 节改目标并 rebase；这一步不改变上面的初始目标选择。

若当前工作区有未提交修复：

1. 只为属于该 Bug 的 tracked 文件生成 patch，未跟踪文件复制到临时目录；
2. 验证副本可读且非空；
3. 只恢复已确认属于该 Bug 的文件，保护其它改动；
4. 从最新目标分支创建 worktree；
5. 在 worktree 应用 patch，回读 `git status` 和 `git diff --check`。

迁移失败时保留临时副本并停止。不要使用整仓 `restore`、无选择的 `stash` 或 `git add .`。

## 6. Luvus 派单

创建 worktree 后，全部交付操作交给该 worktree 中的 Luvus Pi。加载 `luvus` skill，使用继承的
`LUVUS_BIN_PATH`、`LUVUS_SOCKET_PATH` 和 `LUVUS_PANE_ID`：

```bash
"$LUVUS_BIN_PATH" pane list
"$LUVUS_BIN_PATH" agent start "$AGENT_NAME" --kind pi --pane "$PANE_ID" --timeout 30
"$LUVUS_BIN_PATH" agent name bugfix-lead
"$LUVUS_BIN_PATH" agent send "$AGENT_NAME" "$TASK"
```

按完整 worktree 路径定位 workspace；hook 未自动打开时执行 `luvus worktree open "$WORKTREE_PATH"`。
不要为了派单改变用户焦点，不发送原始终端按键，不带 `--wait`。

任务必须包含：

- Bug URL、当前阶段、worktree、源分支、候选目标分支；
- 已有改动、必须保留的文件、项目规则和测试要求；
- 已授权的 GitLab/Meegle 外部动作；
- 要求 worker 重新读取 Bug、当前状态、角色、人员、transition、必填项和 MR；
- 要求按本 skill 自动完成“开始处理”和“创建 MR 后交给测试”的唯一候选流转；
- 要求合入前按第 3.4 节检查：原目标是 release 且已有更新 release 时，rebase 后合入更新的 release，不合入旧 release；
- 要求 MR 关联原始 Bug，并回读 MR、pipeline、评论、状态和 Git 结果；
- 要求完成或阻塞时发送：
  `luvus agent send bugfix-lead 'done|blocked: <成果、证据、下一步>'`。

Luvus/Pi 无法启动时停止并报告，不静默回退到主会话直接操作；只有用户明确同意才更换路径。

## 7. MR、合并和清理门禁

MR 描述必须包含原始 Bug 链接、根因、改动和实际验证。worker 必须回读确认：

- source/target 是实际值；
- MR 已关联 Bug；
- source commit 已推送；
- pipeline 和 MR 可合并条件符合当前流程；
- worktree 干净。

合并必须同时满足：任务明确授权、GitLab 门禁满足、且当前流程要求的 QA/状态门禁已回读通过。合并前先按第 3.4 节
处理 release 目标。若目标已更新，回读确认 MR target、修复分支和 pipeline 都指向新 release 后才合并；此时以 rebase 后的
提交为准，不再用 rebase 前的 source commit 判断是否已合入。合并后 fetch 实际合入的目标分支，确认该提交已进入该分支，
并取得真实 merge commit。随后只执行当前阶段允许的合入记录、通知或流转；目标分支名称不决定飞书状态。

清理必须在本阶段授权的评论/流转已回读成功、worktree 无未提交改动、无未推送提交后进行：

```bash
wt remove "$SOURCE_BRANCH"
```

删除本地分支、远端分支或其它残留需要单独授权。目标分支非 Worktrunk 默认分支时，不因 worktree
移除成功就假定本地分支已删除。

## 8. 评论模板

模板只提供结构，所有状态、分支、人员和链接使用实时值。

### MR 提交待验证

```markdown
## 修复待验证

@<按第 4 节确定的人员> MR 已提交，请在修复分支 `<SOURCE_BRANCH>` 上验证。

- Bug：<BUG_URL>
- MR：<MR_URL>
- 修复分支：`<SOURCE_BRANCH>`
- 目标分支：`<TARGET_BRANCH>`
- 下一状态：`<实时目标状态名>`
- 根因：<一句话>
- 修复：<改动摘要>
- 验证：<实际命令及 pipeline 状态>

MR 尚未合入目标分支，请先在修复分支验证。
```

### 合入后通知

```markdown
## 修复已合入

@<按第 4 节确定的人员> 修复已合入 `<TARGET_BRANCH>`，请回归验证。

- Bug：<BUG_URL>
- MR：<MR_URL>
- Merge commit：`<MERGE_COMMIT>`
- 原目标分支：`<OLD_TARGET_BRANCH>`（仅第 3.4 节改过目标时写）
- Rebase：`<NEW_RELEASE_BRANCH>`（仅发生 rebase 时写）
- 根因：<一句话>
- 修复：<改动摘要>
- 验证：<实际命令、pipeline 与合入验证>
```

## 9. 最终回报

worker 主动回报必须包含：所走路径、Bug 当前状态、可用 transition、评论及 @ 对象、MR、source/merge
commit、实际目标分支、若按第 3.4 节改过目标则写明原 release 与新 release、pipeline、worktree/分支结果、清理结果和残留项。状态未变或流程停止时，写明
实时候选、缺失证据和下一步。主 Agent 只转述 worker 回报，并按用户下一条指令继续派单。
