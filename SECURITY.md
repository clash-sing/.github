# 安全政策 (Security Policy)

## 受支持的版本

原则上仅对各仓库最新发布的稳定版本提供安全修复。

## 漏洞报告

如果您在 `clash-sing` 组织的任意项目中发现安全漏洞（包括但不限于权限提升、配置/订阅解析安全问题、本地接口越权等），**请勿直接提交公开 Issue**，请通过以下方式私下报告：

1. 进入受影响仓库的 GitHub 页面；
2. 点击顶部 **Security** → 左侧 **Advisories** → **Report a vulnerability**（Private vulnerability reporting）提交详情。

报告时请尽量提供：
- 受影响的仓库名称与版本号
- 运行平台（Android / Windows / macOS / Linux 等）
- 复现步骤或最小复现样例
- 潜在影响评估

我们会尽快核实、评估并在修复后协调公开。

> 注：若某个子仓库根目录包含独立的 `SECURITY.md`（例如 `clash_sing_service`），其具体安全模型与设计边界以该仓库自身的 `SECURITY.md` 为准。
