# Ondřej Úlehla

Fullstack developer from Prague. Right now most of my work is automating business processes with AI agents, above all building the harness they run on: skills, rules, subagents and scripts, MCP servers that give them tools, and RAG indexes I then wire the agents into. Plenty of straight fullstack comes with it, along with sitting down with clients to work out which problems are worth automating at all. In my free time I build open-source tooling for AI agents.

🌐 [ulehla.dev](https://ulehla.dev) 

## Projects

- **[mcpcost](https://github.com/ondraulehla/mcpcost)**: daily health and exact token cost of every remote server in the official MCP registry, live at [mcpcost.ulehla.dev](https://mcpcost.ulehla.dev)
- **[Obecní vyhlášky](https://obecnivyhlasky.cz)**: a public site that turns the municipal ordinances of the Czech registry into data, with the waste fee, the dog fee and the fireworks rules of each municipality and a quote from the ordinance for every value
- **[codemode-lab](https://github.com/ondraulehla/codemode-lab)**: measures when it helps to let an AI agent write a program instead of calling tools one at a time, including the cases where it does not help
- **[agent-flight-recorder](https://github.com/ondraulehla/agent-flight-recorder)**: run a task N times in isolated E2B sandboxes, record full traces, measure pass rate, flakiness and cost, and diff trajectories
- **[readme-ci](https://github.com/ondraulehla/readme-ci)**: run the code blocks in your README and fail CI when your quickstart breaks
- **[mcp-sandbox](https://github.com/ondraulehla/mcp-sandbox)**: run any MCP server inside an isolated E2B cloud sandbox with one command, no code changes
- **[agent-audit](https://github.com/ondraulehla/agent-audit)**: security auditor for AI agent configurations, covering MCP servers, Claude Code settings, skills and hooks
- **[agent-lens](https://github.com/ondraulehla/agent-lens)**: drop an agent session transcript and get a visual debrief with tool-call timeline, tokens, cost and failures
- **[node-pipe-backpressure](https://github.com/ondraulehla/node-pipe-backpressure)**: measured what a dying child process does to an awaited write to its stdin, on Linux, macOS and Windows across Node 20, 22 and 24, and sent the fix upstream to the MCP TypeScript SDK

## Open source

Fixes merged upstream:

- **[cloudflare/workers-sdk](https://github.com/cloudflare/workers-sdk/pulls?q=is%3Apr+author%3Aondraulehla+is%3Amerged)** (Wrangler): `kv bulk put`, `r2 object put` and `kv key list` in local mode
- **[nodejs/undici](https://github.com/nodejs/undici/pull/5676)**: HTTP/2 responses honour `maxResponseSize`
- **[withastro/astro](https://github.com/withastro/astro/pull/17481)**: the Cloudflare adapter does not mutate immutable headers on cached responses
- **[zone-eu/wildduck](https://github.com/zone-eu/wildduck/pull/1130)**: audit `store()` rejects when the GridFS upload stream errors

Bugs I found and reported, closed as fixed:
[vercel/ai](https://github.com/vercel/ai/issues?q=is%3Aissue+author%3Aondraulehla+reason%3Acompleted),
[mastra](https://github.com/mastra-ai/mastra/issues?q=is%3Aissue+author%3Aondraulehla+reason%3Acompleted),
[Astro](https://github.com/withastro/astro/issues?q=is%3Aissue+author%3Aondraulehla+reason%3Acompleted),
[Playwright](https://github.com/microsoft/playwright/issues/44109),
[MikroORM](https://github.com/mikro-orm/mikro-orm/issues/8721),
[OpenAI Agents SDK](https://github.com/openai/openai-agents-js/issues/2100),
[Angular CLI](https://github.com/angular/angular-cli/issues/33719),
[undici](https://github.com/nodejs/undici/issues/5638),
[Apify MCP server](https://github.com/apify/apify-mcp-server/issues?q=is%3Aissue+author%3Aondraulehla+reason%3Acompleted).
