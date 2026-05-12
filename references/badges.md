# Badge Catalogue

All badges use shields.io unless noted. Format: `?style=for-the-badge` (standard for Pratik's template).

---

## Live App / Demo

```markdown
[![Live App](https://img.shields.io/badge/🚀_Live_App-Open_Dashboard-e11d48?style=for-the-badge)](URL)
[![Demo](https://img.shields.io/badge/Demo-Try_It_Now-e11d48?style=for-the-badge)](URL)
```

---

## Framework / Language Badges

```markdown
<!-- React -->
![React](https://img.shields.io/badge/React-19-61dafb?style=for-the-badge&logo=react&logoColor=white)

<!-- Vue -->
![Vue](https://img.shields.io/badge/Vue-3-4fc08d?style=for-the-badge&logo=vuedotjs&logoColor=white)

<!-- Python -->
![Python](https://img.shields.io/badge/Python-3.11-3776ab?style=for-the-badge&logo=python&logoColor=white)

<!-- TypeScript -->
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?style=for-the-badge&logo=typescript&logoColor=white)

<!-- Node.js -->
![Node](https://img.shields.io/badge/Node.js-18+-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

<!-- Go -->
![Go](https://img.shields.io/badge/Go-1.21-00add8?style=for-the-badge&logo=go&logoColor=white)

<!-- Rust -->
![Rust](https://img.shields.io/badge/Rust-stable-ce422b?style=for-the-badge&logo=rust&logoColor=white)
```

---

## Build Tool

```markdown
![Vite](https://img.shields.io/badge/Vite-8-646cff?style=for-the-badge&logo=vite&logoColor=white)
![Webpack](https://img.shields.io/badge/Webpack-5-8dd6f9?style=for-the-badge&logo=webpack&logoColor=black)
```

---

## API / Service

```markdown
<!-- Generic API badge — swap color/text as needed -->
![API](https://img.shields.io/badge/API-SERVICE_NAME-ed1c24?style=for-the-badge)

<!-- Trakt -->
![Trakt](https://img.shields.io/badge/API-Trakt.tv-ed1c24?style=for-the-badge)

<!-- OpenAI -->
![OpenAI](https://img.shields.io/badge/API-OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)

<!-- Anthropic Claude -->
![Claude](https://img.shields.io/badge/Powered_by-Claude-e11d48?style=for-the-badge)
```

---

## GitHub Dynamic Badges (pulls live repo data)

```markdown
<!-- Last commit -->
![Last Commit](https://img.shields.io/github/last-commit/USER/REPO?style=for-the-badge&label=Last+Commit)

<!-- Stars -->
![Stars](https://img.shields.io/github/stars/USER/REPO?style=for-the-badge)

<!-- Issues -->
![Issues](https://img.shields.io/github/issues/USER/REPO?style=for-the-badge)

<!-- License -->
![License](https://img.shields.io/github/license/USER/REPO?style=for-the-badge)

<!-- Repo size -->
![Size](https://img.shields.io/github/repo-size/USER/REPO?style=for-the-badge)
```

---

## npm / PyPI Package Badges

```markdown
<!-- npm version -->
![npm](https://img.shields.io/npm/v/PACKAGE?style=for-the-badge&logo=npm)

<!-- npm weekly downloads -->
![Downloads](https://img.shields.io/npm/dw/PACKAGE?style=for-the-badge)

<!-- PyPI -->
![PyPI](https://img.shields.io/pypi/v/PACKAGE?style=for-the-badge&logo=pypi)
```

---

## MCP / Claude Ecosystem

```markdown
![MCP](https://img.shields.io/badge/MCP-Compatible-7c3aed?style=for-the-badge)
![Claude Code](https://img.shields.io/badge/Claude_Code-Integrated-e11d48?style=for-the-badge)
```

---

## Status / Quality

```markdown
<!-- Build status (GitHub Actions) -->
![CI](https://img.shields.io/github/actions/workflow/status/USER/REPO/WORKFLOW.yml?style=for-the-badge&label=CI)

<!-- Code coverage -->
![Coverage](https://img.shields.io/codecov/c/github/USER/REPO?style=for-the-badge)
```

---

## Color Reference (Pratik's palette)

| Use | Hex | Notes |
|---|---|---|
| Primary CTA / Live App | `e11d48` | Rose red — matches OTT→Trakt branding |
| React / frontend | `61dafb` | React blue |
| Python | `3776ab` | Python blue |
| TypeScript | `3178c6` | TS blue |
| MCP / Claude | `7c3aed` | Purple |
| APIs / services | `ed1c24` | Bright red |
| Success / Go | `339933` | Green |

---

## Badge Selection Rules

1. **Always include:** Live app (if exists) + primary language/framework + license
2. **Include if relevant:** API badges for external services, last-commit for active projects
3. **npm/PyPI:** Only if the repo is a published package
4. **MCP badge:** Only for Claude MCP integrations
5. **Keep it under 5 badges** in the header — more looks cluttered