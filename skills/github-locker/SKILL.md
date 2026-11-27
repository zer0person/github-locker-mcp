---
name: github-locker
description: Find open-source GitHub projects for a task, see which repositories are trending (most stars gained in a day, week or month), and read a plain-language summary of any catalog project, using the public GitHub.Locker catalog. Use when the user asks for an open-source tool, library or self-hosted app, alternatives to a product, "what is trending on GitHub", or what a GitHub repository does.
license: MIT
---

# GitHub.Locker

GitHub.Locker (https://github.locker) is a catalog of 8,000+ public GitHub projects with 300+ stars. Every project has a short question-and-answer summary written from its README, and the catalog is ranked every day by the stars each project gained. No account or key is needed.

## Ways in

1. **MCP server** (best when the client supports MCP): `https://github.locker/mcp`, Streamable HTTP, no auth. Tools:
   - `search_projects`: `query` (short keywords, every word must match), optional `language`, `sort` (`stars` | `day` | `week` | `month`), `limit` (1-25)
   - `trending_projects`: `period` (`day` | `week` | `month`), `limit`
   - `get_project`: `project` as `owner/repo` or a github.com / github.locker link
2. **Plain HTTP** (any agent with a shell): the same tools answer a single POST, no session needed:

   ```bash
   curl -s https://github.locker/mcp -H 'Content-Type: application/json' \
     -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"search_projects","arguments":{"query":"pdf editor","limit":5}}}' \
     | jq -r '.result.content[0].text'
   ```

   Swap `name` and `arguments` for `trending_projects` (`{"period":"week"}`) or `get_project` (`{"project":"owner/repo"}`).
3. **One project as markdown**: `https://github.locker/<owner>/<repo>/README.md` gives the summary, questions and answers, facts and the full README.
4. **Site map for AI**: `https://github.locker/llms.txt`.

## How to search well

- Use one or two short keywords per idea: `pdf editor`, `self-hosted notes`, `mcp browser`, `rust terminal`. Long sentences match nothing, because every word must appear.
- No results: drop a word, try a synonym (`notes` / `wiki` / `knowledge`), or remove the language filter.
- For what is new or rising, sort by `week` or call `trending_projects`.
- Before recommending a project, call `get_project` to check the platform, license and install notes in its questions and answers.

## Answering the user

- Give the project name, one line on what it does, stars and recent star gains, and both links: the GitHub repository and its GitHub.Locker page.
- Say so when the catalog has nothing: it holds projects with 300+ stars only, so a very new or niche repository may be missing.
