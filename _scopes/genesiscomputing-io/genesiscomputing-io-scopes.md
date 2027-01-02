---
api_specs:
- filename: genesiscomputing-io-core-openapi-generated.yml
  format: yaml
  label: Genesis Core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesiscomputing-io/openapi/_ae-authored/genesiscomputing-io-core-openapi-generated.yml
- filename: genesiscomputing-io-genesis-openapi-generated.yml
  format: yaml
  label: Genesis Platform API
  slug: genesis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesiscomputing-io/openapi/_ae-authored/genesiscomputing-io-genesis-openapi-generated.yml
- filename: genesiscomputing-io-genesis-prover-openapi-generated.yml
  format: yaml
  label: Genesis Prover API
  slug: genesis-prover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesiscomputing-io/openapi/_ae-authored/genesiscomputing-io-genesis-prover-openapi-generated.yml
- filename: genesiscomputing-io-setup-openapi-generated.yml
  format: yaml
  label: Genesis Setup API
  slug: setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/genesiscomputing-io/openapi/_ae-authored/genesiscomputing-io-setup-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Genesis Computing Scopes
name_suffix: OAuth Scopes
note: Scope names are from the protected-resource metadata; descriptions are the standard meanings of the OIDC scopes and the gateway's documented purpose, not provider-published scope descriptions.
oauth_evidence: true
overview: 'Genesis Computing publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Genesis Computing API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Genesis Computing
provider_slug: genesiscomputing-io
schemes: []
scope_count: 4
scope_names:
- openid
- email
- offline_access
- tryme:mcp
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: The signed-in account email
  flows: []
  scope: email
- description: Refresh tokens
  flows: []
  scope: offline_access
- description: Access to the signed-in person's Genesis (Try Me) through the hosted MCP gateway
  flows: []
  scope: tryme:mcp
slug: genesiscomputing-io-scopes
source_filename: genesiscomputing-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Genesis Computing OAuth scopes\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://mcp.genesiscomputing.io/.well-known/oauth-protected-resource\nauthorization_server: https://mcp.genesiscomputing.io\nresource: https://mcp.genesiscomputing.io/mcp\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: email\n  description: The signed-in account email\n- name: offline_access\n  description: Refresh tokens\n- name: tryme:mcp\n  description: Access to the signed-in person's Genesis (Try Me) through the hosted MCP gateway\nnote: Scope names are from the protected-resource metadata; descriptions are the standard meanings of the OIDC scopes and\n  the gateway's documented purpose, not provider-published scope descriptions.\n"
source_yaml_url: https://artifacts.apis.io/genesiscomputing-io/scopes/genesiscomputing-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Data Engineering
- Data Management
- MCP
- Snowflake
- Databricks
- SCIM
token_bound: false
token_urls: []
---
