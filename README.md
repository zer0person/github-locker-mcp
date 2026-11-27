# GitHub.Locker MCP server

Find open-source GitHub projects by what they do, see which repositories are trending, and read a plain-language summary of any project, right from your AI assistant.

[GitHub.Locker](https://github.locker) is a catalog of 8,000+ public GitHub projects with 300+ stars. Every project has a short question-and-answer summary written from its README, and the whole catalog is ranked every day by the stars each project gained. This repository connects that catalog to MCP clients and agents.

- **Server URL:** `https://github.locker/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none, no account or key
- **Data:** read-only, public catalog only

## Tools

| Tool | What it does | Arguments |
|---|---|---|
| `search_projects` | Projects matching every word of the query, with stars, recent star gains, a one-line summary and links | `query`, `language`, `sort` (`stars` / `day` / `week` / `month`), `limit` (1–25) |
| `trending_projects` | Most stars gained on the last GitHub day, or over a week or a month | `period` (`day` / `week` / `month`), `limit` |
| `get_project` | One project as markdown: summary, questions and answers, license, similar projects, topics, start of the README | `project`: `owner/repo` or a github.com link |

Ask things like *"find a self-hosted alternative to Notion"*, *"what GitHub repos are trending this week"* or *"what does stablyai/orca do, and does it run on Linux?"*

## Connect

**Claude Code**

```bash
claude mcp add --transport http github-locker https://github.locker/mcp
```

Or install it as a plugin with the skill included:

```bash
claude plugin marketplace add zer0person/github-locker-mcp
claude plugin install github-locker@github-locker
```

**Claude (web and desktop):** Settings → Connectors → Add custom connector → `https://github.locker/mcp`.

**Cursor:** add to `~/.cursor/mcp.json`:

```json
{ "mcpServers": { "github-locker": { "url": "https://github.locker/mcp" } } }
```

**VS Code**

```bash
code --add-mcp '{"name":"github-locker","type":"http","url":"https://github.locker/mcp"}'
```

**Gemini CLI**

```bash
gemini extensions install https://github.com/zer0person/github-locker-mcp
```

**Codex:** add to `~/.codex/config.toml`:

```toml
[mcp_servers.github-locker]
url = "https://github.locker/mcp"
```

**Hermes Agent**

```bash
hermes plugins install github-locker
```

(from the plugin catalog once listed; until then `hermes plugins install https://github.com/zer0person/github-locker-mcp`)

**Any other client:** point it at `https://github.locker/mcp` as a Streamable HTTP server.

## Agent skill

`skills/github-locker/SKILL.md` teaches an agent to use the catalog, over MCP or with plain `curl` when MCP is not available:

```bash
npx skills add zer0person/github-locker-mcp
```

## Example

`search_projects` with `{"query": "self-hosted notes", "limit": 3}`:

```text
8 GitHub.Locker projects match "self-hosted notes"; most-starred first:

1. usememos/memos — 64.6K stars · +177 this week · Go · MIT · last push 2026-11-18
   Memos is an open-source, self-hosted app for capturing short-form notes—daily notes, links, work logs, and snippets—into a chronological Markdown timeline you can revisit by search, tag, or date.
   https://github.locker/usememos/memos · https://github.com/usememos/memos
2. TriliumNext/Trilium — 39K stars · +111 this week · TypeScript · AGPL-3.0 · last push 2026-11-18
   Trilium Notes is a free, open-source, cross-platform hierarchical note-taking app built for creating large personal knowledge bases.
   https://github.locker/TriliumNext/Trilium · https://github.com/TriliumNext/Trilium
3. Zackriya-Solutions/meetily — 32.9K stars · +259 this week · Rust · MIT · last push 2026-11-14
   A privacy-first AI meeting assistant that captures your meetings, transcribes them in real time, and generates summaries — entirely on your own machine, with no data sent to the cloud.
   https://github.locker/Zackriya-Solutions/meetily · https://github.com/Zackriya-Solutions/meetily

More: https://github.locker/explore?q=self-hosted%20notes
```

## Without MCP

- One project as markdown: `https://github.locker/<owner>/<repo>/README.md`
- The site explained for AI assistants: [github.locker/llms.txt](https://github.locker/llms.txt)
- Daily rankings: [today](https://github.locker/hot/today), [this week](https://github.locker/hot/week), [this month](https://github.locker/hot/month)

## Privacy

The server is read-only and needs no account. It answers from GitHub.Locker's public catalog and stores nothing about the caller; tool calls are logged only as the tool name and response time. Site policy: [github.locker/privacy](https://github.locker/privacy).

## License

MIT for the files in this repository. Project summaries belong to [GitHub.Locker](https://github.locker); each project's README belongs to its authors.
