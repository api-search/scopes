---
authorization_urls: []
description: ''
docs: https://tesseract.dev/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Tesseract Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Tesseract publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tesseract API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tesseract
provider_slug: tesseract-dev
schemes: []
scope_count: 4
scope_names:
- design
- office
- media
- offline_access
scopes:
- description: Tesseract Decks & Designs connector (decks, diagrams, charts, designs); named in the WWW-Authenticate challenge of /mcp/design.
  flows: []
  scope: design
- description: Word, Excel, PowerPoint and PDF connector; named in the WWW-Authenticate challenge of /mcp/office.
  flows: []
  scope: office
- description: Pictures and video connector; the scope in the protected-resource metadata of /api/core/tesseract/mcp.
  flows: []
  scope: media
- description: Refresh tokens (refresh_token grant is supported).
  flows: []
  scope: offline_access
slug: tesseract-dev-scopes
source_filename: tesseract-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://app.tesseract.dev/.well-known/oauth-authorization-server\ndocs: https://tesseract.dev/mcp/\nscopes:\n- name: design\n  description: Tesseract Decks & Designs connector (decks, diagrams, charts, designs); named in the WWW-Authenticate challenge of /mcp/design.\n- name: office\n  description: Word, Excel, PowerPoint and PDF connector; named in the WWW-Authenticate challenge of /mcp/office.\n- name: media\n  description: Pictures and video connector; the scope in the protected-resource metadata of /api/core/tesseract/mcp.\n- name: offline_access\n  description: Refresh tokens (refresh_token grant is supported).\n"
source_yaml_url: https://artifacts.apis.io/tesseract-dev/scopes/tesseract-dev-scopes.yml
summary_line: 4 scopes
tags:
- Company
- AI Agents
- MCP
- Presentations
- Documents
- PDF
- Productivity
- Desktop Apps
token_bound: false
token_urls: []
---
