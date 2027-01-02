---
api_specs:
- filename: astrocodex-ai-account-api-openapi-generated.yml
  format: yaml
  label: AstroCodex Account API
  slug: account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrocodex-ai/openapi/_ae-authored/astrocodex-ai-account-api-openapi-generated.yml
- filename: astrocodex-ai-engine-api-openapi-generated.yml
  format: yaml
  label: AstroCodex Engine API
  slug: engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/astrocodex-ai/openapi/_ae-authored/astrocodex-ai-engine-api-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://astrocodex.ai/api-guide
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AstroCodex Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AstroCodex publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AstroCodex API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AstroCodex
provider_slug: astrocodex-ai
schemes: []
scope_count: 3
scope_names:
- account
- rest
- rest_mcp
scopes:
- description: 'Account MCP endpoint: the user''s saved charts, techniques, transits and synastry (OAuth works only for the Account MCP endpoint, not Account REST).'
  flows: []
  scope: account
- description: Engine REST API only.
  flows: []
  scope: rest
- description: Engine REST API and the Engine MCP endpoint.
  flows: []
  scope: rest_mcp
slug: astrocodex-ai-scopes
source_filename: astrocodex-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://api.astrocodex.ai/.well-known/oauth-authorization-server\n- https://astrocodex.ai/api-guide\ndocs: https://astrocodex.ai/api-guide\nscopes:\n- name: account\n  description: 'Account MCP endpoint: the user''s saved charts, techniques, transits and synastry (OAuth works only for the\n    Account MCP endpoint, not Account REST).'\n  evidence: https://astrocodex.ai/api-guide/account-mcp\n- name: rest\n  description: Engine REST API only.\n  evidence: https://astrocodex.ai/api-guide/engine-api\n- name: rest_mcp\n  description: Engine REST API and the Engine MCP endpoint.\n  evidence: https://astrocodex.ai/api-guide/engine-mcp\n"
source_yaml_url: https://artifacts.apis.io/astrocodex-ai/scopes/astrocodex-ai-scopes.yml
summary_line: 3 scopes
tags:
- Astrology
- Artificial Intelligence
- MCP
- Calculators
- Ephemeris
- Horoscopes
- Vedic Astrology
- Western Astrology
token_bound: false
token_urls: []
---
