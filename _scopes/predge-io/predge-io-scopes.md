---
api_specs:
- filename: predge-io-polymarket-api-openapi.yml
  format: yaml
  label: Predge Polymarket API
  slug: predge-io-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-polymarket-api-openapi.yml
- filename: predge-io-prediction-markets-api-openapi.yml
  format: yaml
  label: Predge Prediction Markets API
  slug: predge-io-prediction-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-prediction-markets-api-openapi.yml
- filename: predge-io-settlement-risk-api-openapi.yml
  format: yaml
  label: Predge Settlement Risk API
  slug: predge-io-settlement-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-settlement-risk-api-openapi.yml
- filename: predge-io-sports-api-openapi.yml
  format: yaml
  label: Predge Sports API
  slug: predge-io-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-sports-api-openapi.yml
- filename: predge-io-verdict-api-openapi.yml
  format: yaml
  label: Predge Verdict API
  slug: predge-io-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-verdict-api-openapi.yml
authorization_urls: []
description: ''
docs: https://predge.io/docs#hosted-mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Predge Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Predge publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Predge API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Predge
provider_slug: predge-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the hosted Predge MCP server (resource https://app.predge.io/mcp), advertised in scopes_supported of the RFC 9728 protected-resource document.
  flows: []
  scope: mcp
slug: predge-io-scopes
source_filename: predge-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://predge.io/.well-known/oauth-protected-resource\n- https://app.predge.io/.well-known/oauth-protected-resource\ndocs: https://predge.io/docs#hosted-mcp\nscopes:\n- name: mcp\n  description: Access to the hosted Predge MCP server (resource https://app.predge.io/mcp), advertised in scopes_supported of the RFC 9728 protected-resource document.\n  resource: https://app.predge.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/predge-io/scopes/predge-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- AI Agents
- Payments
- x402
- Prediction Markets
- Polymarket
- Attestation
- Disputes
- Blockchain
- MCP
token_bound: false
token_urls: []
---
