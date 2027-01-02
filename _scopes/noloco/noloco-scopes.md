---
authorization_urls: []
description: ''
docs: https://guides.noloco.io/settings/mcp-integration
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Noloco Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: false
overview: 'No OAuth 2.0 scopes were found for Noloco, and nothing on record shows it using OAuth 2.0: no flow, authorization server or token endpoint appears in its published security definitions or documentation.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Noloco
provider_slug: noloco
schemes: []
scope_count: 0
scope_names: []
scopes: []
slug: noloco-scopes
source_filename: noloco-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.core.noloco.io/.well-known/oauth-protected-resource\ndocs: https://guides.noloco.io/settings/mcp-integration\nname: Noloco MCP OAuth scopes\nsummary: >-\n  Noloco's MCP authorization server advertises two OAuth 2.0 scopes in its\n  oauth-protected-resource metadata. In the consent screen these are surfaced\n  per app as \"Read\" and \"Read + write\", chosen per-app at sign-in.\nscopes:\n- id: mcp:read\n  description: >-\n    Read-only access to the Noloco MCP resource. Grants the data-tool\n    read surface (list_tables, get_table_schema, list_records, get_record,\n    list_projects) and read-only build tools. A read-only connection never\n    receives build-write tools.\n  evidence: https://api.core.noloco.io/.well-known/oauth-protected-resource\n- id: mcp:write\n  description: >-\n    Read and write access to the Noloco MCP resource. Grants the mutating\n    data tools (create_record, update_record, delete_record)\
  \ and, on apps\n    where the signed-in user has builder access and is a data admin, the\n    build tools that change tables, fields, pages, views, workflows,\n    permissions and app settings and can publish them.\n  evidence: https://api.core.noloco.io/.well-known/oauth-protected-resource\nnotes:\n- The App GraphQL API uses Bearer App API Keys, not OAuth, so these scopes\n  apply only to the MCP surface at api.core.noloco.io/mcp and\n  api.core.noloco.io/mcp/apps/<app-name>.\n"
source_yaml_url: https://artifacts.apis.io/noloco/scopes/noloco-scopes.yml
summary_line: no OAuth scopes found
tags:
- Company
- No-Code
- Portal Builder
- Client Portal
- Internal Tools
- GraphQL API
- Workflow Automation
- MCP Server
- CRM
token_bound: false
token_urls: []
---
