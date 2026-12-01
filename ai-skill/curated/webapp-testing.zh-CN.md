# Web 应用测试

<!-- id: ai-skill-webapp-testing | tags: ai-skill, playwright, frontend-testing -->

[English](webapp-testing.en.md) · [返回目录](README.md)

`webapp-testing` 是 Anthropic 提供的第三方 Skill，用于在本地浏览器中检查 Web 应用的功能，例如提交表单、核对页面状态、截图或查看浏览器日志。

- **输入**。本地应用的启动方式或访问地址，以及需要复现的步骤和预期结果。
- **环境与输出**。依赖 Python、Playwright 和相应浏览器。按需产出自动化检查、截图或日志。
- **示例**。请打开本地设置页，保存显示名称，刷新页面，再检查名称是否保留。失败时保存截图并记录观察到的结果。

已查阅 Skill 源文档。安装说明和许可条款见 [Anthropic 上游目录](https://github.com/anthropics/skills/tree/main/skills/webapp-testing)。
