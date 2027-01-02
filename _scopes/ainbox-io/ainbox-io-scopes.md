---
authorization_urls: []
description: ''
docs: https://ainbox.io/connect
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: aInbox Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'aInbox publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the aInbox API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: aInbox
provider_slug: ainbox-io
schemes: []
scope_count: 2
scope_names:
- messages:read
- messages:write
scopes:
- description: Read access to the account's aInbox messages (listed in scopes_supported of the protected-resource and authorization-server metadata; the provider publishes no per-scope description).
  flows: []
  scope: messages:read
- description: Write access to send and reply to messages (listed in scopes_supported; the provider publishes no per-scope description).
  flows: []
  scope: messages:write
slug: ainbox-io-scopes
source_filename: ainbox-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.ainbox.io/.well-known/oauth-protected-resource\ndocs: https://ainbox.io/connect\nscopes:\n- name: messages:read\n  description: Read access to the account's aInbox messages (listed in scopes_supported of the protected-resource and authorization-server metadata; the provider publishes no per-scope description).\n  source: https://mcp.ainbox.io/.well-known/oauth-protected-resource\n- name: messages:write\n  description: Write access to send and reply to messages (listed in scopes_supported; the provider publishes no per-scope description).\n  source: https://mcp.ainbox.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/ainbox-io/scopes/ainbox-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Email
- AI Agents
- MCP
- Messaging
- Inbox
- OAuth
token_bound: false
token_urls: []
---
