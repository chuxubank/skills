---
name: bugfix-delivery
description: >-
  交付飞书 Project Bug 的个人工作流。用于分析或接管已修复 Bug、用 Worktrunk
  创建独立分支/worktree，并强制通过 Luvus pane 中的 Pi 完成后续修复、验证、提交、
  GitLab MR、Bug 评论与状态流转、合并和清理。用户说“走一下 Bug 流程”“已修复但没建
  wt/分支”“QA 已验收，检查门禁后合并、补充合入记录、移除 wt”时使用。
---

# Bugfix Delivery

完成飞书 Bug 从代码到 GitLab、测试和回归的交付闭环。分支、目标分支、空间、人员、
状态和 transition ID 全部从当前事实解析；示例中的变量均为占位符。交付路径只按可流转选项分流；
飞书状态的下一步只按第 6 节判定。

## 所有权：主 Agent 只派单

主 Agent 只负责建立或复用安全的 Worktrunk worktree、把已有修复迁入、在该 worktree 启动或
复用一个 Luvus Pi agent，并通过一次无等待 `agent send` 下发完整阶段任务。发送成功后立即结束
当前轮次，不等待 worker、不轮询 pipeline/QA/MR，也不自行操作 GitLab、Meegle 评论或状态。

worktree Agent 是交付 owner，负责解析当前状态和可流转选项、修改和验证代码、提交/push、创建或更新
MR、检查 pipeline 和 QA 门禁、合并、Meegle 评论与状态流转、回读验收以及获授权后的清理。
每次只执行用户已授权的阶段；遇到 pipeline、QA、合并授权或其它外部门禁时，向主 Agent 报告
当前成果、阻塞条件和下一条建议指令后保持现场，不用主 Agent 在线等待。用户之后推进流程时，
主 Agent 只把下一阶段任务发送给同一 worktree Agent；worker 必须重新读取实时状态再继续。

## 按可流转选项分流

不要用模板 ID、模板名称或空间里的习惯叫法选择路径。名称里出现 CB3、默认或其它字样，都不代表
该走哪条交付路径。`work_item_attribute.template` 的 `id` 和 `name` 只记在回报里。工作项类型
`bug` 不是管理类型，也不能用来分流。

分流只看两件实时事实：工作项当前状态名称，以及 `workflow list-state-transitions` 返回给当前
操作者的目标状态名称。命令失败、权限错误或名称缺失时停止，并回报原始结果；不根据模板猜测路径。

用返回文案的子串分类，不把某一个模板的状态名写死：

| 类别 | 判定 | 开发侧能做的 |
|---|---|---|
| 待验收 | 包含「待验证」或「待验收」，且不包含「待合入」「已合入」 | 只有它是当前唯一已授权候选时，才可流转到该状态 |
| 待合入 | 包含「待合入」，且不包含「待验证」「待验收」 | 只回读。这是测试验收后的状态，不代写验收结论，也不执行进入该状态的流转 |

名称里有「验证」或「验收」，但两类都不符合，或两类同时符合时，停止并列出当前状态和全部
transition。不要把它当成待验收，也不要改走先合并。

MR 与 pipeline 就绪后，在评论、流转或合并之前按下面的顺序只进入一条路径。用户每次推进阶段时
重新读取；上一次的路径不能代替这次的实时选项。

1. **无法分类**：当前状态或任一可用目标落在上面的停止条件里。停下并回报，不评论、不流转、不合并。
2. **待验收目标多于一个**：停下并回报全部选项，不挑选。
3. **当前状态已是待合入**：不再发合并前的待验收评论。只有已回读到测试的通过结论，才进入合并门禁。
4. **当前状态已是待验收**：等待测试。开发侧只回读评论和状态；即使还有其它 transition，也不主动离开
   该状态。测试负责验收结论和流转到待合入。用户之后明确点名一个非待合入目标时，才重新按第 6 节判断。
5. **恰好一个待验收目标**，且当前状态不是待验收、也不是待合入：走合并前验收。可用列表里的待合入目标
   排除出开发侧候选，回报里写明排除原因。
6. **其余情况**：当前状态和全部可用目标都没有待验收、待合入语义。走先合并再通知。

### 合并前验收

1. **交给测试**：按第 6 节评论 @ 测试。本阶段授权流转目标只是那个实时返回的待验收状态；它是唯一
   已授权候选时才流转。MR 不合并。
2. **等待测试**：测试记录验收结论并流转到待合入状态。开发侧不代替测试写结论或执行该流转。
3. **待合入之后**：重新回读评论、当前状态和可用 transition。只有测试已留下通过结论，且当前状态
   属于待合入，才可以在取得合并授权后合并。验证 source commit 已进入 `origin/$TARGET_BRANCH`。
   合并后只按第 6 节补充开发侧合入记录，再按授权清理。合入不是另一次流转的授权。

