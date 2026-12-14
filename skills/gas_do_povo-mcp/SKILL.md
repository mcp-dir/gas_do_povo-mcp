---
name: gas_do_povo-mcp
description: Skill da REST API do Gás do Povo na MCP.AI: 1 endpoint em /api/gas_do_povo. Consulta os benefícios e as retiradas do programa Gás do Povo de uma pessoa a partir do CPF, com competência, valor, estabelecimento e município, conforme o Portal da Transparência. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# Gás do Povo — REST API skill

Você tem acesso à **Gás do Povo** REST API na MCP.AI.

> Consulta os benefícios e as retiradas do programa Gás do Povo de uma pessoa a partir do CPF, com competência, valor, estabelecimento e município, conforme o Portal da Transparência. Hospedado pela plataforma, sem credenciais, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/gas_do_povo
```

Todo endpoint é um **POST** na Base URL + o path abaixo. Os parâmetros vão no corpo JSON.

## Autenticação

Inclua em toda request:

```
Authorization: Bearer sk_live_...
Content-Type: application/json
```

> Gere sua chave em **https://app.mcp.ai/settings/api-keys** (workspace API key `sk_live_…`, não expira, revogável). Uma única chave serve pra todos os seus MCPs.

## Formato de resposta

```json
{ "ok": true, "tool": "<tool_id>", "result": <payload> }
```

## Exemplo cURL

```bash
curl -X POST https://api.mcp.ai/api/gas_do_povo/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{"CPF":"..."}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/gas_do_povo/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `gas_do_povo_consultar`

Consulta os benefícios e as retiradas do programa Gás do Povo de uma pessoa a partir do CPF, com competência, valor, estabelecimento e município, conforme o Portal da Transparência. _(POST /api/gas_do_povo/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `CPF` | string | Sim | Parâmetro de consulta "CPF". |
| `completo` | boolean | Não | Opcional. Por padrão (false) listas longas vêm resumidas aos primeiros itens, com a contagem total preservada. Use true para a resposta COMPLETA na mesma consulta. |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_gas_do_povo` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
