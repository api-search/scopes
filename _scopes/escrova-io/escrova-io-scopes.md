---
api_specs:
- filename: escrova-io-openapi-generated.yml
  format: yaml
  label: Escrova API
  slug: escrova-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/escrova-io/openapi/_ae-authored/escrova-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://www.escrova.io/llms.txt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Escrova Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Escrova publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Escrova API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Escrova
provider_slug: escrova-io
schemes: []
scope_count: 4
scope_names:
- mcp:account
- buy
- sell
- addresses
scopes:
- description: OAuth scope advertised by the MCP protected-resource and authorization-server metadata for the person assistant endpoint.
  flows: []
  scope: mcp:account
- description: Prepare orders only; the person approves and pays.
  flows: []
  scope: buy
- description: Draft listings only; the seller publishes.
  flows: []
  scope: sell
- description: Read saved addresses only.
  flows: []
  scope: addresses
slug: escrova-io-scopes
source_filename: escrova-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.escrova.io/.well-known/oauth-protected-resource/api/mcp\n- https://www.escrova.io/.well-known/oauth-authorization-server\n- https://www.escrova.io/auth.md\ndocs: https://www.escrova.io/llms.txt\nscopes:\n- name: mcp:account\n  description: OAuth scope advertised by the MCP protected-resource and authorization-server metadata for the person assistant endpoint.\n  source: https://www.escrova.io/.well-known/oauth-protected-resource/api/mcp\n- name: buy\n  kind: delegation-grant\n  description: Prepare orders only; the person approves and pays.\n  source: https://www.escrova.io/auth.md\n- name: sell\n  kind: delegation-grant\n  description: Draft listings only; the seller publishes.\n  source: https://www.escrova.io/auth.md\n- name: addresses\n  kind: delegation-grant\n  description: Read saved addresses only.\n  source: https://www.escrova.io/auth.md\n"
source_yaml_url: https://artifacts.apis.io/escrova-io/scopes/escrova-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Commerce
- Shopping
- Product Search
- Marketplace
- Crypto Payments
- Stablecoins
- Solana
- Escrow
- MCP
- Agentic Commerce
token_bound: false
token_urls: []
---
