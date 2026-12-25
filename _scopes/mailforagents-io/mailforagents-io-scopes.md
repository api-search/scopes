---
authorization_urls: []
description: ''
docs: https://mailforagents.io/blog/connect-inbox-to-chatgpt-or-claude/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: mailforagents Scopes
name_suffix: OAuth Scopes
note: Scope names come from scopes_supported in the provider's oauth-protected-resource and oauth-authorization-server metadata (both HTTP 200). Descriptions follow the docs wording "read-only, read and send, or full access". Each token belongs to a single inbox; inbox permissions can additionally disable individual tools.
oauth_evidence: true
overview: 'mailforagents publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the mailforagents API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: mailforagents
provider_slug: mailforagents-io
schemes: []
scope_count: 3
scope_names:
- read
- read_send
- full
scopes:
- description: Read only access to the one authorized inbox ("read only" token scope).
  flows: []
  scope: read
- description: Read and send access to the authorized inbox ("read & send").
  flows: []
  scope: read_send
- description: Full access to the authorized inbox.
  flows: []
  scope: full
slug: mailforagents-io-scopes
source_filename: mailforagents-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: mailforagents OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://api.mailforagents.io/.well-known/oauth-protected-resource\ndocs: https://mailforagents.io/blog/connect-inbox-to-chatgpt-or-claude/\nscopes:\n- name: read\n  description: Read only access to the one authorized inbox (\"read only\" token scope).\n- name: read_send\n  description: Read and send access to the authorized inbox (\"read & send\").\n- name: full\n  description: Full access to the authorized inbox.\nnote: Scope names come from scopes_supported in the provider's oauth-protected-resource and oauth-authorization-server metadata (both HTTP 200). Descriptions follow the docs wording \"read-only, read and send, or full access\". Each token belongs to a single inbox; inbox permissions can additionally disable individual tools.\n"
source_yaml_url: https://artifacts.apis.io/mailforagents-io/scopes/mailforagents-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Email
- AI Agents
- MCP
- Inbox
- Webhooks
- Bulk Email
token_bound: false
token_urls: []
---
