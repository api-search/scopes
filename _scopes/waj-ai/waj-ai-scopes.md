---
api_specs:
- filename: waj-ai-a2a-api-openapi.yml
  format: yaml
  label: WAJ A2a API
  slug: waj-ai-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-a2a-api-openapi.yml
- filename: waj-ai-blog-api-openapi.yml
  format: yaml
  label: WAJ Blog API
  slug: waj-ai-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-blog-api-openapi.yml
- filename: waj-ai-blog-markdown-api-openapi.yml
  format: yaml
  label: WAJ Blog Markdown API
  slug: waj-ai-blog-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-blog-markdown-api-openapi.yml
- filename: waj-ai-blog-search-api-openapi.yml
  format: yaml
  label: WAJ Blog Search API
  slug: waj-ai-blog-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-blog-search-api-openapi.yml
- filename: waj-ai-docs-markdown-api-openapi.yml
  format: yaml
  label: WAJ Docs Markdown API
  slug: waj-ai-docs-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-docs-markdown-api-openapi.yml
- filename: waj-ai-docs-search-api-openapi.yml
  format: yaml
  label: WAJ Docs Search API
  slug: waj-ai-docs-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-docs-search-api-openapi.yml
- filename: waj-ai-docs-sidebar-api-openapi.yml
  format: yaml
  label: WAJ Docs Sidebar API
  slug: waj-ai-docs-sidebar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waj-ai/openapi/waj-ai-docs-sidebar-api-openapi.yml
authorization_urls: []
description: ''
docs: https://waj.ai/docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: WAJ Scopes
name_suffix: OAuth Scopes
note: The MCP connector (mcp.waj.ai) publishes no scopes_supported; access there is chosen at sign-in as Read only or Read and make changes, bounded by the user's WAJ role permissions (Access AI data, Perform AI actions) per https://waj.ai/ai-connectors.
oauth_evidence: true
overview: 'WAJ publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the WAJ API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: WAJ
provider_slug: waj-ai
schemes: []
scope_count: 5
scope_names:
- read:blog
- read:docs
- read:api
- write:blog
- write:docs
scopes:
- description: ''
  flows: []
  scope: read:blog
- description: ''
  flows: []
  scope: read:docs
- description: ''
  flows: []
  scope: read:api
- description: ''
  flows: []
  scope: write:blog
- description: ''
  flows: []
  scope: write:docs
slug: waj-ai-scopes
source_filename: waj-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://waj.ai/.well-known/oauth-protected-resource\ndocs: https://waj.ai/docs\nresource: https://waj.ai/api\nscopes:\n- name: read:blog\n  description: null\n  source: scopes_supported in the protected-resource metadata; no descriptions published\n- name: read:docs\n  description: null\n  source: scopes_supported in the protected-resource metadata; no descriptions published\n- name: read:api\n  description: null\n  source: scopes_supported in the protected-resource metadata; no descriptions published\n- name: write:blog\n  description: null\n  source: scopes_supported in the protected-resource metadata; no descriptions published\n- name: write:docs\n  description: null\n  source: scopes_supported in the protected-resource metadata; no descriptions published\nnote: The MCP connector (mcp.waj.ai) publishes no scopes_supported; access there is chosen at sign-in as Read only or Read and make changes, bounded by the user's WAJ\
  \ role permissions (Access AI data, Perform AI actions) per https://waj.ai/ai-connectors.\n"
source_yaml_url: https://artifacts.apis.io/waj-ai/scopes/waj-ai-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Salon
- Booking
- Point-of-Sale
- Business Management
- MCP
- A2A
- Healthcare
- Middle East
token_bound: false
token_urls: []
---
