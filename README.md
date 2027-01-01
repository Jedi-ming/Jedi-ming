# 你好，我是 Jedi-ming

我做 AI 编程、企微客服和开发者工具。可以先试试 VibeGit 的本地恢复演示，或直接打开下面的三个网页工具。

I build open-source tools for AI coding, customer support and day-to-day development. All five demos work without API keys.

## [VibeGit](https://github.com/Jedi-ming/vibegit) · AI 改坏了还没提交的代码，怎么找回？

让 Agent 重构前，先给工作区存一个检查点。即使它改错了函数、删掉了还没加入 Git 的文件，你也能取回原来的版本。创建检查点时，分支和暂存区保持原样。

[![VibeGit saves an uncommitted edit and a new file, then restores both after a simulated refactor.](https://raw.githubusercontent.com/Jedi-ming/vibegit/main/docs/rewind.gif)](https://github.com/Jedi-ming/vibegit#try-the-demo)

**Try a local checkpoint and rewind** in a temporary Git repository. Requires Node.js 24+ and Git 2.28+.

```bash
git clone --depth 1 https://github.com/Jedi-ming/vibegit.git
cd vibegit
npm run demo
```

[中文指南](https://github.com/Jedi-ming/vibegit#中文指南) · [Restore one file](https://github.com/Jedi-ming/vibegit#local-checkpoints) · [Self-host with Docker](https://github.com/Jedi-ming/vibegit#run-with-docker-compose) · [Connect MCP](https://github.com/Jedi-ming/vibegit#mcp-for-coding-agents)

## 浏览器小工具 · Open and try

这三个工具都在浏览器里处理输入。下载仓库后直接打开 `index.html` 也能离线使用。

| 在线体验 · Live demo | 用途 · What it does | 源码 |
| --- | --- | --- |
| [TermFlare](https://jedi-ming.github.io/termflare/) | 把终端文本做成 README 动图 · Animate a terminal transcript as SVG | [GitHub](https://github.com/Jedi-ming/termflare) |
| [HarBeacon](https://jedi-ming.github.io/harbeacon/) | 从 HAR 找慢请求，导出不含网址的耗时报告 · Inspect a request waterfall locally | [GitHub](https://github.com/Jedi-ming/harbeacon) |
| [CronHuddle](https://jedi-ming.github.io/cronhuddle/) | 检查定时任务重叠，找出空闲时段 · Plan cron jobs on a UTC timeline | [GitHub](https://github.com/Jedi-ming/cronhuddle) |

## [WeCom Bot](https://github.com/Jedi-ming/wecom-bot) · 机器人写了回复，客户收到了吗？

在企微里查订单、查日志，在管理台追查未送达的回复。离线演示里有一条修改收货地址的咨询，点「定位失败消息」就能看到客户原话、机器人回复和失败原因。

A self-hosted WeCom assistant built with Java and Spring Boot. Try the dashboard with sample conversations, or connect DeepSeek and read-only MySQL tools.

[离线体验](https://github.com/Jedi-ming/wecom-bot#离线体验) · [Preview the conversation](https://github.com/Jedi-ming/wecom-bot/blob/main/docs/screenshots/failed-reply.png) · [English guide](https://github.com/Jedi-ming/wecom-bot#english)

---

[讨论 AI 编程工作流](https://github.com/Jedi-ming/vibegit/discussions) · [报告企微助手问题](https://github.com/Jedi-ming/wecom-bot/issues) · [whmgoing@qq.com](mailto:whmgoing@qq.com)
