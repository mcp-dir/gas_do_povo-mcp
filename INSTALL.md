# Instalação rápida

Gás do Povo é um servidor MCP remoto hospedado em `https://api.mcp.ai/p_gas_do_povo`. Você não baixa nem roda nada localmente — só aponta seu cliente pra essa URL.

A auth acontece em runtime: clientes com **OAuth 2.1** (Claude Desktop, Cursor, VS Code recentes) abrem o browser na 1ª chamada (magic-link). Clientes sem OAuth recebem a tool `authenticate` — abra `https://app.mcp.ai/agent-auth`, faça login, copie o JWT e cole no chat.

---

## Claude (Web e Desktop)

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

Manual: [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → `Gás do Povo` / `https://api.mcp.ai/p_gas_do_povo`.

Config file (legado): `~/Library/Application Support/Claude/claude_desktop_config.json` (macOS) ou `%APPDATA%\Claude\claude_desktop_config.json` (Windows):

```json
{ "mcpServers": { "gas_do_povo": { "type": "http", "url": "https://api.mcp.ai/p_gas_do_povo" } } }
```

## Cursor

[➕ Instalar no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=gas_do_povo&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9nYXNfZG9fcG92byJ9)

`.cursor/mcp.json`:
```json
{ "mcpServers": { "gas_do_povo": { "url": "https://api.mcp.ai/p_gas_do_povo" } } }
```

## VS Code (Copilot Chat)

[➕ Instalar no VS Code](vscode:mcp/install?name=gas_do_povo&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_gas_do_povo%22%7D)

`.vscode/mcp.json`:
```json
{ "servers": { "gas_do_povo": { "type": "http", "url": "https://api.mcp.ai/p_gas_do_povo" } } }
```

## Outros clientes MCP

Qualquer cliente com **MCP over HTTP**. URL fixa:

```
https://api.mcp.ai/p_gas_do_povo
```

Dúvidas? [gas_do_povo@mcp.ai](mailto:gas_do_povo@mcp.ai)
