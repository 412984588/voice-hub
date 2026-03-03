# Security Policy

## Supported Versions

当前版本：v0.1.0

## Reporting a Vulnerability

如果你发现安全漏洞，请勿直接创建 Issue。

请发送邮件至：security@voicehub.dev

包含以下信息：

- 漏洞描述
- 影响版本
- 复现步骤
- 建议的修复方案

我们会在确认漏洞后尽快修复，并协调发布时间。

## Security Best Practices

### 1. BYOK 模式

Voice Hub 使用 Bring Your Own Key 模式，不内置任何密钥。

### 2. 环境变量

所有敏感配置通过环境变量传入：

- 复制 `.env.example` 为 `.env`
- 填写你的 API 密钥

### 3. Webhook 签名

支持 HMAC 签名验证请求来源，防止伪造请求。

### 4. CORS 配置

生产环境请配置正确的 CORS 白名单。

详见 [docs/security.md](docs/security.md)
