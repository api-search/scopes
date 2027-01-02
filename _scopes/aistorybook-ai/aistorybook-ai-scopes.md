---
authorization_urls: []
description: ''
docs: https://aistorybook.ai/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AI Storybook Scopes
name_suffix: OAuth Scopes
note: Only standard OpenID Connect scopes are published; there are no fine-grained resource scopes. The token is audience-bound to https://aistorybook.ai/mcp.
oauth_evidence: true
overview: 'AI Storybook publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AI Storybook API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AI Storybook
provider_slug: aistorybook-ai
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: Basic profile (name).
  flows: []
  scope: profile
- description: Email address and verification status.
  flows: []
  scope: email
- description: Refresh token so the client stays connected.
  flows: []
  scope: offline_access
slug: aistorybook-ai-scopes
source_filename: aistorybook-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://aistorybook.ai/.well-known/oauth-protected-resource\ndocs: https://aistorybook.ai/mcp-server\nnote: Only standard OpenID Connect scopes are published; there are no fine-grained resource scopes. The token is\n  audience-bound to https://aistorybook.ai/mcp.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: Basic profile (name).\n- name: email\n  description: Email address and verification status.\n- name: offline_access\n  description: Refresh token so the client stays connected.\n"
source_yaml_url: https://artifacts.apis.io/aistorybook-ai/scopes/aistorybook-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Children's Books
- Storytelling
- Image Generation
- Text-to-Speech
- MCP
- Education
token_bound: false
token_urls: []
---
