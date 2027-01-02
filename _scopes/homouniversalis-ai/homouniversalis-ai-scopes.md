---
api_specs:
- filename: homouniversalis-ai-a2a-api-openapi.yml
  format: yaml
  label: Homo Universalis A2a API
  slug: homouniversalis-ai-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-a2a-api-openapi.yml
- filename: homouniversalis-ai-agora-api-openapi.yml
  format: yaml
  label: Homo Universalis Agora API
  slug: homouniversalis-ai-agora-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-agora-api-openapi.yml
- filename: homouniversalis-ai-mcp-api-openapi.yml
  format: yaml
  label: Homo Universalis MCP API
  slug: homouniversalis-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-mcp-api-openapi.yml
- filename: homouniversalis-ai-sfumato-api-openapi.yml
  format: yaml
  label: Homo Universalis Sfumato API
  slug: homouniversalis-ai-sfumato-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-sfumato-api-openapi.yml
- filename: homouniversalis-ai-well-known-api-openapi.yml
  format: yaml
  label: Homo Universalis .well Known API
  slug: homouniversalis-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-well-known-api-openapi.yml
- filename: homouniversalis-ai-wing-iii-x402-sovereign-bazaar-api-openapi.yml
  format: yaml
  label: Homo Universalis Wing III x402 Sovereign Bazaar API
  slug: homouniversalis-ai-wing-iii-x402-sovereign-bazaar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/homouniversalis-ai/openapi/homouniversalis-ai-wing-iii-x402-sovereign-bazaar-api-openapi.yml
authorization_urls: []
description: ''
docs: https://homouniversalis.ai/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Homo Universalis Scopes
name_suffix: OAuth Scopes
note: 'The OpenAPI declares no oauth2 scheme; scopes come from the served RFC 9728 protected-resource document and auth.md ("Supported Scopes: read offline_access (also compatible with openid profile)").'
oauth_evidence: true
overview: 'Homo Universalis publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Homo Universalis API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Homo Universalis
provider_slug: homouniversalis-ai
schemes: []
scope_count: 8
scope_names:
- read
- offline_access
- oracle:read
- mcp:tools
- a2a:message
- agora:inscribe
- openid
- profile
scopes:
- description: Read access to the OAuth-protected MCP connectors (auth.md supported scope).
  flows: []
  scope: read
- description: Issue a 30-day refresh_token (auth.md).
  flows: []
  scope: offline_access
- description: Listed in scopes_supported of the protected-resource document.
  flows: []
  scope: oracle:read
- description: Listed in scopes_supported of the protected-resource document.
  flows: []
  scope: mcp:tools
- description: Listed in scopes_supported of the protected-resource document.
  flows: []
  scope: a2a:message
- description: Listed in scopes_supported of the protected-resource document.
  flows: []
  scope: agora:inscribe
- description: OIDC compatibility scope (auth.md).
  flows: []
  scope: openid
- description: OIDC compatibility scope (auth.md).
  flows: []
  scope: profile
slug: homouniversalis-ai-scopes
source_filename: homouniversalis-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://homouniversalis.ai/.well-known/oauth-protected-resource\ndocs: https://homouniversalis.ai/auth.md\nnote: 'The OpenAPI declares no oauth2 scheme; scopes come from the served RFC 9728 protected-resource document and auth.md (\"Supported Scopes: read offline_access (also compatible with openid profile)\").'\nscopes:\n- name: read\n  description: Read access to the OAuth-protected MCP connectors (auth.md supported scope).\n- name: offline_access\n  description: Issue a 30-day refresh_token (auth.md).\n- name: oracle:read\n  description: Listed in scopes_supported of the protected-resource document.\n- name: mcp:tools\n  description: Listed in scopes_supported of the protected-resource document.\n- name: a2a:message\n  description: Listed in scopes_supported of the protected-resource document.\n- name: agora:inscribe\n  description: Listed in scopes_supported of the protected-resource document.\n- name: openid\n  description:\
  \ OIDC compatibility scope (auth.md).\n- name: profile\n  description: OIDC compatibility scope (auth.md).\n"
source_yaml_url: https://artifacts.apis.io/homouniversalis-ai/scopes/homouniversalis-ai-scopes.yml
summary_line: 8 scopes
tags:
- Company
- MCP
- A2A
- Agents
- Verification
- Post-Quantum Cryptography
- EU Cyber Resilience Act
- x402
- Astronomy
- Security
token_bound: false
token_urls: []
---
