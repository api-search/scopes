---
authorization_urls: []
description: ''
docs: https://auth.antinuous.com/agent/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Antinuous Scopes
name_suffix: OAuth Scopes
note: Only standard OIDC scopes are advertised. auth.md mentions "pre-claim scopes" for anonymous agent identities and "post-claim scopes" after the claim, but names none. The platform page says agents act as the signed-in user ("your agent sees only what you can see").
oauth_evidence: true
overview: 'Antinuous publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Antinuous API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Antinuous
provider_slug: antinuous
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (listed in scopes_supported).
  flows: []
  scope: openid
- description: Basic profile claims (listed in scopes_supported).
  flows: []
  scope: profile
- description: Email claim (listed in scopes_supported).
  flows: []
  scope: email
- description: Refresh tokens (listed in scopes_supported).
  flows: []
  scope: offline_access
slug: antinuous-scopes
source_filename: antinuous-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://auth.antinuous.com/.well-known/oauth-authorization-server\ndocs: https://auth.antinuous.com/agent/auth.md\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (listed in scopes_supported).\n- name: profile\n  description: Basic profile claims (listed in scopes_supported).\n- name: email\n  description: Email claim (listed in scopes_supported).\n- name: offline_access\n  description: Refresh tokens (listed in scopes_supported).\nnote: Only standard OIDC scopes are advertised. auth.md mentions \"pre-claim scopes\" for anonymous agent identities and \"post-claim scopes\" after the claim, but names none. The platform page says agents act as the signed-in user (\"your agent sees only what you can see\").\n"
source_yaml_url: https://artifacts.apis.io/antinuous/scopes/antinuous-scopes.yml
summary_line: 4 scopes
tags:
- Company
- AI Agents
- Research
- Simulation
- Compute
- Orchestration
- Experiments
- CLI
token_bound: false
token_urls: []
---
