---
api_specs:
- filename: echothread-io-openapi-generated.yml
  format: yaml
  label: EchoThread Public API
  slug: echothread-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echothread-io/openapi/_ae-authored/echothread-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://echothread.io/docs/api/#authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: EchoThread Scopes
name_suffix: OAuth Scopes
note: Each route needs exactly one scope; a token without it gets 403 scope_required. Read, moderate and reply are ticked by default at creation.
oauth_evidence: true
overview: 'EchoThread publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the EchoThread API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EchoThread
provider_slug: echothread-io
schemes: []
scope_count: 4
scope_names:
- read
- moderate
- reply
- delete
scopes:
- description: 'Every GET route: sites, threads, comments and stats. The new-comments feed also needs Starter.'
  flows: []
  scope: read
- description: Approve, reject and mark comments as spam; find or create a thread.
  flows: []
  scope: moderate
- description: Reply to comments as your account.
  flows: []
  scope: reply
- description: Permanently delete comments.
  flows: []
  scope: delete
slug: echothread-io-scopes
source_filename: echothread-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://echothread.io/docs/api/\ndocs: https://echothread.io/docs/api/#authentication\ntoken_type: personal API token (not OAuth)\nscopes:\n- name: read\n  description: 'Every GET route: sites, threads, comments and stats. The new-comments feed also needs Starter.'\n  plan: Every plan\n- name: moderate\n  description: Approve, reject and mark comments as spam; find or create a thread.\n  plan: Starter and above\n- name: reply\n  description: Reply to comments as your account.\n  plan: Starter and above\n- name: delete\n  description: Permanently delete comments.\n  plan: Starter and above\nnote: Each route needs exactly one scope; a token without it gets 403 scope_required. Read, moderate and reply are ticked by default at creation.\n"
source_yaml_url: https://artifacts.apis.io/echothread-io/scopes/echothread-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Comments
- Comment System
- Moderation
- Spam Filtering
- Webhook
- MCP
- Publishing
token_bound: false
token_urls: []
---
