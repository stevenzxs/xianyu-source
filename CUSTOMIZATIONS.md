# 定制说明（CUSTOMIZATIONS）

本仓库是上游 [23Star/xianyu-super-butler](https://github.com/23Star/xianyu-super-butler)（原 zhinianboke/xianyu-auto-reply）的定制 fork。

- 分支结构：`main` = 干净的上游副本；`portable-custom` = 定制分支（生产使用）
- 每次同步上游后，用 `git diff upstream/main..portable-custom --stat` 核对本文件列出的每个定制点是否仍然存在

## 当前定制点

### 1. `Start.py` — 便携包场景下跳过前端构建（不报错）

- **位置**：`Start.py` `_build_frontend()`
- **提交**：`5956cfa`
- **改动**：`frontend/` 源码目录不存在时，若 `static/index.html` 已存在（预构建产物），视为正常情况，输出「前端已打包在 static，跳过构建」并返回成功；仅当两者都缺失时才警告。
- **原因**：便携包/Docker 镜像默认不含 frontend 源码，避免向用户误报「构建失败」。
- **合并冲突提示**：上游若改动 `_build_frontend()` 的启动逻辑，应接受上游改动后重新叠加此分支判断。

## 同步上游操作记录

| 日期 | 上游版本 | 合并提交 | 冲突 |
|---|---|---|---|
| 2026-12-23 | v3.3.0+146 (`4753af7`) | `f9c2fa4` | 无 |
