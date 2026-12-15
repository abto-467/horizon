# 个人版 Horizon（数据端）

本仓库是基于 [Thysrael/Horizon](https://github.com/Thysrael/Horizon) 的个人定制副本，
作为**个人资讯页的数据源**：每天定时抓取、AI 筛选并生成中文日报 Markdown，
由个人主页仓库 `abto-467/abto-467.github.io` 每日拉取后渲染到 `/news/` 页面。

## 与上游的差异

- `profiles/engineering-news/`：新增「机械与工科」Profile（机械、智能制造、机器人、材料、工程实践等）。
- `data/config.github.json`：四方向信息源（科技 / 机械与工科 / 财经 / 科技博客）+ 中文单语日报 + 类别配额均衡。
- AI 配置走环境变量占位：`ai.base_url=${AI_BASE_URL}`、`ai.model=${AI_MODEL}`、`ai.api_key_env=AI_API_KEY`。
- `src/orchestrator.py`：日报日期改用北京时间（UTC+8），避免 UTC 23:00 运行时日期记为前一天。
- `.gitignore`：不再忽略 `data/summaries/*.md`，日报是产出数据，需要被提交。
- `.github/workflows/daily-summary.yml`：每天 UTC 23:00（北京时间 07:00）运行，将生成的日报提交回 `main` 分支（不再部署 gh-pages）。

## 首次启用

1. 在本仓库 **Settings → Secrets and variables → Actions → New repository secret** 添加：
   - `AI_API_KEY`：OpenAI 兼容接口的 API Key
   - `AI_BASE_URL`：接口地址，例如 `https://api.deepseek.com/v1` 或你的中转地址（通常以 `/v1` 结尾）
   - `AI_MODEL`：模型名，例如 `deepseek-chat`（需为该接口可用的模型）
2. 打开 **Actions → Daily Horizon Summary → Run workflow** 手动跑一次，确认日志无报错。
3. 成功后 `data/summaries/horizon-YYYY-MM-DD-zh.md` 会出现在仓库中，个人主页的 `Update News Data` 工作流会在每天北京时间 08:10 拉取它。

## 日报输出

- 路径：`data/summaries/horizon-<北京时间日期>-zh.md`
- 分组顺序：科技新闻 → 机械与工科 → 财经新闻 → 科技博客
- 配额：总上限 50 条（`digest.max_items=50`）；分组上限 科技 20 / 工科 12 / 财经 12 / 博客 8 / 其他 5。
- 阈值：tech-news 4.5 / engineering-news 4.0 / finance-news 4.5 / tech-blog 4.0。

## 调整

- 增删信息源：编辑 `data/config.github.json` 的 `sources.rss` 等字段。
- 调整筛选门槛：`processing.profile_settings.<profile>.threshold`（0–10）。
- 如需更换模型/中转：只需改 GitHub Secrets，无需改代码。
