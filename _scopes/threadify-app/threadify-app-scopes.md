---
authorization_urls:
- https://www.threadify.app/api/mcp/oauth/authorize
description: ''
docs: https://www.threadify.app/agent-setup.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Threadify Scopes
name_suffix: OAuth Scopes
note: Scope names come from scopes_supported. Threadify publishes no description for each scope, so none is given.
oauth_evidence: true
overview: 'Threadify publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Threadify API on a user''s behalf.


  Tokens are issued from https://www.threadify.app/api/mcp/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Threadify
provider_slug: threadify-app
schemes: []
scope_count: 7
scope_names:
- all_access
- read
- content
- publish
- brain
- replies
- analytics
scopes:
- description: ''
  flows: []
  scope: all_access
- description: ''
  flows: []
  scope: read
- description: ''
  flows: []
  scope: content
- description: ''
  flows: []
  scope: publish
- description: ''
  flows: []
  scope: brain
- description: ''
  flows: []
  scope: replies
- description: ''
  flows: []
  scope: analytics
slug: threadify-app-scopes
source_filename: threadify-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://www.threadify.app/.well-known/oauth-authorization-server\ndocs: https://www.threadify.app/agent-setup.md\nnote: Scope names come from scopes_supported. Threadify publishes no description for each scope, so none is given.\nauthorization_url: https://www.threadify.app/api/mcp/oauth/authorize\ntoken_url: https://www.threadify.app/api/mcp/oauth/token\nscopes:\n- name: all_access\n  scheme: oauth2\n- name: read\n  scheme: oauth2\n- name: content\n  scheme: oauth2\n- name: publish\n  scheme: oauth2\n- name: brain\n  scheme: oauth2\n- name: replies\n  scheme: oauth2\n- name: analytics\n  scheme: oauth2\n"
source_yaml_url: https://artifacts.apis.io/threadify-app/scopes/threadify-app-scopes.yml
summary_line: 7 scopes
tags:
- Company
- MCP
- Social Media
- Publishing
- Scheduling
- Content Creation
- Threads
- AI Agents
token_bound: false
token_urls:
- https://www.threadify.app/api/mcp/oauth/token
---
