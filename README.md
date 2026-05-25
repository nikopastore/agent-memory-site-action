# agent-memory-site-action

A GitHub composite Action that builds your Markdown / Obsidian-style vault into an [agent-memory-site](https://github.com/nikopastore/agent-memory-site) bundle and (optionally) deploys it to GitHub Pages.

One line of YAML — same npm package, same artifacts, no install glue.

## Usage

```yaml
name: Publish agent memory
on:
  push: { branches: [main] }
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: nikopastore/agent-memory-site-action@v1
        with:
          source: ./memory
          out: ./site
          mode: public
          deploy-to-pages: true
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `source` | `./memory` | Vault directory containing your Markdown notes. |
| `out` | `./site` | Output directory for the built bundle. |
| `mode` | `public` | Build mode: `private`, `public`, or `redacted`. |
| `base-url` | _(auto)_ | Canonical URL of the published site. Defaults to the repo's Pages URL. |
| `version` | `latest` | `agent-memory-site` version to install (`latest`, a semver, or `next`). |
| `strict-validate` | `true` | Run `validate --strict` before build; fail on warnings. |
| `publish-check` | `true` | Run `publish-check` after build; fail if any privacy gate trips. |
| `deploy-to-pages` | `false` | If `true`, upload `out/` as the Pages artifact and deploy. |
| `working-directory` | `.` | Subdirectory to run in (for monorepos). |

## Outputs

| Output | Description |
|---|---|
| `notes` | Number of notes parsed. |
| `chunks` | Number of retrieval chunks emitted. |
| `out` | Absolute path of the build output. |
| `version` | Installed `agent-memory-site` version. |

## What it does

1. Sets up Node 22 (cached) if not present.
2. Installs the pinned `agent-memory-site` version via `npm i -g`.
3. Runs `agent-memory validate` (strict by default).
4. Runs `agent-memory build` with your inputs.
5. Runs `agent-memory publish-check` (default for `mode: public|redacted`).
6. Optionally uploads `out/` as the Pages artifact + deploys.

## Privacy

The action runs inside your repo's GitHub Actions runner. Your vault never leaves the runner — no telemetry, no third-party endpoints. See [agent-memory-site SECURITY.md](https://github.com/nikopastore/agent-memory-site/blob/main/SECURITY.md).

## License

MIT — same as the underlying package.

## Related

- 📦 [agent-memory-site](https://github.com/nikopastore/agent-memory-site) — the underlying CLI
- 📖 [Cookbook recipes](https://github.com/nikopastore/agent-memory-site/tree/main/docs/cookbook) — wiring into LangChain / LlamaIndex / Mem0 / Letta / Claude Code / Cursor
- 🧠 [MCP server mode](https://github.com/nikopastore/agent-memory-site/blob/main/docs/cookbook/claude-code.md) — expose a built site as a live MCP server
