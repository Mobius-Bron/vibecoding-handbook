# Web application testing

<!-- id: ai-skill-webapp-testing | tags: ai-skill, playwright, frontend-testing -->

[简体中文](webapp-testing.zh-CN.md) · [Back to index](README.md#english)

`webapp-testing` is a third-party skill from Anthropic for checking local web applications in a browser, including submitting forms, verifying UI state, capturing screenshots, and reading browser logs.

- **Inputs**. The local application's start command or URL, reproduction steps, and expected behavior.
- **Environment and outputs**. It requires Python, Playwright, and a supported browser. It can produce automated checks, screenshots, or logs as needed.
- **Example**. Open the local settings page, save a display name, reload, and check that the name persists. On failure, save a screenshot and report what happened.

The source document was reviewed. See the [upstream Anthropic directory](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) for setup details and licensing terms.
