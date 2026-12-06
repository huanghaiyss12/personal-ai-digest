# 个人 AI 简报

GitHub Actions 在北京时间每天 08:00、08:13 和 08:37 自动触发，使用公开仓库的标准 runner。GitHub 高峰时可能延迟。当天确认投递后，其余触发自动跳过。

沿用官方 RSS、发布页、更新日志和 GitHub 项目搜索。Gemini 根据公开候选资料与投递历史自主判断价值、相关性和重复报道，决定收录、栏目与排序，撰写简体中文摘要和具体推荐理由。程序校验模型输出，链接取自已采集的原始候选。同一来源链接只投递一次。模型可以判断当天没有值得推荐的条目。

每次触发最多四轮，交替请求 `gemini-3.8-flash` 和 `gemini-3.7-flash`，单次网络超时设为 50 秒，轮间采用约 4、8、16 秒的指数退避并加随机抖动。短于或等于 60 秒的 `Retry-After` 用于对应端点的冷却，较长的等待交给后续触发。遇到明确的非暂时性客户端错误时停止重试该端点。超时、限流、服务异常和无效结果可继续重试。两个 ID 均失败时，本次任务退出，当天的投递状态保持原样，等下次定时触发。最后一轮定时任务也失败时，等次日重新采集。

Google 自 2026 年 10 月 8 日起将 `gemini-3.7-flash` 请求路由到 `gemini-3.8-flash`，两个端点可能同时受到同一后端故障影响。见 [Gemini API 发布说明](https://ai.google.dev/gemini-api/docs/changelog)。

## 部署与预览

沿用 Actions Secrets `TELEGRAM_BOT_TOKEN`、`TELEGRAM_CHAT_ID` 和 `GEMINI_API_KEY`。请使用 Gemini 免费项目的密钥。在 Actions 手动运行 **Daily AI digest** 时，`preview` 默认开启，使用真实来源和 Gemini，结果只写入运行日志，也适用于当天已投递的情况。

投递前先提交当天的 `pending` 状态，Telegram 确认后改为 `sent` 并追加公开内容标识。若当天卡在 `pending`，先核实 Telegram。确认收到后改为 `sent`，确认未收到后删除当天的 `pending` 并提交，再手动重跑。Telegram 明确拒绝时会自动撤销 `pending`，允许补跑。若 GitHub 停用定时任务，可在 Actions 页面重新启用。
