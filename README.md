# WebModule MCP Servers

Official documentation, client configurations, and usage examples for **WebModule** remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io/) servers.

WebModule provides hosted **Streamable HTTP** MCP servers designed for AI coding assistants and product workflows — no local installation or runtime setup required.

🌐 **Website & API Keys:** [https://webmodule.ir](https://webmodule.ir)

---

## Available Remote Servers

| Server | Description | Transport | Endpoint |
| :--- | :--- | :--- | :--- |
| **webmodule-uiux-master** | UI/UX design systems, tokens, layout guidance, and component architecture | Streamable HTTP | `https://webmodule.ir/mcp/uiux-master` |
| **webmodule-idea-master** | Product ideation, feature scoping, and structured workflow planning | Streamable HTTP | `https://webmodule.ir/mcp/idea-master` |

> **Note:** Replace the endpoint URLs above with the exact URLs shown in your [webmodule.ir](https://webmodule.ir) dashboard.

---

## Quick Start

1. Sign in at **[webmodule.ir](https://webmodule.ir)** and generate your API Key.
2. Copy the configuration for your AI client from the [`configs/`](./configs) directory.
3. Replace `YOUR_API_KEY` with your actual key (never commit your real key to a public repository).
4. Restart or reload your MCP client to start using WebModule tools.

---

## Client Configuration

Ready-to-use configuration templates are available in the [`configs/`](./configs) folder:

- **Cursor:** [`configs/cursor.json`](./configs/cursor.json) — paste into `.cursor/mcp.json` (project) or `~/.cursor/mcp.json` (global).
- **VS Code:** [`configs/vscode.json`](./configs/vscode.json) — paste into `.vscode/mcp.json` in your workspace.
- **Claude Desktop:** [`configs/claude-desktop.json`](./configs/claude-desktop.json) — uses `mcp-remote` to connect to Streamable HTTP endpoints via `claude_desktop_config.json`.

### Example (Cursor)

```json
{
  "mcpServers": {
    "webmodule-uiux-master": {
      "url": "[https://webmodule.ir/mcp/uiux-master](https://webmodule.ir/mcp/uiux-master)",
      "headers": {
        "X-API-Key": "YOUR_API_KEY"
      }
    }
  }
}
```

---

## Authentication

All requests to WebModule remote MCP endpoints require a valid API key passed in the HTTP request header:

```http
X-API-Key: YOUR_API_KEY
```

---

## Support & Feedback

- **Bug reports & feature requests:** Open an issue in the [Issues](https://github.com/webmodule/mcp-servers/issues) tab.
- **Account & billing:** Visit [webmodule.ir](https://webmodule.ir).

---

## License & Source Notice

- The documentation, configuration templates, and examples in this repository are licensed under the **MIT License** (see [LICENSE](./LICENSE)).
- The hosted WebModule MCP server backend and proprietary tools running on `webmodule.ir` are closed-source commercial services and require a valid API key.
