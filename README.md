# Hi, I'm Shubham Malale 👋

I build **small, zero-dependency, offline-first developer tools** in Python and JavaScript — focused on catching costly mistakes *before* deployment, without leaking secrets or requiring live API keys in tests.

## Open-Source Projects

| Project | What it does | Links |
| --- | --- | --- |
| **[EnvGuard](https://github.com/Shubham-malale/envguard)** | Validate `.env` files before deployment (missing keys, types, drift) without printing secret values. Includes a CLI, GitHub Action, and VS Code extension. | [Docs](https://shubham-malale.github.io/envguard/) · [PyPI](https://pypi.org/project/envguard-dotenv-check/) · [VS Code](https://marketplace.visualstudio.com/items?itemName=Shubham-malale.envguard-local-checks) · [Release](https://github.com/Shubham-malale/envguard/releases/latest) |
| **[AI API Cost Optimizer](https://github.com/Shubham-malale/ai-api-cost-optimizer)** | Compare LLM token costs, validate daily USD budgets & quotas, test simulated 429 fallbacks, and inspect spend locally. | [Release](https://github.com/Shubham-malale/ai-api-cost-optimizer/releases/latest) |
| **[GitHub Actions Cost Analyzer](https://github.com/Shubham-malale/github-actions-cost-analyzer)** | Analyze GitHub billing CSVs locally with exact decimal math, period-over-period deltas, and CI budget enforcement. | [Release](https://github.com/Shubham-malale/github-actions-cost-analyzer/releases/latest) |
| **[MCP Config Manager](https://github.com/Shubham-malale/mcp-config-manager)** | Inspect and merge MCP server JSON profiles offline, flagging credential flags, duplicate input IDs, and invalid references. | [Release](https://github.com/Shubham-malale/mcp-config-manager/releases/latest) |
| **[Sitemap Explorer & Diff](https://github.com/Shubham-malale/sitemap-explorer)** | Audit XML/gzip sitemaps and compare migration snapshots in your browser or via a zero-dependency Python CLI. | [Live Demo](https://shubham-malale.github.io/sitemap-explorer/) · [Release](https://github.com/Shubham-malale/sitemap-explorer/releases/latest) |

## Engineering Principles
- **Privacy & safety first:** synthetic fixtures, no credential logging, and offline-by-default tooling.
- **Minimal dependencies:** Python 3.10+ standard library CLIs and standalone browser tools.
- **Automated multi-OS CI:** GitHub Actions workflows test every push and pull request across Linux and Windows (plus Docker & Node.js where applicable).

## Feedback & Contributions
Issues, edge-case reports (using synthetic data), and pull requests are welcome across all repositories. Each repo includes `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, and issue templates.