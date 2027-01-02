---
authorization_urls: []
description: ''
docs: https://averyiq.com/help/what-to-ask-chatgpt-or-claude
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: AveryIQ Scopes
name_suffix: OAuth Scopes
note: No per-resource or read-only scope is advertised; read and write access are not separable by scope.
oauth_evidence: true
overview: 'AveryIQ publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AveryIQ API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AveryIQ
provider_slug: averyiq
schemes: []
scope_count: 2
scope_names:
- crm
- offline_access
scopes:
- description: 'Single coarse scope for the MCP connector. Per the docs, a connected assistant "can read and change almost everything in your AveryIQ database: people, notes, groups, tasks, deals, homes, open houses, client events and your settings" but cannot send texts, emails, email blasts or invitations.'
  flows: []
  scope: crm
- description: Listed in the authorization server's scopes_supported; enables refresh tokens (grant_types_supported includes refresh_token).
  flows: []
  scope: offline_access
slug: averyiq-scopes
source_filename: averyiq-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://averyiq.app/.well-known/oauth-authorization-server\ndocs: https://averyiq.com/help/what-to-ask-chatgpt-or-claude\nscopes:\n- name: crm\n  description: 'Single coarse scope for the MCP connector. Per the docs, a connected assistant \"can read and change almost everything in your AveryIQ database: people, notes, groups, tasks, deals, homes, open houses, client events and your settings\" but cannot send texts, emails, email blasts or invitations.'\n  source: https://averyiq.app/.well-known/oauth-protected-resource/mcp\n- name: offline_access\n  description: Listed in the authorization server's scopes_supported; enables refresh tokens (grant_types_supported includes refresh_token).\n  source: https://averyiq.app/.well-known/oauth-authorization-server\nnote: No per-resource or read-only scope is advertised; read and write access are not separable by scope.\n"
source_yaml_url: https://artifacts.apis.io/averyiq/scopes/averyiq-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Real Estate
- CRM
- Artificial Intelligence
- AI Assistant
- Lead Generation
- Sales Follow-Up
- Y Combinator
token_bound: false
token_urls: []
---