### 先合并再通知

1. **MR 就绪**：Worktrunk worktree、Luvus Pi 修复与验证、提交、MR 和 pipeline 门禁。
   此时不在 Bug 下评论、不 @ 测试、不修改 Bug 状态。
2. **合入后通知**：取得合并授权后合并 MR，验证 source commit 已进入
   `origin/$TARGET_BRANCH`，并记下真实 merge commit。合入验证通过后才可按第 6 节评论 @ 测试，
   文案使用实际目标分支。是否流转由第 6 节分开判定，合入本身不指定下一个状态。
3. **清理**：本阶段授权的评论与流转都已回读成功后，按授权移除 worktree。流转停住时不清理。

## 1. 派单要求：由 worktree Agent 解析 Bug

主 Agent 向 worktree Agent 传入原始 Bug URL；worker 加载 `meegle` skill，执行 URL decode、
Auth Guard 和工作项查询：

```bash
meegle url decode --url "$BUG_URL" --format json
meegle auth status --format json
meegle project search --project-key "$SIMPLE_NAME" --format json
meegle workitem get --project-key "$PROJECT_KEY" --work-item-id "$BUG_ID" \
  --fields _all --params '{"page_size":100}' --format json
```

worktree Agent 保存 Bug 标题、描述、优先级、当前状态、工作项类型、报告人，以及
`work_item_attribute.template.id/name`。模板只作记录。不要从标题、目标分支、模板名或工作项类型
选择交付路径；每个阶段都用当前状态和 `workflow list-state-transitions` 按上面的规则分流。
默认以**报告人作为测试人员**；用户显式指定测试人员时使用指定人员。只有流程到达 @ 测试的阶段时，
才通过 `meegle user search` 将 user_key 转换成 `lark_user_id`，供评论中的真实 @ mention 使用。

## 2. 主 Agent 只确认隔离边界

主 Agent 检查当前工作区、现有 worktree 和分支，只为安全迁移与派单确定目标位置。若多个改动
混在一起，先明确哪些文件属于 Bug。保护其它改动，不使用整仓 restore、stash 或 `git add .`。
GitLab MR 查询、目标分支最终校验和后续业务判断交给 worktree Agent；主 Agent 仅在创建
worktree 前按以下顺序提供候选目标分支：

1. 已有 MR：使用 MR 的 target branch。
2. 用户明确指定：复述并确认；具体 release 分支需要二次确认。
3. 未指定：fetch 后根据当前分支和 fork-point 推断，展示依据并取得确认。

目标分支不存在时停止派单，不回退到其它分支。源分支按 Bug 内容生成
`fix/<topic>-<bug-id>`，先检查本地、远端和 worktree，存在时复用。

## 3. 安全迁移已有修复

当前工作区已有未提交修复时：

1. 对该 Bug 的 tracked 文件生成 binary patch；未跟踪文件复制到临时目录。
2. 验证临时副本可读且非空。
3. 只恢复属于该 Bug 的源文件，让原工作区恢复到迁移前的其它状态。
4. 从最新目标分支创建 Worktrunk worktree：

```bash
git fetch origin "$TARGET_BRANCH" --prune
wt switch --create "$SOURCE_BRANCH" --base "origin/$TARGET_BRANCH" \
  --no-cd --format json
```

5. 在新 worktree 应用 patch/复制文件，回读 `git status` 和 `git diff --check`。

迁移失败时保留临时副本并停止，确保修复不会从两个位置同时丢失。

若尚未修复，跳过 patch 迁移；仍先创建 Worktrunk worktree，再进入 Luvus。

## 4. Luvus 异步接管

Worktrunk 创建完成后，全部交付操作必须由该 worktree 中的 Luvus Pi agent 执行，包括 Bug
解析、代码修改、排查、测试、提交、push、MR、pipeline 门禁、合并、Meegle 评论/流转/回读和
清理。主 Agent 不继续直接执行这些操作。

加载 `luvus` skill。位于 Luvus 中时必须使用继承的 `LUVUS_BIN_PATH`、
`LUVUS_SOCKET_PATH` 和 `LUVUS_PANE_ID`，不换用其它 session 或 PATH 中的客户端。

1. 用 `luvus workspace list` 按**完整 worktree 路径**定位 workspace。
2. Worktrunk hook 未自动打开时，执行 `luvus worktree open "$WORKTREE_PATH"`，再回读列表。
3. 在该 workspace 的空闲 shell pane 启动或复用命名 Pi。不要为了派单改变用户焦点：

```bash
"$LUVUS_BIN_PATH" pane list
"$LUVUS_BIN_PATH" agent start "$AGENT_NAME" --kind pi --pane "$PANE_ID" --timeout 30
```

