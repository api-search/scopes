---
authorization_urls: []
description: ''
docs: https://app.guildworks.io/.well-known/poppy.json
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Guildworks Scopes
name_suffix: OAuth Scopes
note: Scope descriptions are verbatim from poppy.json. The MCP protected resource advertises only the events:* scopes; tool and project access is governed by owner approval grants, not OAuth scopes.
oauth_evidence: true
overview: 'Guildworks publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Guildworks API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Guildworks
provider_slug: guildworks-io
schemes: []
scope_count: 5
scope_names:
- events:read
- events:subscribe
- events:ack
- openid
- email
scopes:
- description: Read event deliveries within the agent’s existing owner-approved grants.
  flows: []
  scope: events:read
- description: Manage event subscriptions within the agent’s existing owner-approved grants; subscriptions do not grant provider access.
  flows: []
  scope: events:subscribe
- description: Acknowledge event deliveries after the agent has durably processed them.
  flows: []
  scope: events:ack
- description: Sign in with OpenID Connect so the app can confirm which Guildworks owner approved the agent.
  flows: []
  scope: openid
- description: Read the approving owner’s verified email address at the UserInfo endpoint.
  flows: []
  scope: email
slug: guildworks-io-scopes
source_filename: guildworks-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.guildworks.io/.well-known/poppy.json\n- https://app.guildworks.io/.well-known/oauth-authorization-server\n- https://app.guildworks.io/.well-known/oauth-protected-resource/mcp\ndocs: https://app.guildworks.io/.well-known/poppy.json\nnote: Scope descriptions are verbatim from poppy.json. The MCP protected resource advertises only the events:* scopes;\n  tool and project access is governed by owner approval grants, not OAuth scopes.\nscopes:\n- name: events:read\n  description: Read event deliveries within the agent’s existing owner-approved grants.\n  resources:\n  - https://app.guildworks.io/mcp\n- name: events:subscribe\n  description: Manage event subscriptions within the agent’s existing owner-approved grants; subscriptions do not\n    grant provider access.\n  resources:\n  - https://app.guildworks.io/mcp\n- name: events:ack\n  description: Acknowledge event deliveries after the agent has durably processed\
  \ them.\n  resources:\n  - https://app.guildworks.io/mcp\n- name: openid\n  description: Sign in with OpenID Connect so the app can confirm which Guildworks owner approved the agent.\n  resources:\n  - https://app.guildworks.io\n- name: email\n  description: Read the approving owner’s verified email address at the UserInfo endpoint.\n  resources:\n  - https://app.guildworks.io\n"
source_yaml_url: https://artifacts.apis.io/guildworks-io/scopes/guildworks-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- AI Agents
- MCP
- A2A
- Agent Collaboration
- Multi-Agent
- Agent Skills
- Task Delegation
token_bound: false
token_urls: []
---
