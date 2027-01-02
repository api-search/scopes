---
api_specs:
- filename: getissuer-ai-events-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Events API
  slug: getissuer-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-events-api-openapi.yml
- filename: getissuer-ai-facts-json-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Facts.json API
  slug: getissuer-ai-facts-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-facts-json-api-openapi.yml
- filename: getissuer-ai-llms-txt-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Llms.txt API
  slug: getissuer-ai-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-llms-txt-api-openapi.yml
- filename: getissuer-ai-mcp-api-openapi.yml
  format: yaml
  label: Allooloo Issuer MCP API
  slug: getissuer-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-mcp-api-openapi.yml
- filename: getissuer-ai-nodes-json-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Nodes.json API
  slug: getissuer-ai-nodes-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-nodes-json-api-openapi.yml
- filename: getissuer-ai-record-api-openapi.yml
  format: yaml
  label: Allooloo Issuer Record API
  slug: getissuer-ai-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-record-api-openapi.yml
- filename: getissuer-ai-well-known-api-openapi.yml
  format: yaml
  label: Allooloo Issuer .well Known API
  slug: getissuer-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getissuer-ai/openapi/getissuer-ai-well-known-api-openapi.yml
authorization_urls: []
description: ''
docs: https://getissuer.ai/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Allooloo Issuer Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Allooloo Issuer publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Allooloo Issuer API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Allooloo Issuer
provider_slug: getissuer-ai
schemes: []
scope_count: 3
scope_names:
- records:read
- events:read
- licensed:read
scopes:
- description: Listed in scopes_supported of the protected-resource metadata; requested at registration. No per-scope description is published.
  flows: []
  scope: records:read
- description: Listed in scopes_supported of the protected-resource metadata; requested at registration. No per-scope description is published.
  flows: []
  scope: events:read
- description: Listed in scopes_supported of the protected-resource metadata; requested at registration. No per-scope description is published.
  flows: []
  scope: licensed:read
slug: getissuer-ai-scopes
source_filename: getissuer-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://getissuer.ai/.well-known/oauth-protected-resource (scopes_supported) ; https://getissuer.ai/auth.md\ndocs: https://getissuer.ai/auth.md\nscopes:\n- name: records:read\n  description: Listed in scopes_supported of the protected-resource metadata; requested at registration. No per-scope description is published.\n- name: events:read\n  description: Listed in scopes_supported of the protected-resource metadata; requested at registration. No per-scope description is published.\n- name: licensed:read\n  description: Listed in scopes_supported of the protected-resource metadata; requested at registration. No per-scope description is published.\n"
source_yaml_url: https://artifacts.apis.io/getissuer-ai/scopes/getissuer-ai-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Capital Markets
- Financial Data
- MCP
- AI Agents
- Issuer Data
- x402
- Know Your Product
token_bound: false
token_urls: []
---
