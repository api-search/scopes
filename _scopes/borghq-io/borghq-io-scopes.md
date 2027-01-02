---
authorization_urls: []
description: ''
docs: https://docs.borghq.io/team/api-keys.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Borg Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Borg publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Borg API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Borg
provider_slug: borghq-io
schemes: []
scope_count: 4
scope_names:
- read
- write
- openid
- email
scopes:
- description: Read access (matches a Read only connection).
  flows: []
  scope: read
- description: Write access (matches a Read and write connection).
  flows: []
  scope: write
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: User email claim.
  flows: []
  scope: email
slug: borghq-io-scopes
source_filename: borghq-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://odin.borghq.io/.well-known/oauth-authorization-server\n- https://odin.borghq.io/.well-known/oauth-protected-resource\ndocs: https://docs.borghq.io/team/api-keys.md\nscopes:\n- name: read\n  description: Read access (matches a Read only connection).\n- name: write\n  description: Write access (matches a Read and write connection).\n- name: openid\n  description: OpenID Connect sign-in.\n- name: email\n  description: User email claim.\n"
source_yaml_url: https://artifacts.apis.io/borghq-io/scopes/borghq-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Security
- Penetration Testing
- Code Review
- Attack Surface Management
- Vulnerability Management
- MCP
- AI Agents
- DevSecOps
token_bound: false
token_urls: []
---
