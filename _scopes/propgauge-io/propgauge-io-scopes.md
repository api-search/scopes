---
authorization_urls: []
description: ''
docs: https://propgauge.io/docs/connect-ai-assistant
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: PropGauge Scopes
name_suffix: OAuth Scopes
note: Scope strings are verbatim from scopes_supported in the served protected-resource and authorization-server metadata. The provider does not publish per-scope descriptions; read:* scopes grant reads and propose:* scopes let an assistant fill in records (Investor plan), per the Connect your AI assistant page.
oauth_evidence: true
overview: 'PropGauge publishes 17 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PropGauge API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PropGauge
provider_slug: propgauge-io
schemes: []
scope_count: 17
scope_names:
- read:portfolio
- read:transactions
- read:contacts
- read:repairs
- read:documents
- read:syndication
- propose:transactions
- propose:contacts
- propose:repairs
- propose:tags
- propose:syndication
- propose:units
- propose:loans
- propose:documents
- propose:properties
- propose:deals
- propose:settings
scopes:
- description: ''
  flows: []
  scope: read:portfolio
- description: ''
  flows: []
  scope: read:transactions
- description: ''
  flows: []
  scope: read:contacts
- description: ''
  flows: []
  scope: read:repairs
- description: ''
  flows: []
  scope: read:documents
- description: ''
  flows: []
  scope: read:syndication
- description: ''
  flows: []
  scope: propose:transactions
- description: ''
  flows: []
  scope: propose:contacts
- description: ''
  flows: []
  scope: propose:repairs
- description: ''
  flows: []
  scope: propose:tags
- description: ''
  flows: []
  scope: propose:syndication
- description: ''
  flows: []
  scope: propose:units
- description: ''
  flows: []
  scope: propose:loans
- description: ''
  flows: []
  scope: propose:documents
- description: ''
  flows: []
  scope: propose:properties
- description: ''
  flows: []
  scope: propose:deals
- description: ''
  flows: []
  scope: propose:settings
slug: propgauge-io-scopes
source_filename: propgauge-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'name: PropGauge OAuth scopes

  generated: ''2026-12-25''

  method: probed

  source: https://propgauge.io/.well-known/oauth-protected-resource/mcp

  docs: https://propgauge.io/docs/connect-ai-assistant

  resource: https://propgauge.io/mcp

  authorization_server: https://propgauge.io

  note: Scope strings are verbatim from scopes_supported in the served protected-resource and authorization-server metadata. The provider does not publish per-scope descriptions; read:* scopes grant reads and propose:* scopes let an assistant fill in records (Investor plan), per the Connect your AI assistant page.

  scopes:

  - {name: ''read:portfolio'', access: read}

  - {name: ''read:transactions'', access: read}

  - {name: ''read:contacts'', access: read}

  - {name: ''read:repairs'', access: read}

  - {name: ''read:documents'', access: read, note: Document text is readable only if the owner allows it (off by default).}

  - {name: ''read:syndication'', access: read}

  - {name: ''propose:transactions'', access: write}

  - {name: ''propose:contacts'', access: write}

  - {name: ''propose:repairs'', access: write}

  - {name: ''propose:tags'', access: write}

  - {name: ''propose:syndication'', access: write}

  - {name: ''propose:units'', access: write}

  - {name: ''propose:loans'', access: write}

  - {name: ''propose:documents'', access: write}

  - {name: ''propose:properties'', access: write}

  - {name: ''propose:deals'', access: write}

  - {name: ''propose:settings'', access: write}

  '
source_yaml_url: https://artifacts.apis.io/propgauge-io/scopes/propgauge-io-scopes.yml
summary_line: 17 scopes
tags:
- Company
- Real Estate
- Property Management
- Rental Property
- Portfolio Analytics
- MCP
- AI Agents
token_bound: false
token_urls: []
---
