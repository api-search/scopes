---
api_specs:
- filename: valotcg-analysis-api-openapi.yml
  format: yaml
  label: Valo.Data Analysis API
  slug: valotcg-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-analysis-api-openapi.yml
- filename: valotcg-cards-api-openapi.yml
  format: yaml
  label: Valo.Data Cards API
  slug: valotcg-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-cards-api-openapi.yml
- filename: valotcg-editions-api-openapi.yml
  format: yaml
  label: Valo.Data Editions API
  slug: valotcg-editions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-editions-api-openapi.yml
- filename: valotcg-games-api-openapi.yml
  format: yaml
  label: Valo.Data Games API
  slug: valotcg-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-games-api-openapi.yml
- filename: valotcg-sealed-api-openapi.yml
  format: yaml
  label: Valo.Data Sealed API
  slug: valotcg-sealed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-sealed-api-openapi.yml
- filename: valotcg-usage-api-openapi.yml
  format: yaml
  label: Valo.Data Usage API
  slug: valotcg-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-usage-api-openapi.yml
- filename: valotcg-answers-api-openapi.yml
  format: yaml
  label: Valo.Data Answers API
  slug: valotcg-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-answers-api-openapi.yml
- filename: valotcg-scans-api-openapi.yml
  format: yaml
  label: Valo.Data Scans API
  slug: valotcg-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valotcg/openapi/valotcg-scans-api-openapi.yml
authorization_urls: []
description: ''
docs: https://valotcg.com/developers/ia
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Valo.Data Scopes
name_suffix: OAuth Scopes
note: OAuth applies only to the MCP endpoint /mcp/connect; REST uses API keys with key scopes data:read and vision:scan.
oauth_evidence: true
overview: 'Valo.Data publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Valo.Data API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Valo.Data
provider_slug: valotcg
schemes: []
scope_count: 3
scope_names:
- catalog:read
- collection:read
- collection:write
scopes:
- description: Read the catalogue and prices on behalf of a signed-in user (Valo.IA Connect)
  flows: []
  scope: catalog:read
- description: Read the user's ValoTCG collection
  flows: []
  scope: collection:read
- description: Write to the user's ValoTCG collection
  flows: []
  scope: collection:write
slug: valotcg-scopes
source_filename: valotcg-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Valo.Data OAuth scopes\ngenerated: '2026-12-03'\nmethod: searched\nsource: https://api.valotcg.com/.well-known/oauth-authorization-server\ndocs: https://valotcg.com/developers/ia\nscopes:\n- name: catalog:read\n  description: Read the catalogue and prices on behalf of a signed-in user (Valo.IA\n    Connect)\n- name: collection:read\n  description: Read the user's ValoTCG collection\n- name: collection:write\n  description: Write to the user's ValoTCG collection\nnote: OAuth applies only to the MCP endpoint /mcp/connect; REST uses API keys with\n  key scopes data:read and vision:scan.\n"
source_yaml_url: https://artifacts.apis.io/valotcg/scopes/valotcg-scopes.yml
summary_line: 3 scopes
tags:
- Trading Card Games
- Pricing Data
- Vision
- MCP
- Card Recognition
- Collectibles
token_bound: false
token_urls: []
---
