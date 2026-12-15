# Skills

本仓库是这些 skill 的修改入口。用户要求改 skill 时，先改这里的文件，不要先改已安装副本。

已安装位置只是运行副本，包括：

- `~/.pi/agent/skills/`（经常是指向下面目录的符号链接）
- `~/.agents/skills/`

对应关系按 skill 目录名找。`android/` 下的 skill 也属于本仓库。本仓库没有的 skill，不要为了修改而在这里新建一份，除非用户明确要求收进本仓库。

不要手改安装副本。安装副本在本仓库提交并推送到 `origin`（`https://github.com/chuxubank/skills.git`）之后，用 `skills update -g` 更新。该命令读取 GitHub 上的版本，不会读取未提交或未推送的本地改动。
