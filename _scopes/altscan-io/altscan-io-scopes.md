---
api_specs:
- filename: altscan-io-addresses-api-openapi.yml
  format: yaml
  label: Altscan Addresses API
  slug: altscan-io-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-addresses-api-openapi.yml
- filename: altscan-io-blocks-api-openapi.yml
  format: yaml
  label: Altscan Blocks API
  slug: altscan-io-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-blocks-api-openapi.yml
- filename: altscan-io-bnbscan-com-rest-api-api-openapi.yml
  format: yaml
  label: Altscan BNBScan.com REST API
  slug: altscan-io-bnbscan-com-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-bnbscan-com-rest-api-api-openapi.yml
- filename: altscan-io-contracts-api-openapi.yml
  format: yaml
  label: Altscan Contracts API
  slug: altscan-io-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-contracts-api-openapi.yml
- filename: altscan-io-ethscan-io-rest-api-api-openapi.yml
  format: yaml
  label: Altscan EthScan.io REST API
  slug: altscan-io-ethscan-io-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-ethscan-io-rest-api-api-openapi.yml
- filename: altscan-io-stats-api-openapi.yml
  format: yaml
  label: Altscan Stats API
  slug: altscan-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-stats-api-openapi.yml
- filename: altscan-io-tokens-api-openapi.yml
  format: yaml
  label: Altscan Tokens API
  slug: altscan-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-tokens-api-openapi.yml
- filename: altscan-io-transactions-api-openapi.yml
  format: yaml
  label: Altscan Transactions API
  slug: altscan-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-transactions-api-openapi.yml
authorization_urls: []
description: ''
docs: https://altscan.io/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Altscan Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Altscan publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Altscan API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Altscan
provider_slug: altscan-io
schemes: []
scope_count: 2
scope_names:
- mcp
- api
scopes:
- description: Call https://altscan.io/mcp with a bearer token so the rate limit counts per address instead of per IP.
  flows: []
  scope: mcp
- description: Bearer access wherever an API key works on that explorer, counted per address; does not manage keys or webhooks.
  flows: []
  scope: api
slug: altscan-io-scopes
source_filename: altscan-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Altscan OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://altscan.io/auth.md\ndocs: https://altscan.io/auth.md\nscopes:\n- scope: mcp\n  server: https://altscan.io\n  description: Call https://altscan.io/mcp with a bearer token so the rate limit counts per address instead of per IP.\n  evidence: https://altscan.io/.well-known/oauth-authorization-server scopes_supported\n- scope: api\n  server: https://ethscan.io (and https://bnbscan.com)\n  description: Bearer access wherever an API key works on that explorer, counted per address; does not manage keys or webhooks.\n  evidence: https://ethscan.io/.well-known/oauth-protected-resource scopes_supported\ndocs_also:\n- https://ethscan.io/auth.md\n"
source_yaml_url: https://artifacts.apis.io/altscan-io/scopes/altscan-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Blockchain
- Block Explorer
- Ethereum
- BNB Chain
- Open Source
- Web3
- MCP
token_bound: false
token_urls: []
---
