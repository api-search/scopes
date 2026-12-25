---
authorization_urls: []
description: ''
docs: https://lfcarry.com/developers/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: LFCarry Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'LFCarry publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the LFCarry API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LFCarry
provider_slug: lfcarry
schemes: []
scope_count: 3
scope_names:
- profile
- chat
- orders
scopes:
- description: who is signed in
  flows: []
  scope: profile
- description: conversations with the LFcarry assistant and pros as the user
  flows: []
  scope: chat
- description: the user's orders and their status
  flows: []
  scope: orders
slug: lfcarry-scopes
source_filename: lfcarry-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://lfcarry.com/developers/mcp.md\ndocs: https://lfcarry.com/developers/mcp\nevidence: https://lfcarry.com/.well-known/oauth-authorization-server (scopes_supported, HTTP 200 on 2026-12-23)\nscopes:\n- name: profile\n  description: who is signed in\n  tools: [whoami]\n- name: chat\n  description: conversations with the LFcarry assistant and pros as the user\n  tools: [start_conversation, get_replies, send_message, pay_offer]\n- name: orders\n  description: the user's orders and their status\n  tools: [my_orders]\n"
source_yaml_url: https://artifacts.apis.io/lfcarry/scopes/lfcarry-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Gaming
- Game Boosting
- Coaching
- Marketplace
- Esports
- Y Combinator
token_bound: false
token_urls: []
---
