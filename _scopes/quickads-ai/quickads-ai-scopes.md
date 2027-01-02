---
api_specs:
- filename: quickads-ai-public-docs-openapi.yml
  format: yaml
  label: QuickAds Public Documentation API
  slug: public-documentation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickads-ai/openapi/quickads-ai-public-docs-openapi.yml
- filename: quickads-ai-public-offers-openapi.yml
  format: yaml
  label: QuickAds Public Software-Plan Catalogue API
  slug: public-software-plan-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quickads-ai/openapi/quickads-ai-public-offers-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: QuickAds Scopes
name_suffix: OAuth Scopes
note: The developers page states it does not advertise a granular permission model.
oauth_evidence: true
overview: 'QuickAds publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the QuickAds API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: QuickAds
provider_slug: quickads-ai
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the QuickAds MCP servers on behalf of the signed-in QuickAds account (the only scope advertised in scopes_supported).
  flows: []
  scope: mcp
slug: quickads-ai-scopes
source_filename: quickads-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://api.brandbooster.ai/.well-known/oauth-authorization-server + https://api.brandbooster.ai/.well-known/oauth-protected-resource/mcp-discover\nscopes:\n- name: mcp\n  description: Access to the QuickAds MCP servers on behalf of the signed-in QuickAds account (the only scope advertised in scopes_supported).\nnote: The developers page states it does not advertise a granular permission model.\n"
source_yaml_url: https://artifacts.apis.io/quickads-ai/scopes/quickads-ai-scopes.yml
summary_line: 1 scope
tags:
- Company
- Advertising
- Ad Creative
- Generative AI
- Marketing
- MCP
- Video
- Ad Library
token_bound: false
token_urls: []
---
