---
authorization_urls: []
description: ''
docs: https://docs.upstream.do/authentication/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Upstream Scopes
name_suffix: OAuth Scopes
note: Scope identifiers come from the live protected-resource metadata (https://api.upstream.do/.well-known/oauth-protected-resource/mcp, 200, scopes_supported) and the 401 Bearer challenge; descriptions are the consent-screen permissions on the docs page. The docs do not print the scope identifiers themselves, so the identifier-to-permission mapping is by name.
oauth_evidence: true
overview: 'Upstream publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Upstream API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Upstream
provider_slug: upstream-do
schemes: []
scope_count: 3
scope_names:
- mcp:read
- mcp:write
- offline_access
scopes:
- description: Read your inbox, threads, comments, channels, and contacts.
  flows: []
  scope: mcp:read
- description: 'Draft, send, and reply to emails, attach files, and post comments for your teammates. Organize your inbox: mark threads done, snooze, star, label, trash, delete, or mark them as spam, and manage labels, channels, rules, tabs, and settings.'
  flows: []
  scope: mcp:write
- description: Stay connected without signing in again, until you disconnect.
  flows: []
  scope: offline_access
slug: upstream-do-scopes
source_filename: upstream-do-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.upstream.do/authentication/\ndocs: https://docs.upstream.do/authentication/\nname: Upstream OAuth scopes\nnote: Scope identifiers come from the live protected-resource metadata (https://api.upstream.do/.well-known/oauth-protected-resource/mcp, 200, scopes_supported) and the 401 Bearer challenge; descriptions are the consent-screen permissions on the docs page. The docs do not print the scope identifiers themselves, so the identifier-to-permission mapping is by name.\nscopes:\n- name: mcp:read\n  permission: Read\n  description: Read your inbox, threads, comments, channels, and contacts.\n- name: mcp:write\n  permission: Write\n  description: \"Draft, send, and reply to emails, attach files, and post comments for your teammates. Organize your inbox: mark threads done, snooze, star, label, trash, delete, or mark them as spam, and manage labels, channels, rules, tabs, and settings.\"\n- name: offline_access\n  permission:\
  \ Stay connected\n  description: Stay connected without signing in again, until you disconnect.\n"
source_yaml_url: https://artifacts.apis.io/upstream-do/scopes/upstream-do-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Email
- Gmail
- Artificial Intelligence
- AI Agents
- Productivity
- Model Context Protocol
- Y Combinator
token_bound: false
token_urls: []
---
