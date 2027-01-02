---
authorization_urls: []
description: ''
docs: https://freedomtrack.io/ai-agent
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Freedom Track Scopes
name_suffix: OAuth Scopes
note: Scope descriptions are inferred from the scope names plus the ai-agent page; the authorization server publishes names only.
oauth_evidence: true
overview: 'Freedom Track publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Freedom Track API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Freedom Track
provider_slug: freedomtrack-io
schemes: []
scope_count: 2
scope_names:
- ft:read
- ft:write
scopes:
- description: Read access to the Freedom Track account (listed in scopes_supported; the docs say agents on every plan can read the account).
  flows: []
  scope: ft:read
- description: Write access (listed in scopes_supported; the docs say a paid plan lets an agent make changes).
  flows: []
  scope: ft:write
slug: freedomtrack-io-scopes
source_filename: freedomtrack-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://api.freedomtrack.io/.well-known/oauth-authorization-server\ndocs: https://freedomtrack.io/ai-agent\nscopes:\n- name: ft:read\n  description: Read access to the Freedom Track account (listed in scopes_supported; the docs say agents on every plan can\n    read the account).\n- name: ft:write\n  description: Write access (listed in scopes_supported; the docs say a paid plan lets an agent make changes).\nnote: Scope descriptions are inferred from the scope names plus the ai-agent page; the authorization server publishes names\n  only.\n"
source_yaml_url: https://artifacts.apis.io/freedomtrack-io/scopes/freedomtrack-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Personal Finance
- Financial Independence
- Budgeting
- MCP
- Fintech
- AI Agents
token_bound: false
token_urls: []
---
