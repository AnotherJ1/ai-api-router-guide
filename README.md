# AI API Router Guide

GPT 与 Claude API 中转站对比、接入指南和推广落地页。

## 项目内容

- `index.html`：可直接部署到 Cloudflare Pages 的单文件响应式页面
- `AI-API-中转站推荐.md`：适合知乎、博客园等平台的长文和 X 帖子串
- `注册链接.md`：推广注册链接与平台信息
- `*-模型.png`：各平台模型列表截图

## 本地预览

```bash
python -m http.server 8765
```

访问 `http://127.0.0.1:8765/`。

## Cloudflare Pages

连接本仓库后使用静态站点配置：

- Framework preset：`None`
- Build command：留空
- Build output directory：`/`

## 说明

页面包含推广注册链接。额度、价格、模型和可用性以各平台实时页面为准。第三方 API 中转服务不应处理密码、私钥、客户资料和未公开源码等敏感信息。
