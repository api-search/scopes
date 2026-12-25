---
api_specs:
- filename: callin-io-agents-api-openapi.yml
  format: yaml
  label: Callin.io Agents API
  slug: callin-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-agents-api-openapi.yml
- filename: callin-io-campaigns-api-openapi.yml
  format: yaml
  label: Callin.io Campaigns API
  slug: callin-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-campaigns-api-openapi.yml
- filename: callin-io-contacts-api-openapi.yml
  format: yaml
  label: Callin.io Contacts API
  slug: callin-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-contacts-api-openapi.yml
- filename: callin-io-conversations-api-openapi.yml
  format: yaml
  label: Callin.io Conversations API
  slug: callin-io-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-conversations-api-openapi.yml
- filename: callin-io-health-api-openapi.yml
  format: yaml
  label: Callin.io Health API
  slug: callin-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-health-api-openapi.yml
- filename: callin-io-identity-api-openapi.yml
  format: yaml
  label: Callin.io Identity API
  slug: callin-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-identity-api-openapi.yml
- filename: callin-io-knowledge-base-api-openapi.yml
  format: yaml
  label: Callin.io Knowledge Base API
  slug: callin-io-knowledge-base-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-knowledge-base-api-openapi.yml
- filename: callin-io-whatsapp-agents-api-openapi.yml
  format: yaml
  label: Callin.io WhatsApp Agents API
  slug: callin-io-whatsapp-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callin-io/openapi/callin-io-whatsapp-agents-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Callin.io Scopes
name_suffix: OAuth Scopes
note: The REST API OpenAPI declares no oauth2 scheme (API key only). Scopes below are the MCP server's, read from its RFC 9728 protected-resource metadata (HTTP 200) and the WWW-Authenticate header of an anonymous GET /mcp (HTTP 401). No scopes reference page is published; descriptions are not documented.
oauth_evidence: true
overview: 'Callin.io publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Callin.io API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Callin.io
provider_slug: callin-io
schemes: []
scope_count: 7
scope_names:
- account:read
- agents:read
- calls:read
- transcripts:read
- calls:write
- contacts:read
- contacts:write
scopes:
- description: ''
  flows: []
  scope: account:read
- description: ''
  flows: []
  scope: agents:read
- description: ''
  flows: []
  scope: calls:read
- description: ''
  flows: []
  scope: transcripts:read
- description: ''
  flows: []
  scope: calls:write
- description: ''
  flows: []
  scope: contacts:read
- description: ''
  flows: []
  scope: contacts:write
slug: callin-io-scopes
source_filename: callin-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: probed

  source: https://claude-mcp.callin.io/.well-known/oauth-protected-resource

  surface: MCP server https://claude-mcp.callin.io/mcp

  note: The REST API OpenAPI declares no oauth2 scheme (API key only). Scopes below are the MCP server''s, read from its RFC 9728 protected-resource metadata (HTTP 200) and the WWW-Authenticate header of an anonymous GET /mcp (HTTP 401). No scopes reference page is published; descriptions are not documented.

  scopes:

  - name: account:read

  - name: agents:read

  - name: calls:read

  - name: transcripts:read

  - name: calls:write

  - name: contacts:read

  - name: contacts:write

  '
source_yaml_url: https://artifacts.apis.io/callin-io/scopes/callin-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- AI Voice Agents
- Voice AI
- Telephony
- Phone Calls
- White Label
- Conversational AI
- MCP
token_bound: false
token_urls: []
---
