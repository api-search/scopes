---
api_specs:
- filename: mobz-io-public-api-openapi-generated.yml
  format: yaml
  label: Mobzio Public API
  slug: public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobz-io/openapi/_ae-authored/mobz-io-public-api-openapi-generated.yml
- filename: mobz-io-ai-api-openapi-generated.yml
  format: yaml
  label: Mobzio AI API
  slug: ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobz-io/openapi/_ae-authored/mobz-io-ai-api-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://app.mobz.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Mobzio Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Mobzio publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Mobzio API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Mobzio
provider_slug: mobz-io
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: 'View only: an OAuth connection with view-only permission does not see the link-creation tool.'
  flows: []
  scope: read
- description: View and create links (enables mobzio_create_link).
  flows: []
  scope: write
slug: mobz-io-scopes
source_filename: mobz-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.mobz.io/.well-known/oauth-authorization-server\n- https://app.mobz.io/docs/mcp\ndocs: https://app.mobz.io/docs/mcp\nscopes:\n- name: read\n  description: 'View only: an OAuth connection with view-only permission does not see the link-creation tool.'\n- name: write\n  description: View and create links (enables mobzio_create_link).\n"
source_yaml_url: https://artifacts.apis.io/mobz-io/scopes/mobz-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Deep Linking
- Link Shortening
- Marketing Analytics
- Attribution
- Marketplace
- E-Commerce
- MCP
- Artificial Intelligence
- Russia
token_bound: false
token_urls: []
---
