---
api_specs:
- filename: trident-openapi-generated.yml
  format: yaml
  label: Trident Public API
  slug: trident-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trident/openapi/_ae-authored/trident-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://app.tridentsecurity.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Trident Security Scopes
name_suffix: OAuth Scopes
note: A scope in a token is a ceiling, never a grant; it is intersected with the user's live project role on every request.
oauth_evidence: true
overview: 'Trident Security publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Trident Security API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Trident Security
provider_slug: trident
schemes: []
scope_count: 9
scope_names:
- findings:read
- findings:detail
- code:read
- scans:read
- cloud:read
- findings:triage
- scans:run
- fix:propose
- keys:mint
scopes:
- description: Read your findings and their severity, status, affected assets, and remediation state across the projects you select.
  flows: []
  scope: findings:read
- description: Read the full explanation of each finding, including the request and response evidence a scan captured while proving it.
  flows: []
  scope: findings:detail
- description: Read the code snippets, file paths, and suggested patches attached to findings. This sends source from your private repositories to the connected app.
  flows: []
  scope: code:read
- description: Read your scan history, each run's progress, and the engineering report a completed scan produces.
  flows: []
  scope: scans:read
- description: Read your connected cloud accounts, their posture findings, and the attack paths Trident has mapped between them.
  flows: []
  scope: cloud:read
- description: Change a finding's status or owner.
  flows: []
  scope: findings:triage
- description: Start a penetration test against a domain or repository you own. Scans send real traffic to the target.
  flows: []
  scope: scans:run
- description: Propose a fix for a finding. It waits for your approval in Trident, then is saved on the finding. No code is pushed to your repositories.
  flows: []
  scope: fix:propose
- description: Mint Trident SDK keys for this project. A key created this way does not expire and is not limited to this app.
  flows: []
  scope: keys:mint
slug: trident-scopes
source_filename: trident-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Trident Security OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://app.tridentsecurity.io/docs/mcp\ndocs: https://app.tridentsecurity.io/docs/mcp\napplies_to: Trident MCP server (OAuth 2.1 against https://app.tridentsecurity.io)\nevidence:\n- https://app.tridentsecurity.io/.well-known/oauth-protected-resource\n- https://app.tridentsecurity.io/.well-known/oauth-authorization-server\nscopes:\n- name: findings:read\n  description: Read your findings and their severity, status, affected assets, and remediation state across the projects you select.\n- name: findings:detail\n  description: Read the full explanation of each finding, including the request and response evidence a scan captured while proving it.\n- name: code:read\n  description: Read the code snippets, file paths, and suggested patches attached to findings. This sends source from your private repositories to the connected app.\n- name: scans:read\n  description: Read your scan history, each\
  \ run's progress, and the engineering report a completed scan produces.\n- name: cloud:read\n  description: Read your connected cloud accounts, their posture findings, and the attack paths Trident has mapped between them.\n- name: findings:triage\n  description: Change a finding's status or owner.\n- name: scans:run\n  description: Start a penetration test against a domain or repository you own. Scans send real traffic to the target.\n- name: fix:propose\n  description: Propose a fix for a finding. It waits for your approval in Trident, then is saved on the finding. No code is pushed to your repositories.\n- name: keys:mint\n  description: Mint Trident SDK keys for this project. A key created this way does not expire and is not limited to this app.\nnote: A scope in a token is a ceiling, never a grant; it is intersected with the user's live project role on every request.\n"
source_yaml_url: https://artifacts.apis.io/trident/scopes/trident-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Security
- Penetration Testing
- Cloud Security
- AI Security
- Application Security
- MCP
token_bound: false
token_urls: []
---
