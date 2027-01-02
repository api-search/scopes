---
authorization_urls: []
description: ''
docs: https://www.contentcamel.io/help/ai-assistants/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Content Camel Scopes
name_suffix: OAuth Scopes
note: Scopes for the Content Camel MCP server OAuth authorization server (mcp.contentcamel.io). Descriptions quoted from the help page.
oauth_evidence: true
overview: 'Content Camel publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Content Camel API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Content Camel
provider_slug: contentcamel-io
schemes: []
scope_count: 6
scope_names:
- content:read
- sites:write
- engagement:read
- analytics:read
- openid
- email
scopes:
- description: lets the assistant search and read your content library.
  flows: []
  scope: content:read
- description: lets the assistant create prospect sites and share links for you.
  flows: []
  scope: sites:write
- description: lets the assistant see who opened the links you shared.
  flows: []
  scope: engagement:read
- description: lets the assistant see team and content performance. Admins only.
  flows: []
  scope: analytics:read
- description: OpenID Connect sign-in scope (listed in scopes_supported; not described on the help page).
  flows: []
  scope: openid
- description: Email claim scope (listed in scopes_supported; not described on the help page).
  flows: []
  scope: email
slug: contentcamel-io-scopes
source_filename: contentcamel-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://mcp.contentcamel.io/.well-known/oauth-protected-resource\n- https://mcp.contentcamel.io/.well-known/oauth-authorization-server\n- https://www.contentcamel.io/help/ai-assistants/\ndocs: https://www.contentcamel.io/help/ai-assistants/\nnote: Scopes for the Content Camel MCP server OAuth authorization server (mcp.contentcamel.io). Descriptions quoted\n  from the help page.\nscopes:\n- name: content:read\n  description: lets the assistant search and read your content library.\n- name: sites:write\n  description: lets the assistant create prospect sites and share links for you.\n- name: engagement:read\n  description: lets the assistant see who opened the links you shared.\n- name: analytics:read\n  description: lets the assistant see team and content performance. Admins only.\n- name: openid\n  description: OpenID Connect sign-in scope (listed in scopes_supported; not described on the help page).\n- name: email\n  description:\
  \ Email claim scope (listed in scopes_supported; not described on the help page).\n"
source_yaml_url: https://artifacts.apis.io/contentcamel-io/scopes/contentcamel-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Sales Enablement
- Content Management
- Sales Content
- MCP
- Marketing
- CRM Integration
- AI Assistant
token_bound: false
token_urls: []
---
