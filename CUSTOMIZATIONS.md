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

### 2. `.github/workflows/docker-publish.yml` — 增加 portable-custom 分支触发

- **改动**：push 触发分支增加 `portable-custom`；新增 tag `portable-latest`（仅 portable-custom 分支构建时打上）；镜像发布到 `ghcr.io/stevenzxs/xianyu-source`；**平台只构建 linux/amd64**（上游为 amd64+arm64 双架构，构建需 40+ 分钟；fork 部署目标均为 amd64，砍掉 arm64 后约 10-15 分钟）。
- **原因**：上游 workflow 只在 push 到 `main` 或 `v*` tag 时构建；我们的生产分支是 portable-custom，需要推送到它时自动构建发布。
- **合并提示**：上游若更新此 workflow，注意保留这三处定制；如未来需要支持 ARM 设备（NAS 等），把 platforms 改回 `linux/amd64,linux/arm64` 即可。

### 3. AI 设置页模型名称下拉框（`app/reply_server.py` / `app/ai_reply_engine.py` / `frontend`）

- **改动**：
  - 后端新增 `POST /ai-models/{cookie_id}`：用该账号的接口地址 + API Key（优先用请求中未保存的新值）调用 OpenAI 兼容 `GET /models`，返回模型 id 列表；已加入 `API_ROOTS`。
  - `ai_reply_engine.list_models()`：模型列表获取逻辑。
  - 前端 `AIReply.tsx` 模型名称输入框改为下拉框（选项来自 `/models` 接口），带「刷新模型列表」按钮，进入页面自动加载一次；已保存值不在列表中时保留显示，兼容手动填写。
- **原因**：不同中转站支持的模型名不同，手动填写容易出错（如填 `DeepSeek-V4.1-Flash-1214` 而服务端只认 `deepseek-flash`），测试回复时报 400 难以理解。
- **合并提示**：上游若改动 AI 设置页或 `ai-reply-test` 路由，注意保留本定制。

## 同步上游 SOP（供 AI / 人工执行，务必按顺序）

> 每次同步上游时严格按以下步骤执行，不要跳过第 5 步的核对。

```bash
# 0. 前置条件：仓库须已配置 upstream 远端（23Star/xianyu-super-butler）。
#    若上游仓库改名/转移，先更新：git remote set-url upstream <新地址>

# 1. 拉取远端
git fetch upstream
git fetch origin

# 2. 同步 main（上游的干净副本，应 fast-forward）
git checkout main
git merge upstream/main
git push origin main

# 3. 合并进定制分支
git checkout portable-custom
git merge main --no-edit

# 4. 如有冲突：逐一解决。原则——先接受上游改动，再把「当前定制点」
#    一节中的每个定制重新叠加到上游新代码上；不要直接保留旧的定制代码版本。

# 5. 核对定制点（必须执行，通过后才允许推送）
git diff upstream/main..portable-custom --stat
# 预期输出：只包含「当前定制点」一节列出的文件（目前为 Start.py 和
# .github/workflows/docker-publish.yml）。
# 若出现意外文件差异 → 说明合并出了问题，停止并排查，不要推送。

# 6. 核对通过后推送，并更新下方「同步上游操作记录」表
git push origin portable-custom
```

## 同步上游操作记录

| 日期 | 上游版本 | 合并提交 | 冲突 |
|---|---|---|---|
| 2026-12-23 | v3.3.0+146 (`4753af7`) | `f9c2fa4` | 无 |
