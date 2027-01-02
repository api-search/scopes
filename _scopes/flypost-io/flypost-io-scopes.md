---
authorization_urls: []
description: ''
docs: https://www.flypost.io/help/connect-flypost-to-chatgpt-or-claude
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Flypost Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Flypost publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Flypost API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Flypost
provider_slug: flypost-io
schemes: []
scope_count: 1
scope_names:
- flypost
scopes:
- description: The single scope declared by Flypost's MCP OAuth 2.1 authorization server (/.well-known/oauth-authorization-server) and its protected-resource metadata. When a user authorizes an MCP client (Claude, ChatGPT, Cursor, Claude Code, VS Code or Custom) the client requests the `flypost` scope, which grants access to the connected Flypost project's tools (Brain search, post/carousel drafting, scheduling, analytics). The granted scope is tied to the project the user signs in to; ask the assistant to "list my Flypost projects" to switch between them.
  flows: []
  scope: flypost
slug: flypost-io-scopes
source_filename: flypost-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mcp.flypost.io/.well-known/oauth-authorization-server\ndocs: https://www.flypost.io/help/connect-flypost-to-chatgpt-or-claude\nscopes:\n- name: flypost\n  description: >-\n    The single scope declared by Flypost's MCP OAuth 2.1 authorization server\n    (/.well-known/oauth-authorization-server) and its protected-resource metadata. When a user\n    authorizes an MCP client (Claude, ChatGPT, Cursor, Claude Code, VS Code or Custom) the\n    client requests the `flypost` scope, which grants access to the connected Flypost project's\n    tools (Brain search, post/carousel drafting, scheduling, analytics). The granted scope is\n    tied to the project the user signs in to; ask the assistant to \"list my Flypost projects\"\n    to switch between them.\nnotes:\n- Flypost does not publish a per-operation scope taxonomy; a single coarse-grained `flypost` scope is granted.\n- The underlying LinkedIn posting permissions are held\
  \ by Flypost's own LinkedIn app and are approved separately by the user on LinkedIn when connecting a LinkedIn account.\n"
source_yaml_url: https://artifacts.apis.io/flypost-io/scopes/flypost-io-scopes.yml
summary_line: 1 scope
tags:
- LinkedIn
- Content Marketing
- Social Media Management
- AI Content Generation
- Scheduling
- Carousels
- Analytics
- Marketing
token_bound: false
token_urls: []
---
