# Codex 中转站故障手册

一个单页静态网站，汇总了 Codex + cc-switch 使用中转站（API relay）时的常见故障与排查方法，基于真实排查案例整理。

## 功能

- **错误速查卡片**：覆盖断流（stream disconnected）、认证（401/402）、网关（501/502/503/504）、cc-switch 专项等 9 类常见问题，每张卡片包含错误信息、根本原因与修复步骤
- **快速诊断流程**：交互式分步问答，帮助快速定位问题
- **新项目防护清单**：开工前自查清单，带进度条
- **搜索与分类筛选**：按错误码或关键词即时过滤

## 在线访问

部署于 Cloudflare Pages：<https://codex-relay-troubleshoot.pages.dev>

## 本地使用

纯静态单文件页面，无任何构建步骤和依赖，直接用浏览器打开 `index.html` 即可。

## 部署

```bash
npx wrangler pages deploy . --project-name codex-relay-troubleshoot
```

## 许可证

[MIT](LICENSE)
