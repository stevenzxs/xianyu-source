# AGENTS.md — 本仓库工作须知

本仓库是上游 [23Star/xianyu-super-butler](https://github.com/23Star/xianyu-super-butler) 的定制 fork。

## 必读文件

**执行任何与上游同步、合并、发布相关的操作前，先读 `CUSTOMIZATIONS.md`**，其中包含：

- 分支结构（`main` = 上游副本，`portable-custom` = 定制/生产分支）
- 全部定制点清单（合并冲突时据此重新叠加定制）
- **同步上游 SOP**：标准操作命令、冲突处理原则、定制点核对方法（`git diff upstream/main..portable-custom --stat`）
- 同步操作记录表（每次同步后须追加一行）

## 关键规则

1. 定制只提交到 `portable-custom` 分支；`main` 始终保持与上游一致。
2. 同步上游后，必须核对定制点完整后再推送（见 SOP 第 5 步）。
3. 合并冲突时：先接受上游改动，再按 `CUSTOMIZATIONS.md` 的定制点清单重新叠加定制。
4. 同步完成后在 `CUSTOMIZATIONS.md` 的「同步上游操作记录」表中追加一行：日期、上游版本、合并提交号、是否有冲突。
5. 本仓库 `.gitignore` 含 `*.md`；新增需要跟踪的 Markdown 文件须用 `git add -f`。
