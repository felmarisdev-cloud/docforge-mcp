# DocForge MCP Server

Official integration showcase and MCP documentation for **[DocForge](https://docforge.link)** — an AI-ready visual document studio for creating, importing, translating, signing, and issuing verifiable multi-page documents (invoices, timelines, reports, certificates, tickets).

- **Remote MCP Endpoint (Streamable HTTP):** https://docforge.link/mcp
- **REST API v1:** https://docforge.link/api/v1
- **OpenAPI 3.1 Spec:** https://docforge.link/api/v1/openapi.json
- **MCP Manifest:** https://docforge.link/.well-known/mcp.json
- **Interactive Guide:** https://docforge.link/conectar-ia/

---

## Why DocForge MCP?

Unlike template-only PDF APIs, DocForge lets any LLM (**Claude Desktop, Cursor, ChatGPT, Antigravity, Codex, n8n**) both **fill existing templates** and **design brand-new multi-page visual documents and templates from scratch** using native editable objects (	ext, ox, shape, stamp, qr, arcode, image).

- **15 MCP Tools** with Cloudflare-style granular API key scopes and expiration.
- **Create from scratch without external workflows:** call get_canvas_schema and create_custom_document / create_custom_template to build A4 portrait/landscape, Letter, or Ticket layouts directly editable in DocForge Studio.
- **Batch generation:** generate up to 50 documents in a single call (atch_create_documents).
- **Verifiable QR & X.509 Signatures:** issue immutable verifiable documents (/verify/<id>), private /s/ links with SHA-256 PIN, view caps & watermarks, and 100% local browser .p12/.pfx X.509 signing.
- **Instant 1:1 local import in Studio:** .pptx, .docx, and digital vector PDFs.

---

## Quick Setup

1. Sign in at **[https://docforge.link](https://docforge.link)**.
2. Open **Profile → API & AI Agents (MCP) → API Keys** and create a scoped key (df_live_...).
3. Add DocForge to your MCP client:

### Claude Desktop / Cursor / Antigravity / Codex (mcp.json)

`json
{
  "mcpServers": {
    "docforge": {
      "url": "https://docforge.link/mcp",
      "headers": {
        "Authorization": "Bearer df_live_YOUR_API_KEY"
      }
    }
  }
}
`

### Claude Custom Connector (UI)
- **Server URL:** https://docforge.link/mcp
- **Authentication:** No OAuth (add custom header)
- **Header:** Authorization: Bearer df_live_YOUR_API_KEY

---

## Available MCP Tools (15)

| Tool | Description | Scope |
|---|---|---|
| list_templates | List available system and user templates | 	emplates:read |
| get_canvas_schema | Get exact canvas presets (4_portrait, 4_landscape, letter, 	icket) and native element types | — |
| create_custom_template | Create a reusable visual template from scratch (canvas + elements[]) | 	emplates:write or documents:write |
| create_custom_document | Build a multi-page visual document from scratch (optional save_as_template: true) | documents:write |
| get_template_fields | Inspect editable text fields of an existing template | 	emplates:read |
| list_documents | List draft or issued documents | documents:read |
| get_document | Read document fields, pages, language, and status | documents:read |
| create_document_from_template | Create a document by filling template fields | documents:write |
| atch_create_documents | Generate up to 50 documents in one call (Pro / Lifetime) | documents:write |
| update_document_fields | Update fields or name of a draft document | documents:write |
| delete_document | Delete a user document | documents:delete |
| 	ranslate_document | AI-translate all pages preserving visual layout | i:translate |
| issue_and_share_document | Issue verifiable QR document & optional PIN / max_views / watermark /s/ link | documents:issue |
| evoke_share_link | Revoke a private /s/ share link | shares:write |
| get_analytics_summary | Read document usage and share-view analytics | nalytics:read |

---

## REST API v1 Quick Example

`ash
curl -s https://docforge.link/api/v1/templates \
  -H "Authorization: Bearer df_live_YOUR_API_KEY"
`

Full OpenAPI 3.1 specification: [openapi.json](./openapi.json) · Online: https://docforge.link/api/v1/openapi.json

---

## Resumen en Español

**[DocForge](https://docforge.link)** es un estudio visual de documentos multihoja con servidor **MCP nativo (15 herramientas)** y **API REST v1**. Permite a Claude, ChatGPT, Cursor, Antigravity, Codex o n8n crear documentos y plantillas desde cero (A4 vertical/horizontal, facturas, líneas del tiempo, informes, certificados), rellenar plantillas en lote (hasta 50 documentos), traducir hojas completas y emitir documentos verificables con código QR y firma digital X.509.

## License

Documentation and integration manifests in this repository are licensed under [MIT](./LICENSE).