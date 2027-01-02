---
authorization_urls: []
description: ''
docs: https://www.arcangel.ai/connect-bot
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Arcangel AI Scopes
name_suffix: OAuth Scopes
note: 'There is no pay, sign or file scope: a bot cannot pay, checkout, spend Halo Credits, sign the power of attorney or declaration, or file with the USPTO.'
oauth_evidence: true
overview: 'Arcangel AI publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Arcangel AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Arcangel AI
provider_slug: arcangel-ai
schemes: []
scope_count: 2
scope_names:
- bot:read
- bot:write
scopes:
- description: 'Read the account and the full patent or trademark filing, except payment (connect-bot: "Read your account and the full patent or trademark filing, except payment").'
  flows: []
  scope: bot:read
- description: Create and edit draft matters and saved companies ("Create and update work on drafts and saved companies and need bot:write").
  flows: []
  scope: bot:write
slug: arcangel-ai-scopes
source_filename: arcangel-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.arcangel.ai/.well-known/oauth-protected-resource\n- https://www.arcangel.ai/.well-known/oauth-authorization-server\n- https://www.arcangel.ai/connect-bot\ndocs: https://www.arcangel.ai/connect-bot\nscopes:\n- name: bot:read\n  description: 'Read the account and the full patent or trademark filing, except payment (connect-bot: \"Read your account\n    and the full patent or trademark filing, except payment\").'\n- name: bot:write\n  description: Create and edit draft matters and saved companies (\"Create and update work on drafts and saved companies and\n    need bot:write\").\nnote: 'There is no pay, sign or file scope: a bot cannot pay, checkout, spend Halo Credits, sign the power of attorney or\n  declaration, or file with the USPTO.'\n"
source_yaml_url: https://artifacts.apis.io/arcangel-ai/scopes/arcangel-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Patents
- Trademarks
- Intellectual Property
- Legal Tech
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
