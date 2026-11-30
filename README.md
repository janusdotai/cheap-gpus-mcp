# Cheap GPUs MCP Server

A hosted [Model Context Protocol](https://modelcontextprotocol.io) server from [cheap-gpus.com](https://cheap-gpus.com). It lets your AI assistant answer questions about compute prices with live data:

- **GPU rental prices** in USD per GPU-hour, compared across cloud providers (on-demand and spot)
- **LLM inference prices** in USD per 1M tokens, compared across inference providers
- **Future GPU prices** implied by prediction markets (Kalshi, Polymarket) and ICE futures
- **Self-hosting estimates**: how many GPUs an open-weight model needs at a given quantization, and what that costs to rent right now

Prices refresh every 6–8 hours. Every row carries a `synced_at` timestamp and a `stale` flag, and every result links back to the matching page on cheap-gpus.com.

| | |
|---|---|
| **Endpoint** | `https://cheap-gpus.com/mcp` |
| **Transport** | Streamable HTTP |
| **Auth** | None |
| **Install** | Nothing to install. Point your client at the URL. |

## Tools

| Tool | What it does |
|---|---|
| `list_gpu_families` | Every GPU family tracked, with VRAM, the cheapest live on-demand price, and how many providers offer it. |
| `cheapest_gpu` | Cheapest current rental offers for one GPU family (e.g. `H100`, `RTX 5090`), one row per provider. On-demand or spot. |
| `gpu_price_history` | Daily median price history for one GPU family, up to 90 days. |
| `gpu_price_forecast` | Market-implied future rental price for one GPU family, from prediction markets and futures, alongside today's median price. |
| `find_model` | Searches the LLM catalog by name (e.g. `deepseek v3`, `llama 70b`) and returns model slugs for the tools below. |
| `cheapest_model_route` | Cheapest inference providers for one LLM, with an estimated cost for your input/output token counts. |
| `gpus_needed_for_model` | How many GPUs it takes to self-host an open-weight LLM at a given quantization, plus the cheapest rental setups for it. |

All tools are read-only.

## Add it to your client

### Claude

**claude.ai / Claude Desktop:** Settings → Connectors → *Add custom connector*, then enter `https://cheap-gpus.com/mcp`.

**Claude Code:**

```bash
claude mcp add --transport http cheap-gpus https://cheap-gpus.com/mcp
```

Or clone this repo. Claude Code reads the [`.mcp.json`](.mcp.json) in it.

### ChatGPT

Settings → Apps & Connectors → enable *Developer mode* under Advanced, then *Create* a connector with the URL `https://cheap-gpus.com/mcp` and no authentication.

### Cursor

[Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=cheap-gpus&config=eyJ1cmwiOiJodHRwczovL2NoZWFwLWdwdXMuY29tL21jcCJ9), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "cheap-gpus": {
      "url": "https://cheap-gpus.com/mcp"
    }
  }
}
```

### Kiro

Add this to `.kiro/settings/mcp.json` in your workspace, or `~/.kiro/settings/mcp.json` for all workspaces:

```json
{
  "mcpServers": {
    "cheap-gpus": {
      "url": "https://cheap-gpus.com/mcp"
    }
  }
}
```

### Other clients

Any MCP client that supports remote Streamable HTTP servers works. Use `https://cheap-gpus.com/mcp` with no auth. [`.mcp.json`](.mcp.json) has a ready-made config.

## Example prompts

- "What's the cheapest H100 I can rent right now? Show spot prices too."
- "Where is DeepSeek V3 cheapest for 10M input and 2M output tokens?"
- "How many GPUs do I need to run Llama 3.1 70B at fp8, and what's the cheapest setup?"
- "Are B200 prices expected to go up or down over the next few months?"
- "Chart the RTX 5090 rental price over the last 30 days."

## Privacy, terms & support

- Privacy policy: https://cheap-gpus.com/privacy
- Terms of service: https://cheap-gpus.com/terms


## License

[MIT](LICENSE)
