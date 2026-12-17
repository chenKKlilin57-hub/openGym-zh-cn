# 要猛！

## 2026 年 12 月训练记录更新

- 首页周历下方可直接打开训练日历。首页、计划、历史详情支持按实际完成的逐组数据复练。按计划开始保留原进阶设置。
- 训练中显示同一动作逐组对比。训练草稿只保存在本设备，结束后记录参与同步。设置页可查看本机恢复点。
- 跨天、超过 4 小时或 90 分钟未勾组时提示核对。超长记录的时长可确认或修改。空记录保留在历史列表中。
- 网页与 API 不再等待首次动作媒体下载。下载失败后后台重试，服务休眠仍会影响首开时间。


基于 [openGym 官方项目](https://github.com/DuarteSantos8/openGym) v1.3.9，原提交 `e6c920eb0a657e57139798f60da40c934aec9301`。

完整可修改源码在 [opengym-source.tar.gz](opengym-source.tar.gz)；解压后保留原目录、中文词条、Node API、Supabase 适配、构建和测试脚本。仓库根目录 Dockerfile 解压该快照后执行现有构建，不更换应用架构。

正式入口：**[要猛！](https://opengym-zh-cn.onrender.com/)**。公开仓库：[openGym-zh-cn](https://github.com/chenKKlilin57-hub/openGym-zh-cn)。网站在新加坡 Render Free 部署，支持密码登录、开放注册、默认简体中文。当前源码版本以此仓库最新提交和 Render 已部署提交为准。

支持独立启用 DeepSeek 截图导入计划：用户上传截图、核对动作和训练数值，确认后追加计划。管理员需在服务器配置 `PLAN_IMPORT_ENABLED=1` 和 `DEEPSEEK_API_KEY`；功能默认关闭，原 AI Coach 继续关闭。启用后默认不设账号或全站每日识别额度；可选的正整数每日上限持久保存，登录认证、图片校验、短时请求限制、并发及超时继续生效。详细说明与验证边界见解压后 `private/SCREENSHOT_IMPORT.md`。

Render Free 空闲时会休眠，再次访问需要等待唤醒；没有持久盘，自定义动作上传文件及媒体缓存会在休眠、重启或重新部署时丢失。账号、计划、训练记录、体重和设置继续保存在 Supabase，不依赖 Render 本地文件。秘密密钥只在 Render 后台环境变量中配置，不写入公开仓库、源码包或前端。

本机正式 `main` 服务已停止，演示 http://localhost:8082/ 使用独立的 `demo` 命名空间保留。同一 Supabase 命名空间不要并行运行多个 API 实例。回切本机必须先暂停 Render，然后在解压后的项目目录执行 `python3 private/cloud/local.py start`；查看状态用 `status`，停止用 `stop`。恢复云端前先停止本机 `main`。

维护时查看 Render 部署状态和日志，确认 HTTPS `/api/health` 返回 200、`/api/config` 的 `invite_only` 符合预期。当前关闭自动部署；源码更新后重新生成并提交完整源包及根目录构建文件，再手动部署对应提交。详细数据备份与回切说明见源码包中的 `private/cloud/README.md`。

源码包不含账号、训练记录、数据库备份、后端密钥、运行目录、依赖或第三方动作媒体。动作媒体沿用上游脚本在服务器运行时获取，需要自己的权利人授权。

代码遵循原 AGPL-3.0-or-later 许可；版权、原作者信息和第三方媒体 NOTICE 保留。Supabase 使用现有数据结构，不导入演示数据。
