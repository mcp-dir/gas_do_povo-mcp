# Gás do Povo

### Gás do Povo for Claude, ChatGPT and AI agents

Looks up a person's Gás do Povo program benefits and pickups from the CPF, with period, amount, outlet, and city, as published on the Transparency Portal. Platform-hosted, no credentials, pay per query with prepaid credit.

- 📊 **1 tool**
- 🔒 **Read-only**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `Gás do Povo` and **URL** `https://api.mcp.ai/p_gas_do_povo`.

### Cursor

[➕ Install Gás do Povo in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=gas_do_povo&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9nYXNfZG9fcG92byJ9)

### VS Code (Copilot Chat)

[➕ Install Gás do Povo in VS Code](vscode:mcp/install?name=gas_do_povo&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_gas_do_povo%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_gas_do_povo
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
Does CPF 12345678909 receive Gás do Povo?
Gás do Povo pickups for CPF 12345678909
```

---

## 1 tool available

| Tool | Description |
|---|---|
| `gas_do_povo_consultar` | Consulta os benefícios e as retiradas do programa Gás do Povo de uma pessoa a partir do CPF, com competência, valor, estabelecimento e município, conforme o Portal da Transparência. |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Prepaid credit wallet, pay per use. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Read-only**, no tool changes data at the source.
- **Sub-processors**: the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.

**Can I use it with my own agent (not Claude/Cursor)?**
Yes, any client that speaks MCP over HTTP. URL: `https://api.mcp.ai/p_gas_do_povo`.


---

## Support

- 📧 [gas_do_povo@mcp.ai](mailto:gas_do_povo@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/gas_do_povo-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_gas_do_povo` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
