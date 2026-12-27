# Gugu Harness

复用协作框架，工作方法由你和 Agent 一起定。

在目标项目中对 Pi 说：

> 读 `~/projects/gugu-harness-template/AGENTS.md`，帮当前项目初始化。我想做……

Agent 先展示现状，再根据你的职业、专长和想亲自做的决策提案。确认后，分工写入项目，个人资料仅在本机 `~/.local/state/gugu-harness/profile.md` 保留最新一份，供下次沿用或修改。

也可将 `template/` 的内容（含 `.agents/`）复制到空项目，直接说出目标。

[可选技能](skills/README.md) · [设计与验收](docs/design.md)

Pi 中可用 `/init` 初始化当前项目。
