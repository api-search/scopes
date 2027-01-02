---
api_specs:
- filename: maxaeo-ai-openapi-generated.yml
  format: yaml
  label: MaxAEO AI Visibility API
  slug: ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxaeo-ai/openapi/_ae-authored/maxaeo-ai-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://maxaeo.ai/docs/developers/maxaeo-api.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: MaxAEO Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'MaxAEO publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the MaxAEO API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MaxAEO
provider_slug: maxaeo-ai
schemes: []
scope_count: 2
scope_names:
- mcp
- brand:read
scopes:
- description: MCP server access (default when scope omitted)
  flows: []
  scope: mcp
- description: Read-only access to brands monitored on the MaxAEO dashboard
  flows: []
  scope: brand:read
slug: maxaeo-ai-scopes
source_filename: maxaeo-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: MaxAEO OAuth scopes\ngenerated: '2026-12-18'\nmethod: searched\nsource: https://maxaeo.ai/geoapi/geodata/developer/.well-known/oauth-protected-resource\ndocs: https://maxaeo.ai/docs/developers/maxaeo-api.md\nscopes:\n- name: mcp\n  description: MCP server access (default when scope omitted)\n- name: brand:read\n  description: Read-only access to brands monitored on the MaxAEO dashboard\n"
source_yaml_url: https://artifacts.apis.io/maxaeo-ai/scopes/maxaeo-ai-scopes.yml
summary_line: 2 scopes
tags:
- AI Visibility
- Answer Engine Optimization
- Generative Engine Optimization
- Brand Monitoring
- MCP
- Search
- Marketing
token_bound: false
token_urls: []
---
