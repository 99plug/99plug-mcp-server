# 99plug Remote MCP Server & Starter Kit

[![Audited on 99plug](https://99plug.com/api/v1/badge?label=99plug%20Remote%20MCP&value=14%20Live%20Tools%20%C2%B7%20Free&color=emerald)](https://99plug.com/mcp)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-99plug-99plug-mcp-server-c3e2b3b8/badge.svg)](https://www.tensorblock.co/mcp/servers/github-99plug-99plug-mcp-server-c3e2b3b8)


Connect **Claude Code**, **Google Gemini CLI**, **Cursor**, **Windsurf**, or any Model Context Protocol (MCP) host to **99plug.com's 14 live FinOps, SaaS pricing, Orama fuzzy search, and 100-repo Open-Source Replacement tools** — zero API keys required.

- **Streamable HTTP Endpoint:** `https://99plug.com/api/mcp`
- **A2A Agent Card:** `https://99plug.com/.well-known/agent.json`
- **OpenAPI 3.1 Spec:** `https://99plug.com/api/openapi.json`
- **Live Directory & Free MCP Hub:** [https://99plug.com/mcp](https://99plug.com/mcp) · [25 Free $0 MCP Servers](https://99plug.com/free)

## 1-Command Setup

```bash
# Claude Code
claude mcp add --transport http 99plug https://99plug.com/api/mcp

# Google Gemini CLI
gemini mcp add --transport http 99plug https://99plug.com/api/mcp
```

## `.mcp.json` (Cursor / Windsurf / Claude Desktop)

```json
{
  "mcpServers": {
    "99plug": {
      "type": "http",
      "url": "https://99plug.com/api/mcp"
    }
  }
}
```

## Deploy on Hostinger KVM VPS (1-Click Docker Manager)

Run a local `99plug-mcp-bridge` container alongside your self-hosted stack on [Hostinger KVM VPS](https://99plug.com/go/hostinger) using Docker Manager's **Deploy from URL** option:

- **`docker-compose.yml` URL:** [https://raw.githubusercontent.com/99plug/99plug-mcp-server/main/docker-compose.yml](https://raw.githubusercontent.com/99plug/99plug-mcp-server/main/docker-compose.yml)
- **Cloud & Self-Hosting Resources:** [Hostinger KVM VPS](https://99plug.com/go/hostinger) · [Managed Cloud Benchmarks](https://99plug.com/managed-cloud) · [Open-Source Business OS](https://99plug.com/open-source)

## Included Live Tools (14 Endpoints)

| Tool / Capability | What It Does | Interactive Web UI |
| :--- | :--- | :--- |
| **Orama BM25 Catalog Search** | Sub-2ms search across 439+ audited B2B SaaS tools | [99plug.com/tools](https://99plug.com/tools) |
| **SaaS TCO & Pricing Lookup** | Real per-seat, usage & renewal pricing benchmarks | [99plug.com/pricing/aws](https://99plug.com/pricing/aws) |
| **100-Repo OSS Replacement Router** | Map closed SaaS to MIT/Apache self-hosted stacks | [99plug.com/open-source-alternatives](https://99plug.com/open-source-alternatives) |
| **100-Point GEO & AI Visibility Audit** | Score robots.txt AI bots, llms.txt & Speakable LD | [99plug.com/geo-audit](https://99plug.com/geo-audit) |
| **Deep LLM Inference Pricing** | Compare Frontier APIs vs NVFP4 SGLang vs Apple MLX | [99plug.com/inference-pricing](https://99plug.com/inference-pricing) |
| **Open-Source Stack Architect** | Generate 1-click Docker Compose self-hosting stacks | [99plug.com/stack-architect](https://99plug.com/stack-architect) |

## License

MIT © [99plug.com](https://99plug.com)
