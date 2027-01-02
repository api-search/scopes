---
authorization_urls: []
description: ''
docs: https://mcp.sekai.ai/docs
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Sekai Scopes
name_suffix: OAuth Scopes
note: Scope names are verbatim from scopes_supported; descriptions are our reading of the tool each scope gates, inferred from scope names and the agent guide (Sekai does not publish per-scope descriptions).
oauth_evidence: true
overview: 'Sekai publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Sekai API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sekai
provider_slug: sekai
schemes: []
scope_count: 5
scope_names:
- mcp
- assets:read
- upload:write
- publish:write
- jobs:read
scopes:
- description: Connect an MCP client to Sekai MCP.
  flows: []
  scope: mcp
- description: Read Sekai asset library results (sekai_search_assets).
  flows: []
  scope: assets:read
- description: Create uploads and send game files and assets (sekai_create_upload, sekai_upload_html_part, sekai_upload_asset).
  flows: []
  scope: upload:write
- description: Publish a ready draft to the Sekai feed (sekai_publish).
  flows: []
  scope: publish:write
- description: Read import/check job status (sekai_job_status, sekai_finalize_upload).
  flows: []
  scope: jobs:read
slug: sekai-scopes
source_filename: sekai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://mcp.sekai.ai/.well-known/oauth-authorization-server\n- https://mcp.sekai.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://mcp.sekai.ai/docs\nscopes:\n- name: mcp\n  description: Connect an MCP client to Sekai MCP.\n- name: assets:read\n  description: Read Sekai asset library results (sekai_search_assets).\n- name: upload:write\n  description: Create uploads and send game files and assets (sekai_create_upload, sekai_upload_html_part, sekai_upload_asset).\n- name: publish:write\n  description: Publish a ready draft to the Sekai feed (sekai_publish).\n- name: jobs:read\n  description: Read import/check job status (sekai_job_status, sekai_finalize_upload).\nnote: Scope names are verbatim from scopes_supported; descriptions are our reading of the tool each scope gates, inferred from scope names and the agent guide (Sekai does not publish per-scope descriptions).\n"
source_yaml_url: https://artifacts.apis.io/sekai/scopes/sekai-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Games
- Generative AI
- MCP
- Consumer
- Creator Platform
- Mobile App
token_bound: false
token_urls: []
---
