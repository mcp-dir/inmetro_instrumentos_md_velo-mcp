---
name: inmetro_instrumentos_md_velo-mcp
description: Skill da REST API do INMETRO Instrumentos: Medidor de Velocidade na MCP.AI: 1 endpoint em /api/inmetro_instrumentos_md_velo. INMETRO Instrumentos: Medidor de Velocidade, consulta em fonte oficial. Hospedado pela plataforma, sem credenciais da plataforma, pague por consulta com crédito pré-pago. Autentique com workspace API key (sk_live) gerada em app.mcp.ai/settings/api-keys. Use quando o usuário pedir algo coberto pelos endpoints.
---

# INMETRO Instrumentos: Medidor de Velocidade — REST API skill

Você tem acesso à **INMETRO Instrumentos: Medidor de Velocidade** REST API na MCP.AI.

> INMETRO Instrumentos: Medidor de Velocidade, consulta em fonte oficial. Hospedado pela plataforma, sem credenciais da plataforma, pague por consulta com crédito pré-pago.

## Base URL

```
https://api.mcp.ai/api/inmetro_instrumentos_md_velo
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
curl -X POST https://api.mcp.ai/api/inmetro_instrumentos_md_velo/consultar \
  -H "Authorization: Bearer sk_live_..." \
  -H "Content-Type: application/json" \
  -d '{}'
```

## Reportar problemas

Se um endpoint retornar erro, vazio ou dado inesperado, reporte (não desista calado): **POST /api/inmetro_instrumentos_md_velo/report** com `{ "message": "...", "context"?: "...", "conversation"?: [...] }`. Isso notifica o time da MCP.AI.

## Endpoints (1)

#### `inmetro_instrumentos_md_velo_consultar`

INMETRO Instrumentos: Medidor de Velocidade, consulta em fonte oficial. _(POST /api/inmetro_instrumentos_md_velo/consultar)_

| Parâmetro | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `numero_inmetro` | string | Não | Parâmetro de consulta "numero_inmetro". |
| `numero_serie` | string | Não | Parâmetro de consulta "numero_serie". |
| `uf` | string | Não | Parâmetro de consulta "uf". |
| `municipio` | string | Não | Parâmetro de consulta "municipio". |
| `marca` | string | Não | Parâmetro de consulta "marca". |
| `modelo` | string | Não | Parâmetro de consulta "modelo". |
| `local_via` | string | Não | Parâmetro de consulta "local_via". |
| `data_validade_inicio` | string | Não | Parâmetro de consulta "data_validade_inicio". |
| `data_validade_fim` | string | Não | Parâmetro de consulta "data_validade_fim". |

---

Este MCP também funciona via **conexão MCP** (Claude / Cursor) em `https://api.mcp.ai/p_inmetro_instrumentos_md_velo` — veja o [README](../../README.md). A skill acima é pra consumir a **REST API** direto (agente próprio / código).
