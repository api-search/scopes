---
authorization_urls: []
description: ''
docs: https://www.noeis.io/skill.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Noeis Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Noeis publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Noeis API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Noeis
provider_slug: noeis-io
schemes: []
scope_count: 3
scope_names:
- read
- agent-write
- work
scopes:
- description: Authenticated GET, HEAD, and OPTIONS requests. Reading can expose private workspace material.
  flows: []
  scope: read
- description: Authenticated mutations in addition to reads. Individual product routes may impose stricter human-only or approval boundaries. Notes, saved articles and highlights an agent writes are kept in pencil, naming the connection, until the reader inks it.
  flows: []
  scope: agent-write
- description: Work, the reader's private work notebook. Never implied by another scope; asked for by name on top of read or agent-write.
  flows: []
  scope: work
slug: noeis-io-scopes
source_filename: noeis-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.noeis.io/.well-known/noeis-agent.json\ndocs: https://www.noeis.io/skill.md\ndefault_scope: read\nunknown_scope_behavior: reject\nscopes:\n- name: read\n  description: Authenticated GET, HEAD, and OPTIONS requests. Reading can expose private workspace material.\n- name: agent-write\n  description: Authenticated mutations in addition to reads. Individual product routes may impose stricter human-only or approval boundaries. Notes, saved articles and highlights an agent writes are kept in pencil, naming the connection, until the reader inks it.\n- name: work\n  description: Work, the reader's private work notebook. Never implied by another scope; asked for by name on top of read or agent-write.\n  note: Not listed in scopes_supported of the OAuth metadata documents, which advertise read and agent-write only.\n"
source_yaml_url: https://artifacts.apis.io/noeis-io/scopes/noeis-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Knowledge Management
- Note Taking
- Reading
- Personal Wiki
- MCP
- AI Agents
- Second Brain
token_bound: false
token_urls: []
---