4. 主 Agent 先给自己命名，再用**不带 `--wait`** 的 `agent send` 传递完整阶段任务，不发送原始
   终端按键：

```bash
"$LUVUS_BIN_PATH" agent name bugfix-lead
"$LUVUS_BIN_PATH" agent send "$AGENT_NAME" "$TASK"
```

   任务必须包含：
   - Bug URL、当前用户请求的阶段和已授权外部动作；
   - worktree、源分支、候选目标分支；
   - 已有改动和必须保留的文件；
   - 项目规则、相关测试与禁止的副作用；
   - 要求 worker 自行读取 Bug 标题、描述、报告人、当前状态、角色、可用 transition 和必填字段；
     模板 id/name 只记录，不用于选择路径；
   - 要求 worker 自行执行 GitLab 与 Meegle 操作并逐项回读；
   - 要求 worker 在完成或阻塞时执行
     `luvus agent send bugfix-lead 'done|blocked: <成果、证据、下一步>'` 主动回报；
   - MR 必须链接 Bug；评论、@ 测试和状态流转只按可流转选项分流和第 6 节的时点、实时流程和
     本阶段授权执行。存在待验收目标，或当前状态仍是待验收时，不得合并，也不得代替测试写验收结论
     或流转到待合入状态。其它合并和改单操作必须有当前阶段授权。
5. `agent send` 成功后，只向用户报告任务被送到哪个 agent/pane，然后结束当前轮次。不要读取
   agent 输出、等待状态、轮询外部系统或在主会话重复执行 worker 的验收。

worker 对当前阶段负责到底。可为当前步骤使用工具自带的有界等待；若 pipeline、QA 或授权尚未
满足，则报告 `blocked` 并保持 worktree/agent，不做无限轮询。后续请求通过同一 agent 的新一条
无等待 `agent send` 继续，worker 重新回读所有门禁。

Luvus 或 Pi 无法启动时停止并说明，不静默回退到主会话直接操作；只有用户明确同意才换路径。

## 5. MR 门禁

worktree Agent 必须按目标仓库 MR 规范提交并创建或更新 MR。MR 描述必须包含原始 Bug 链接：

```markdown
## 关联 Bug
- [Bug <id>：<标题>](<BUG_URL>)
```

还需写清根因、改动和实际验证。worker 自行回读并确认 source/target、Bug URL、pipeline、
提交已推送且 worktree 干净；缺一项就自行修正或报告阻塞。主 Agent 不重复回读。

## 6. 按实时选项评论和流转

目标分支只确认三件 Git 事实：MR 合入哪条分支、source commit 是否已在 `origin/$TARGET_BRANCH`、
合入记录写哪条分支。评论和回报中的分支写实际 `$TARGET_BRANCH` 与 merge commit。目标分支的名称不选择飞书状态。

飞书下一步只看当前状态、当前操作者角色、可用 transition、必填字段、上面的分流结果，以及本阶段授权。
模板 id/name 不参与选择。写入前先只读：

1. 记录实时模板 `id`/`name`。它与上次不同也不改变路径；路径仍只由当前状态和可用 transition 决定。
2. 从工作项回读当前状态，以及当前操作者在该工作项上的角色。待合入状态不属于开发侧授权目标。
3. 用 `workflow list-state-transitions` 取当前用户可用的 transition，只使用实时返回的 ID。
   权限错误即停止。空列表只有在分流已明确是「等待测试」或「先合并再通知且本阶段不流转」时可以不流转；
   本阶段需要流转却拿不到列表时停止。
4. 核对任务是否写明允许这次评论，以及是否写明允许流转。点名了目标状态时，授权目标只有该状态，
   且该状态必须在实时 transition 里。任务允许流转但没有点名状态时，候选范围是当前可用 transition
   去掉待合入状态；不另补状态名。可用 transition 本身不是授权。
5. 已授权候选是实时可用 transition 与上述授权目标的交集。恰好一条时，才用 `workflow list-state-required`
   核对该目标的必填字段。

通知测试和状态流转是两件事。通知指在评论中 @ 报告人或用户指定的测试人员；分流已经到达该路径的评论时点，
且本阶段任务写明允许评论时，才发送。评论回读成功只证明通知已落库。

流转只执行那一条已授权候选，并且它的必填字段已由本阶段已有事实满足，不需要新的业务选择、人员、
日期、枚举或测试结论。交集为空、多于一条、缺前置、缺权限，或任务没写明流转时，停止并回报实时模板、
当前状态、角色、候选 transition 和缺失项。没有点名状态时，不把 `RESOLVED` 或待合入写成授权目标。
交集不能唯一确定时停止，不从其余状态里另选一条。不得伪造测试评论、验收结论，或代测试流转。

