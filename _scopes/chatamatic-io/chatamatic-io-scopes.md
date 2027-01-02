---
api_specs:
- filename: chatamatic-io-openapi-generated.yml
  format: yaml
  label: Chatamatic API
  slug: chatamatic-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatamatic-io/openapi/_ae-authored/chatamatic-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://chatamatic.io/docs/api/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Chatamatic Scopes
name_suffix: OAuth Scopes
note: scopes_supported as served anonymously by the authorization-server and protected-resource metadata. The REST API docs name the matching key permissions in prose.
oauth_evidence: true
overview: 'Chatamatic publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Chatamatic API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Chatamatic
provider_slug: chatamatic-io
schemes: []
scope_count: 7
scope_names:
- mcp:use
- campaigns:read
- campaigns:write
- leads:read
- leads:write
- analytics:read
- channels:read
scopes:
- description: Use the Chatamatic MCP server.
  flows: []
  scope: mcp:use
- description: 'Read campaigns (docs permission "Read campaigns": list and read campaigns and their posts).'
  flows: []
  scope: campaigns:read
- description: 'Docs permission "Create and edit campaigns": create, edit, duplicate and delete campaigns, and change their status.'
  flows: []
  scope: campaigns:write
- description: 'Docs permission "Read leads": list, count and export leads.'
  flows: []
  scope: leads:read
- description: 'Docs permission "Update and delete leads": change and delete leads.'
  flows: []
  scope: leads:write
- description: 'Docs permission "Read analytics and trigger history": analytics, exports and the trigger log.'
  flows: []
  scope: analytics:read
- description: 'Docs permission "Read connected accounts and posts": connected accounts, their health, synced posts, and GET /workspaces/{id}.'
  flows: []
  scope: channels:read
slug: chatamatic-io-scopes
source_filename: chatamatic-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://app.chatamatic.io/.well-known/oauth-authorization-server\n- https://mcp.chatamatic.io/.well-known/oauth-protected-resource\ndocs: https://chatamatic.io/docs/api/\nnote: scopes_supported as served anonymously by the authorization-server and protected-resource metadata. The REST API docs name the matching key permissions in prose.\nscopes:\n- name: mcp:use\n  description: Use the Chatamatic MCP server.\n- name: campaigns:read\n  description: 'Read campaigns (docs permission \"Read campaigns\": list and read campaigns and their posts).'\n- name: campaigns:write\n  description: 'Docs permission \"Create and edit campaigns\": create, edit, duplicate and delete campaigns, and change their status.'\n- name: leads:read\n  description: 'Docs permission \"Read leads\": list, count and export leads.'\n- name: leads:write\n  description: 'Docs permission \"Update and delete leads\": change and delete leads.'\n- name: analytics:read\n\
  \  description: 'Docs permission \"Read analytics and trigger history\": analytics, exports and the trigger log.'\n- name: channels:read\n  description: 'Docs permission \"Read connected accounts and posts\": connected accounts, their health, synced posts, and GET /workspaces/{id}.'\n"
source_yaml_url: https://artifacts.apis.io/chatamatic-io/scopes/chatamatic-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Social Media
- Marketing Automation
- Instagram
- Messaging
- Lead Generation
- MCP
- Chatbots
token_bound: false
token_urls: []
---
