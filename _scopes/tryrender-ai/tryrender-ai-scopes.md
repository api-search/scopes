---
api_specs:
- filename: tryrender-ai-account-api-openapi.yml
  format: yaml
  label: Render Account API
  slug: tryrender-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-account-api-openapi.yml
- filename: tryrender-ai-actions-api-openapi.yml
  format: yaml
  label: Render Actions API
  slug: tryrender-ai-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-actions-api-openapi.yml
- filename: tryrender-ai-ads-api-openapi.yml
  format: yaml
  label: Render Ads API
  slug: tryrender-ai-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-ads-api-openapi.yml
- filename: tryrender-ai-assets-api-openapi.yml
  format: yaml
  label: Render Assets API
  slug: tryrender-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-assets-api-openapi.yml
- filename: tryrender-ai-brands-api-openapi.yml
  format: yaml
  label: Render Brands API
  slug: tryrender-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-brands-api-openapi.yml
- filename: tryrender-ai-cards-api-openapi.yml
  format: yaml
  label: Render Cards API
  slug: tryrender-ai-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-cards-api-openapi.yml
- filename: tryrender-ai-chats-api-openapi.yml
  format: yaml
  label: Render Chats API
  slug: tryrender-ai-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-chats-api-openapi.yml
- filename: tryrender-ai-generations-api-openapi.yml
  format: yaml
  label: Render Generations API
  slug: tryrender-ai-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-generations-api-openapi.yml
- filename: tryrender-ai-models-api-openapi.yml
  format: yaml
  label: Render Models API
  slug: tryrender-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-models-api-openapi.yml
- filename: tryrender-ai-products-api-openapi.yml
  format: yaml
  label: Render Products API
  slug: tryrender-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-products-api-openapi.yml
- filename: tryrender-ai-uploads-api-openapi.yml
  format: yaml
  label: Render Uploads API
  slug: tryrender-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-uploads-api-openapi.yml
- filename: tryrender-ai-webhooks-api-openapi.yml
  format: yaml
  label: Render Webhooks API
  slug: tryrender-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tryrender-ai/openapi/tryrender-ai-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://tryrender.ai/docs/api
flows:
- authorization_code (PKCE S256)
- refresh_token
kind: oauth-scopes
layout: scope
method: searched
name: Render Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Render publishes 1 OAuth 2.0 scope via the authorization_code (PKCE S256) and refresh_token flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Render API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Render
provider_slug: tryrender-ai
schemes: []
scope_count: 1
scope_names:
- ads
scopes:
- description: The single scope for MCP client connections; each connection is a key on the person's account, revocable from the API & MCP page.
  flows: []
  scope: ads
slug: tryrender-ai-scopes
source_filename: tryrender-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://tryrender.ai/docs/api\ndocs: https://tryrender.ai/docs/api\nflows:\n- authorization_code (PKCE S256)\n- refresh_token\nauthorization_server: https://tryrender.ai\ntoken_lifetimes:\n  access: 24 hours\n  refresh: 90 days\nscopes:\n- name: ads\n  description: The single scope for MCP client connections; each connection is a key on the person's account, revocable from the API & MCP page.\n  evidence:\n  - https://tryrender.ai/.well-known/oauth-protected-resource\n  - https://tryrender.ai/docs/api\n"
source_yaml_url: https://artifacts.apis.io/tryrender-ai/scopes/tryrender-ai-scopes.yml
summary_line: 1 scope · authorization_code (PKCE S256)/refresh_token
tags:
- Advertising
- Marketing
- Artificial Intelligence
- Video Generation
- Social Media
- Small Business
- MCP
- Video Ads
- Social media ads
token_bound: false
token_urls: []
---
