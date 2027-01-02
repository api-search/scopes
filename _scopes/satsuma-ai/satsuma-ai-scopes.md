---
authorization_urls: []
description: ''
docs: https://github.com/satsuma-ai/satsuma-platform-mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Satsuma AI Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Satsuma AI publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Satsuma AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Satsuma AI
provider_slug: satsuma-ai
schemes: []
scope_count: 2
scope_names:
- openid
- email
scopes:
- description: OpenID Connect sign-in (scopes_supported on the protected-resource metadata; also named in the WWW-Authenticate challenge).
  flows: []
  scope: openid
- description: Email address of the signed-in Satsuma Platform member.
  flows: []
  scope: email
slug: satsuma-ai-scopes
source_filename: satsuma-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://satsuma-mcp.platform.satsuma.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://github.com/satsuma-ai/satsuma-platform-mcp\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (scopes_supported on the protected-resource metadata; also named in the WWW-Authenticate challenge).\n- name: email\n  description: Email address of the signed-in Satsuma Platform member.\n"
source_yaml_url: https://artifacts.apis.io/satsuma-ai/scopes/satsuma-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- MCP
- MCP apps
- AI Agents
- WebMCP
- Connectors
- Developer Tools
token_bound: false
token_urls: []
---
