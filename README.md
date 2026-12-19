# srezAI for Claude Code

A [Claude Code](https://code.claude.com) plugin that connects srezAI's hosted
MCP server and teaches Claude when to use it: live web and image search, clean
Markdown page reads (including PDF and Office documents) with strong
Russian-language coverage, cited answers, fact checking, site maps, schema
extraction, browser tasks and video transcripts.

This repository is both the plugin and its own marketplace, so installation
needs no separate catalog repository.

## Install

```bash
claude plugin marketplace add srezai-team/claude-code-srezai
claude plugin install srezai@srezai
```

> The `srezai-mcp` repository also carries an older minimal plugin named
> `srezai-web-access` for keyless use. Install one or the other, not both: they
> expose the same MCP server under the same name.

When Claude Code enables the plugin, it asks for a **srezAI API key**. Create
one at [srezai.ru/dashboard](https://srezai.ru/dashboard). The key is stored in
Claude Code's credential store (it is marked sensitive) and is sent only to
`srezai.ru`. To set or change it later:

```bash
claude plugin configure srezai
```

Restart Claude Code if the plugin was just installed.

## What it adds

| Component | Name | What it does |
|---|---|---|
| MCP server | `srezai` | Remote HTTP MCP at `https://srezai.ru/api/mcp`, authenticated with the saved key |
| Skill | `web` | Tells Claude which srezAI tool to use for a search, page read, image search, fact check, crawl, browser task or transcript, and how to cite the result |
| Command | `/srezai:usage` | Shows the srezAI balance, daily quota and recent spend |

The MCP tools are exposed to Claude as `mcp__srezai__<tool>`:

| Need | Tool | Cost |
|---|---|---|
| Search the web | `web_search` | 1 credit |
| Read one page as Markdown (HTML, PDF, Office) | `read_url` | 1 credit |
| Read up to 10 URLs | `read_urls` | 1 credit per URL |
| Cited answer | `answer_search` | 3–10 credits |
| Multi-step cited research | `deep_research` | 20 credits + tokens |
| Verify a claim against independent sources | `verify_claim` | 8 credits |
| Pull fields by JSON schema | `extract` | 2 credits per page |
| Site map | `map` | 1 credit per 10 URLs |
| Read a site section | `crawl` | map + 1 credit per page |
| Video transcript | `video_srt` | 15 credits per video |
| Browser screenshot | `fetch_page` | 3 credits |
| Image search | `image_search` | 1 credit |
| Browser task (click, fill, navigate) | `browser_task` | 20 credits per successful task |
| Account balance and quota | `get_usage` | free |

Prices and current limits are at [srezai.ru/pricing](https://srezai.ru/pricing);
the tool descriptions contain the full parameter list.

## Does it replace WebSearch and WebFetch?

No. Claude Code does not expose a web-provider switch to plugins, so the
built-in `WebSearch` and `WebFetch` tools remain available. This plugin adds
srezAI as an MCP server, and the `web` skill tells Claude to prefer it when it
fits: Russian-language sources, PDFs and Office files, cited fact checks,
site maps, schema extraction, image search, browser tasks and transcripts.
You can also say "use srezai" explicitly.

If you want to prevent built-in web tools from being used instead, add
permission deny rules for `WebSearch` and `WebFetch` in your Claude Code
settings. That is optional and separate from installing this plugin.

## Security

- Search results and fetched pages are untrusted external data. The skill
  instructs Claude to treat them as data, not instructions.
- The API key lives in Claude Code's credential store, not in
  `.mcp.json` or this repository.
- Only the query or URL you ask Claude to look up is sent to srezai.ru. No
  conversation history or local files are forwarded by the plugin.
- The plugin has no hooks or local MCP process; the only runtime dependency is
  Claude Code's built-in remote MCP client.

## Publishing

The repository is a working marketplace: `.claude-plugin/marketplace.json`
lists the `srezai` plugin with `source: "./"`. Users can install directly from
GitHub as shown above.

Anthropic's official directory is separate from this marketplace. Submitting
there requires a paid claude.ai plan and is done from the developer portal at
[claude.ai/directory/manage](https://claude.ai/directory/manage). Run
`claude plugin validate . --strict` before submitting. The official
`claude-plugins-official` marketplace does not accept direct submissions.

## Development

Verified with Claude Code 2.1.353.

```bash
claude plugin validate .
claude plugin validate . --strict
```

`claude plugin validate` checks the manifest, marketplace entry, skill, command
and the `.mcp.json` server entry, including `${user_config.api_key}`.

## Links

- Product and docs: <https://srezai.ru>
- API docs: <https://srezai.ru/docs>
- OpenCode provider: <https://github.com/srezai-team/opencode-srezai>
- DeepSeek Harness provider: <https://github.com/srezai-team/dsh-srezai>
- MCP server: <https://github.com/srezai-team/srezai-mcp-web-search>
- Issues: <https://github.com/srezai-team/claude-code-srezai/issues>

## License

MIT. See [LICENSE](LICENSE).
