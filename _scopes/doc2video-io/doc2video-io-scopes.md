---
api_specs:
- filename: doc2video-io-openapi-generated.yml
  format: yaml
  label: doc2video API
  slug: doc2video-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/doc2video-io/openapi/_ae-authored/doc2video-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://unpkg.com/doc2video@0.2.3/API.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Doc2Video Scopes
name_suffix: OAuth Scopes
note: Scopes apply to the OAuth flow for /mcp only; REST API keys carry full account access and have no scopes.
oauth_evidence: true
overview: 'Doc2Video publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Doc2Video API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Doc2Video
provider_slug: doc2video-io
schemes: []
scope_count: 2
scope_names:
- d2v
- offline_access
scopes:
- description: Access to the doc2video account through the hosted MCP server (the only scope in oauth-protected-resource scopes_supported).
  flows: []
  scope: d2v
- description: Issue a refresh token (listed in the authorization server scopes_supported).
  flows: []
  scope: offline_access
slug: doc2video-io-scopes
source_filename: doc2video-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://doc2video.io/.well-known/oauth-authorization-server\n- https://doc2video.io/.well-known/oauth-protected-resource\ndocs: https://unpkg.com/doc2video@0.2.3/API.md\nscopes:\n- name: d2v\n  description: Access to the doc2video account through the hosted MCP server (the only scope in oauth-protected-resource\n    scopes_supported).\n  resource: https://doc2video.io/mcp\n- name: offline_access\n  description: Issue a refresh token (listed in the authorization server scopes_supported).\nnote: Scopes apply to the OAuth flow for /mcp only; REST API keys carry full account access and have no scopes.\n"
source_yaml_url: https://artifacts.apis.io/doc2video-io/scopes/doc2video-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Artificial Intelligence
- Video Generation
- Generative AI
- Documents
- MCP
- Content Creation
token_bound: false
token_urls: []
---
