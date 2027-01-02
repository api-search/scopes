---
authorization_urls: []
description: ''
docs: https://translatemanga.ai/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: TranslateManga.ai Scopes
name_suffix: OAuth Scopes
note: Scopes advertised by the protected-resource and authorization-server metadata for the MCP resource; the 401 challenge on /mcp requests scope="openid profile email". No product-level permission scopes are published.
oauth_evidence: true
overview: 'TranslateManga.ai publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the TranslateManga.ai API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: TranslateManga.ai
provider_slug: translatemanga-ai
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Basic profile
  flows: []
  scope: profile
- description: Email address
  flows: []
  scope: email
- description: Refresh tokens
  flows: []
  scope: offline_access
slug: translatemanga-ai-scopes
source_filename: translatemanga-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: probed

  source: https://translatemanga.ai/.well-known/oauth-protected-resource

  docs: https://translatemanga.ai/mcp-server

  note: Scopes advertised by the protected-resource and authorization-server metadata for the MCP resource; the 401 challenge on /mcp requests scope="openid profile email". No product-level permission scopes are published.

  scopes:

  - {name: openid, description: OpenID Connect sign-in}

  - {name: profile, description: Basic profile}

  - {name: email, description: Email address}

  - {name: offline_access, description: Refresh tokens}

  '
source_yaml_url: https://artifacts.apis.io/translatemanga-ai/scopes/translatemanga-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Manga
- Translation
- Comics
- OCR
- Artificial Intelligence
- MCP
- Localization
token_bound: false
token_urls: []
---
