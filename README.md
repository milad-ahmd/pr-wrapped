> [!NOTE]
> **This skill lives in the main collection: [milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills/tree/main/skills/pr-wrapped)**. Please ⭐ star it there; that's where updates land first.
> Docs: **https://milad-ahmd.github.io/agent-skills/skills/pr-wrapped/** · Claude Code: `/plugin install all-skills --marketplace milad-ahmd/agent-skills`

<div align="center">

# 🔀 pr-wrapped

**A Wrapped for your repo's pull requests: review speed, rubber stamps, review load and a team archetype. An Agent Skill for Claude Code, Cline, Cursor, Codex and other AI coding agents.**

[![License: MIT](https://img.shields.io/github/license/milad-ahmd/pr-wrapped)](LICENSE)
[![Stars](https://img.shields.io/github/stars/milad-ahmd/pr-wrapped?style=social)](https://github.com/milad-ahmd/pr-wrapped)
![Category](https://img.shields.io/badge/category-Fun%20%26%20Viral-blue)
![Works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Cline%20%7C%20Cursor%20%7C%20Codex-8A2BE2)

[Install](#-install) · [Usage](#-usage) · [How it works](skills/pr-wrapped/SKILL.md) · [All skills](https://github.com/milad-ahmd/agent-skills)

</div>

> Part of **[agent-skills](https://github.com/milad-ahmd/agent-skills)**, a growing collection of practical skills for AI coding agents.

## 📦 Install

**One command (installs the whole collection):**

```bash
curl -fsSL https://raw.githubusercontent.com/milad-ahmd/agent-skills/main/install.sh | bash -s -- pr-wrapped
```

**Manually (Claude Code):**

```bash
git clone https://github.com/milad-ahmd/pr-wrapped /tmp/pr-wrapped
mkdir -p ~/.claude/skills && cp -r /tmp/pr-wrapped/skills/pr-wrapped ~/.claude/skills/
```

**Per project:** copy `skills/pr-wrapped` into `<project>/.claude/skills/`.
**Any other agent:** paste [`SKILL.md`](skills/pr-wrapped/SKILL.md) into your rules or system prompt.

## 💬 Usage

Just ask your agent:

```text
Make a Wrapped for our team's pull requests this year
Are we rubber-stamping PRs? How long do reviews take on our repo?
```

The full workflow, rules and output format are in [`SKILL.md`](skills/pr-wrapped/SKILL.md).

## 🧩 More skills

See the full collection: **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 🤝 Contributing

This repo is a read-only mirror. Please open issues and PRs in **[milad-ahmd/agent-skills](https://github.com/milad-ahmd/agent-skills)**.

## 📄 License

[MIT](LICENSE) © Milad Ahmadi

<div align="center">

**If this skill saved you time, a ⭐ helps others find it.**

</div>
