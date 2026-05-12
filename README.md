<p align="center">
  <h1 align="center">📝 readme-generator</h1>
  <p align="center">
    <strong>A Claude Code skill that generates standardized, polished README.md files for any GitHub repository — in seconds.</strong>
  </p>
  <p align="center">
    <img src="https://img.shields.io/badge/Claude_Code-Skill-e11d48?style=for-the-badge" alt="Claude Code Skill">
    <img src="https://img.shields.io/badge/Agent_Skills-Open_Standard-7c3aed?style=for-the-badge" alt="Agent Skills">
    <img src="https://img.shields.io/badge/Works_On-Windows_%7C_Mac_%7C_Linux-339933?style=for-the-badge" alt="Cross Platform">
    <img src="https://img.shields.io/github/last-commit/pratiks360/readme-generator?style=for-the-badge&label=Last+Commit" alt="Last Commit">
  </p>
</p>

---

## 📋 Table of Contents

- [What Is This?](#-what-is-this)
- [Features](#-features)
- [Installation](#-installation)
- [Usage](#-usage)
- [How It Works](#-how-it-works)
- [Template Variants](#-template-variants)
- [MCP Integration](#-mcp-integration)
- [Troubleshooting](#-troubleshooting)
- [License](#-license)

---

## ✨ What Is This?

**readme-generator** is a [Claude Code skill](https://code.claude.com/docs/en/skills) that generates production-quality `README.md` files following a consistent personal template — complete with shields.io badges, feature tables, ASCII architecture diagrams, API references, and a polished footer.

Point it at a repo URL, a cloned folder, or just describe your project — it figures out the rest. Supports GitHub MCP for fetching file trees and committing the README back without touching `git`.

---

## 🎯 Features

| Feature | Description |
|---|---|
| 📐 **Consistent Standard** | Every README follows the same structure — header, badges, features table, architecture diagram, quick start, troubleshooting, footer |
| 🔄 **4 Template Variants** | Full app · Library/SDK · Minimal script · MCP Server — skill picks the right one automatically |
| 🏷️ **Smart Badges** | Generates shields.io badges matched to your stack, with a curated color palette |
| 🌐 **Works from a URL** | Point it at any public GitHub repo — reads file tree and key source files directly |
| 🤖 **Claude Code Native** | Run inside any repo with the `claude` CLI; reads files, writes `README.md` to the root |
| 🔌 **MCP-aware** | Fetch repo metadata and commit the README back via GitHub MCP — zero git commands needed |

---

## 📦 Installation

### Clone directly into your skills folder

```powershell
# Windows (PowerShell)
git clone https://github.com/pratiks360/readme-generator.git "$env:USERPROFILE\.claude\skills\readme-generator"
```

```bash
# macOS / Linux
git clone https://github.com/pratiks360/readme-generator.git ~/.claude/skills/readme-generator
```

The final structure should look like this:

```
.claude/
└── skills/
    └── readme-generator/
        ├── SKILL.md
        └── references/
            ├── templates.md
            └── badges.md
```

### Verify it loaded

```
claude
/skills
# Should list: readme-generator
```

---

## 🚀 Usage

### From a GitHub URL

```
Generate a README for https://github.com/pratiks360/ffmpegaudioconvertor
```

### Inside a cloned repo

```bash
cd your-project
claude
# Then type:
Generate a README for this project
```

### Direct invocation

```
/readme-generator https://github.com/your-username/your-repo
```

### With GitHub MCP (fetch + commit in one shot)

```
Use the github tool to get pratiks360/my-repo, generate a README using the skill, then commit it back
```

---

## 🧩 How It Works

```
┌──────────────┐   URL / files /   ┌──────────────┐   Template +      ┌──────────────┐
│              │   description  ──► │              │   Badges +        │              │
│    Input     │                   │    Skill     │   Sections    ──► │  README.md   │
│  (any form)  │                   │    Logic     │                   │   (output)   │
└──────────────┘                   └──────────────┘                   └──────────────┘
```

1. **Gather** — Reads `package.json` / `pyproject.toml` / `Cargo.toml`, directory tree, and key source files
2. **Choose** — Picks the right template variant based on project type
3. **Write** — Fills every section: header, badges, features, architecture, quick start, API ref, troubleshooting
4. **Review** — Runs an internal checklist before outputting (no placeholder text left behind)

---

## 📐 Template Variants

| Variant | Best For |
|---|---|
| **Full** | Apps, dashboards, CLIs, REST APIs with user-facing features |
| **Library** | npm / pip packages, SDKs, reusable components |
| **Minimal** | Scripts, one-file utilities, internal tooling |
| **MCP Server** | Claude MCP integrations and extensions |

Full markdown for each variant lives in [`references/templates.md`](references/templates.md).
Badge catalogue and color palette in [`references/badges.md`](references/badges.md).

---

## 🔌 MCP Integration

Connect the GitHub MCP to Claude Code so the skill can fetch and commit without cloning:

```powershell
# Windows PowerShell
$pat = "github_pat_YOUR_TOKEN"
claude mcp add github --transport http https://api.githubcopilot.com/mcp/ -H "Authorization: Bearer $pat" --scope user
```

```bash
# macOS / Linux
claude mcp add github --transport http https://api.githubcopilot.com/mcp/ \
  -H "Authorization: Bearer $YOUR_PAT" --scope user
```

Verify with `/mcp` inside a `claude` session — should show `github: connected`.

---

## 🐛 Troubleshooting

**Q: `/skills` doesn't show `readme-generator`**
A: Check the folder isn't double-nested (`readme-generator/readme-generator/SKILL.md`). On Windows, also verify there's no UTF-8 BOM: `Format-Hex SKILL.md | Select-Object -First 2` — first bytes should not be `EF BB BF`.

**Q: Skill triggers but ignores the templates**
A: Make sure `references/templates.md` and `references/badges.md` are present alongside `SKILL.md`. The skill reads them at generation time.

**Q: MCP shows connected but can't find the repo**
A: Be explicit — say `owner=pratiks360 repo=my-repo` rather than pasting a URL. The GitHub MCP tool expects structured input, not a URL string.

**Q: Works in Claude.ai chat but not in Claude Code**
A: In Claude.ai you can invoke it conversationally (paste a URL and ask). The `/readme-generator` slash command only works inside a `claude` CLI session with the skill installed.

---

## 🤝 Contributing

Found a gap in the templates or want to add a new variant (GitHub Actions, Terraform module, monorepo)? PRs and issues are welcome — open an issue first to discuss the approach.

---

## 📄 License

MIT — free to use, adapt, and share.

---

<p align="center">
  <sub>Built with ❤️ for developers who want every repo to look as good as it works.</sub>
</p>
