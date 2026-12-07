# homebrew-aice

Official Homebrew tap for the `aice` CLI — publish plain HTML pages from AI agents or your terminal to your organization's [aice-x](https://aice-x.com) site behind Google or Microsoft Entra ID sign-in.

- **Live public demo (no login required):** [demo.aicex.app/showcase/](https://demo.aicex.app/showcase/)
- **Install & quickstart guide:** [aice-x.com/install.html](https://aice-x.com/install.html)
- **Claude Code plugin & MCP guide:** [github.com/aice-x/claude-plugin](https://github.com/aice-x/claude-plugin)

## Install (macOS)

```bash
brew install aice-x/aice/aice
```

Keep current later:

```bash
aice update
```

## Quickstart

1. Sign in at [aicex.app](https://aicex.app/auth/login) with Google to create a free Personal organization (`https://<your-slug>.aicex.app`). Team workspaces start with a 14-day free trial ($10/author/month, $50 minimum; readers are free).
2. Install the bundled authoring skill or connect Claude Code / any MCP client:

```bash
aice skill install
aice login https://<your-slug>.aicex.app
aice publish report.html
```

Cask manifests in `Casks/` are updated automatically on release.
