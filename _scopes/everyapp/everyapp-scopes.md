---
authorization_urls: []
description: ''
docs: https://everyapp.com/docs/agent/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: EveryApp Scopes
name_suffix: OAuth Scopes
note: OAuth consent offers "read & write or read only, as chosen" per connection; only `*` and `mcp:read` are named as scope strings in the docs.
oauth_evidence: true
overview: 'EveryApp publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the EveryApp API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EveryApp
provider_slug: everyapp
schemes: []
scope_count: 2
scope_names:
- '*'
- mcp:read
scopes:
- description: 'Full access: read & write (a session or a full personal access token).'
  flows: []
  scope: '*'
- description: Read only access to the Gateway's /mcp connector (personal access token); a token narrower than * opens no private app route (403 token_scope).
  flows: []
  scope: mcp:read
slug: everyapp-scopes
source_filename: everyapp-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://everyapp.com/docs/agent/mcp\ndocs: https://everyapp.com/docs/agent/mcp\nscopes:\n- name: '*'\n  description: 'Full access: read & write (a session or a full personal access token).'\n- name: mcp:read\n  description: Read only access to the Gateway's /mcp connector (personal access token); a token narrower than * opens no private app route (403 token_scope).\nnote: OAuth consent offers \"read & write or read only, as chosen\" per connection; only `*` and `mcp:read` are named as scope strings in the docs.\n"
source_yaml_url: https://artifacts.apis.io/everyapp/scopes/everyapp-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Open Source
- Self Hosting
- Cloudflare
- AI Agents
- Business Software
- Developer Tools
token_bound: false
token_urls: []
---
