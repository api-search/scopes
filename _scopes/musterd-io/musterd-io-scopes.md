---
authorization_urls: []
description: ''
docs: https://raw.githubusercontent.com/musterd-io/musterd/main/docs/architecture/02-protocol.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: musterd Scopes
name_suffix: OAuth Scopes
note: musterd OAuth tokens carry no named scope strings; they are "Scoped to (team, member, client) at mint" (SPEC A.2). The only named scopes are on API keys (ADR 821), recorded here.
oauth_evidence: true
overview: 'musterd publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the musterd API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: musterd
provider_slug: musterd-io
schemes: []
scope_count: 2
scope_names:
- read
- act
scopes:
- description: A key reaches only its scope's reviewed routes, as the member with is_admin removed.
  flows: []
  scope: read
- description: An act key sends message, status_update, request_help and insight only; its acts carry meta.via "api_key" and meta.key_id.
  flows: []
  scope: act
slug: musterd-io-scopes
source_filename: musterd-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://raw.githubusercontent.com/musterd-io/musterd/main/docs/architecture/02-protocol.md\ndocs: https://raw.githubusercontent.com/musterd-io/musterd/main/docs/architecture/02-protocol.md\nnote: musterd OAuth tokens carry no named scope strings; they are \"Scoped to (team, member, client) at mint\" (SPEC A.2). The only named scopes are on API keys (ADR 821), recorded here.\nscopes:\n- name: read\n  applies_to: api-key (msak_)\n  description: A key reaches only its scope's reviewed routes, as the member with is_admin removed.\n- name: act\n  applies_to: api-key (msak_)\n  description: An act key sends message, status_update, request_help and insight only; its acts carry meta.via \"api_key\" and meta.key_id.\n"
source_yaml_url: https://artifacts.apis.io/musterd-io/scopes/musterd-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- AI Agents
- Multi-Agent Coordination
- Agent Collaboration
- Open Source
- Protocols
- CLI
token_bound: false
token_urls: []
---