本规则只用于已经按可流转选项完成分流、且当前任务写明的阶段。不扩大成尚未授权动作的自动评论或自动流转。
分流停住时不评论、不流转、不合并。两条路径的评论时点和文案不得混用。评论创建或更新后先回读；
实际执行了流转之后，再回读最终状态。

### 先合并再通知

MR 已创建、pipeline 通过但合入尚未验证时：不创建修复评论、不 @ 测试、不修改 Bug 状态。

只有 MR 已合并，且 source commit 已进入 `origin/$TARGET_BRANCH`、真实 merge commit 已取到，
才可以通知测试：

```markdown
## 修复已合入

@<报告人或指定测试> 修复已合入 `<TARGET_BRANCH>`，请回归验证。

- MR：[<MR 标题>](<MR_URL>)
- 目标分支：`<TARGET_BRANCH>`
- Merge Commit：`<MERGE_COMMIT>`
- 根因：<一句话>
- 修复：<改动摘要>
- 验证：<实际命令、pipeline 与合入验证摘要>
```

评论回读成功后，再按本节开头判定是否流转。合入验证只说明可以写上面这条合入记录，不指定下一个飞书状态。

### 合并前验收

MR 与 pipeline 就绪后、MR 合并前写入。状态名使用本次 transition 返回的待验收名称，不替换成别的模板文案：

```markdown
## 修复待验收

@<报告人或指定测试> 已完成修复，请验收。

- 修复分支：`<SOURCE_BRANCH>`
- MR：[<MR 标题>](<MR_URL>)
- 目标分支：`<TARGET_BRANCH>`
- 根因：<一句话>
- 修复：<改动摘要>
- 验证：<实际命令及 pipeline 摘要>

MR 暂未合并，待验收通过后合入 `<TARGET_BRANCH>`。
```

评论回读成功后，本阶段授权目标只是分流时那一个实时待验收状态。仅当它是唯一已授权候选时，开发侧才流转；
流转并回读成功后，本阶段完成。它不在交集中、缺必填或无权限时停止并回报，不改流转到待合入或其它状态。
后续验收评论和进入待合入状态属于测试：开发侧不得根据口头转述代写验收结论，也不得代替测试执行流转。
当用户之后要求合并时，重新读取 Bug 评论、当前状态和可用 transition；只有测试已记录通过结论，
且服务端当前状态属于待合入，才进入合并门禁。合并后可补充独立的开发侧合入记录和 Merge Commit，
不要覆盖或冒充测试的验收评论，也不要因为合入再流转。

mention 格式使用 `meegle user search` 返回的 `lark_user_id`：

```markdown
@姓名<!-- mention:{"id":"lark_user_id_<id>","cn_name":"姓名","blockType":"AT_USER_BLOCK"} -->
```

先 `comment list` 查重。同一 MR 已有开发侧修复评论时，用 `comment add --action update` 更新原
评论；否则创建。测试的验收评论由测试维护，开发侧不更新、覆盖或仿写。不得为了复用旧评论而
保留错误的 @ 时点或“尚未合并/已合入”措辞。

## 7. 合并与清理

只有任务已明确包含合并授权，且 pipeline、MR 可合并状态和当前路径的门禁均满足时，worktree
Agent 才能合并：

- 先合并再通知：合并并验证 source commit 已进入 `origin/$TARGET_BRANCH` 之后，才可以通知测试。
  该验证不授权状态流转；流转仍按第 6 节。
- 合并前验收：回读确认测试已留下通过结论，且当前状态属于待合入，才满足合并前置条件。
  开发侧不得自行制造这两项门禁证据，也不得把进入待合入状态当作自己的流转。

worktree Agent 合并后 fetch 目标分支，验证 source commit 已进入 `origin/$TARGET_BRANCH`，并
取得真实 merge commit。随后只做第 6 节里时点已到、且本阶段已授权的评论或流转。

清理前由 worktree Agent 确认：本阶段授权范围内的评论和流转均已执行并回读成功，worktree 无未提交改动、
无未推送提交。授权了流转但实时流程不能唯一确定下一步时，停止并回报，不进入清理。任务已授权移除时使用 Worktrunk：

```bash
wt remove "$SOURCE_BRANCH"
```

当目标分支不是 Worktrunk 默认分支时，worktree 可被移除但本地分支可能因默认分支未包含它
而保留。先验证 MR 已合并、目标分支包含提交、远端源分支已删除；需要 `-D` 删除本地分支时
单独取得明确授权。

worker 的最终回报必须包含所走路径、MR、commit、实际目标分支、pipeline、Bug 当前状态、
可用 transition、评论 @ 对象、worktree/分支结果和残留项。状态未变时写明实时状态、候选 transition 和停因。
主 Agent 只转述这份主动回报并按用户下一条指令继续派单。
