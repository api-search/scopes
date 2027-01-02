---
api_specs:
- filename: boltclaw-ai-agents-api-openapi.yml
  format: yaml
  label: Bolt Claw Agents API
  slug: boltclaw-ai-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-agents-api-openapi.yml
- filename: boltclaw-ai-api-keys-api-openapi.yml
  format: yaml
  label: Bolt Claw API keys API
  slug: boltclaw-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-api-keys-api-openapi.yml
- filename: boltclaw-ai-automations-api-openapi.yml
  format: yaml
  label: Bolt Claw Automations API
  slug: boltclaw-ai-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-automations-api-openapi.yml
- filename: boltclaw-ai-conversations-api-openapi.yml
  format: yaml
  label: Bolt Claw Conversations API
  slug: boltclaw-ai-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-conversations-api-openapi.yml
- filename: boltclaw-ai-inbox-api-openapi.yml
  format: yaml
  label: Bolt Claw Inbox API
  slug: boltclaw-ai-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-inbox-api-openapi.yml
- filename: boltclaw-ai-leads-api-openapi.yml
  format: yaml
  label: Bolt Claw Leads API
  slug: boltclaw-ai-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-leads-api-openapi.yml
- filename: boltclaw-ai-links-api-openapi.yml
  format: yaml
  label: Bolt Claw Links API
  slug: boltclaw-ai-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-links-api-openapi.yml
- filename: boltclaw-ai-logs-api-openapi.yml
  format: yaml
  label: Bolt Claw Logs API
  slug: boltclaw-ai-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-logs-api-openapi.yml
- filename: boltclaw-ai-media-api-openapi.yml
  format: yaml
  label: Bolt Claw Media API
  slug: boltclaw-ai-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-media-api-openapi.yml
- filename: boltclaw-ai-meta-api-openapi.yml
  format: yaml
  label: Bolt Claw Meta API
  slug: boltclaw-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-meta-api-openapi.yml
- filename: boltclaw-ai-pages-api-openapi.yml
  format: yaml
  label: Bolt Claw Pages API
  slug: boltclaw-ai-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-pages-api-openapi.yml
- filename: boltclaw-ai-posts-api-openapi.yml
  format: yaml
  label: Bolt Claw Posts API
  slug: boltclaw-ai-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-posts-api-openapi.yml
- filename: boltclaw-ai-referrals-api-openapi.yml
  format: yaml
  label: Bolt Claw Referrals API
  slug: boltclaw-ai-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-referrals-api-openapi.yml
- filename: boltclaw-ai-social-accounts-api-openapi.yml
  format: yaml
  label: Bolt Claw Social accounts API
  slug: boltclaw-ai-social-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-social-accounts-api-openapi.yml
- filename: boltclaw-ai-usage-api-openapi.yml
  format: yaml
  label: Bolt Claw Usage API
  slug: boltclaw-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-usage-api-openapi.yml
- filename: boltclaw-ai-webhooks-api-openapi.yml
  format: yaml
  label: Bolt Claw Webhooks API
  slug: boltclaw-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/boltclaw-ai/openapi/boltclaw-ai-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://boltclaw.ai/docs/authentication#scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Bolt Claw Scopes
name_suffix: OAuth Scopes
note: Scopes are carried by bc_live_ keys (spec x-scope per operation) and requested through OAuth at the MCP authorization server https://mcp.boltclaw.ai; api.boltclaw.ai/.well-known/oauth-protected-resource lists scopes_supported.
oauth_evidence: true
overview: 'Bolt Claw publishes 22 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Bolt Claw API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Bolt Claw
provider_slug: boltclaw-ai
schemes: []
scope_count: 22
scope_names:
- pages:read
- pages:write
- pages:delete
- inquiries:read
- inquiries:write
- social:read
- social:write
- leads:read
- conversions:write
- referrals:read
- referrals:write
- referrals:embed
- referrals:payouts
- referrals:grants
- referrals:integrations
- keys:read
- keys:write
- webhooks:read
- webhooks:write
- setup:propose
- logs:read
- workspace:read
scopes:
- description: Read pages, links and statistics
  flows: []
  scope: pages:read
- description: Create pages; edit links, theme and settings
  flows: []
  scope: pages:write
- description: Delete a page permanently
  flows: []
  scope: pages:delete
- description: Read conversations and messages
  flows: []
  scope: inquiries:read
- description: Reply, mark read, close, re-open and file conversations
  flows: []
  scope: inquiries:write
- description: Read connected social accounts, posts, the social inbox, automations and usage
  flows: []
  scope: social:read
- description: Schedule, publish and cancel posts, upload media, reply to and hide comments, send DMs, manage automations
  flows: []
  scope: social:write
- description: Read captured leads — other people's email addresses and phone numbers
  flows: []
  scope: leads:read
- description: Report signups, sales and refunds for your referral programs
  flows: []
  scope: conversions:write
- description: Read your referral programs, their partners, commissions, payouts and statistics
  flows: []
  scope: referrals:read
- description: Create and edit referral programs, approve or reject partners, and create the program's codes in your Stripe. With its creator's Adjust commissions and pay partners too, adjust commissions, mark payouts paid and record rewards that are not cash as given
  flows: []
  scope: referrals:write
- description: 'Show your own users a referral panel: mint panel sessions and create, update and read the referrers behind them, and read the friend''s offer and who invited a customer. Nothing else. Never carried by an AI assistant'
  flows: []
  scope: referrals:embed
- description: 'For your own payout system: send a payout batch, read where a requested payout goes, and report what happened to it. Beside `referrals:write`, it also lets a key forfeit money held for a missing tax form. Never carried by an AI assistant'
  flows: []
  scope: referrals:payouts
- description: 'For the server behind your own product: read rewards that are not cash and record them given or failed. Nothing else. Only somebody who holds Adjust commissions and pay partners can put it on a key. Never carried by an AI assistant'
  flows: []
  scope: referrals:grants
- description: Connect a billing system to a program (`POST /v1/referrals/programs/{id}/integrations`) and set its signing secret, write-only. Whoever sets a program's signing secret decides which billing events are believed, so every set emails the owners. In no preset. Never carried by an AI assistant
  flows: []
  scope: referrals:integrations
- description: List API keys and what each may do. Never a key itself. An AI assistant may hold it, if the person adds it
  flows: []
  scope: keys:read
- description: Create, re-scope, rotate and revoke API keys
  flows: []
  scope: keys:write
- description: List webhook endpoints, the event catalog and a delivery log. An AI assistant may hold it, if the person adds it
  flows: []
  scope: webhooks:read
- description: Register, change, pause and delete webhook endpoints; rotate a signing secret; redeliver; send a test event
  flows: []
  scope: webhooks:write
- description: 'Propose a setup plan: the keys, webhook endpoints and billing connections a product needs, for a person to approve once. It makes nothing itself. Made for an AI assistant'
  flows: []
  scope: setup:propose
- description: Read the workspace's activity log and the log of what AI assistants did
  flows: []
  scope: logs:read
- description: Reserved. `GET /v1/ping` and `GET /v1/workspace` need no scope at all
  flows: []
  scope: workspace:read
slug: boltclaw-ai-scopes
source_filename: boltclaw-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://boltclaw.ai/docs/authentication#scopes\ndocs: https://boltclaw.ai/docs/authentication#scopes\nnote: Scopes are carried by bc_live_ keys (spec x-scope per operation) and requested through OAuth at the MCP authorization server https://mcp.boltclaw.ai; api.boltclaw.ai/.well-known/oauth-protected-resource\n  lists scopes_supported.\nscopes:\n- name: pages:read\n  description: Read pages, links and statistics\n- name: pages:write\n  description: Create pages; edit links, theme and settings\n- name: pages:delete\n  description: Delete a page permanently\n- name: inquiries:read\n  description: Read conversations and messages\n- name: inquiries:write\n  description: Reply, mark read, close, re-open and file conversations\n- name: social:read\n  description: Read connected social accounts, posts, the social inbox, automations and usage\n- name: social:write\n  description: Schedule, publish and cancel posts, upload media, reply\
  \ to and hide comments, send DMs, manage automations\n- name: leads:read\n  description: Read captured leads — other people's email addresses and phone numbers\n- name: conversions:write\n  description: Report signups, sales and refunds for your referral programs\n- name: referrals:read\n  description: Read your referral programs, their partners, commissions, payouts and statistics\n- name: referrals:write\n  description: Create and edit referral programs, approve or reject partners, and create the program's codes in your Stripe. With its creator's Adjust commissions and pay partners too, adjust commissions,\n    mark payouts paid and record rewards that are not cash as given\n- name: referrals:embed\n  description: 'Show your own users a referral panel: mint panel sessions and create, update and read the referrers behind them, and read the friend''s offer and who invited a customer. Nothing else. Never\n    carried by an AI assistant'\n- name: referrals:payouts\n  description: 'For your\
  \ own payout system: send a payout batch, read where a requested payout goes, and report what happened to it. Beside `referrals:write`, it also lets a key forfeit money held for a\n    missing tax form. Never carried by an AI assistant'\n- name: referrals:grants\n  description: 'For the server behind your own product: read rewards that are not cash and record them given or failed. Nothing else. Only somebody who holds Adjust commissions and pay partners can put\n    it on a key. Never carried by an AI assistant'\n- name: referrals:integrations\n  description: Connect a billing system to a program (`POST /v1/referrals/programs/{id}/integrations`) and set its signing secret, write-only. Whoever sets a program's signing secret decides which billing\n    events are believed, so every set emails the owners. In no preset. Never carried by an AI assistant\n- name: keys:read\n  description: List API keys and what each may do. Never a key itself. An AI assistant may hold it, if the person adds\
  \ it\n- name: keys:write\n  description: Create, re-scope, rotate and revoke API keys\n- name: webhooks:read\n  description: List webhook endpoints, the event catalog and a delivery log. An AI assistant may hold it, if the person adds it\n- name: webhooks:write\n  description: Register, change, pause and delete webhook endpoints; rotate a signing secret; redeliver; send a test event\n- name: setup:propose\n  description: 'Propose a setup plan: the keys, webhook endpoints and billing connections a product needs, for a person to approve once. It makes nothing itself. Made for an AI assistant'\n- name: logs:read\n  description: Read the workspace's activity log and the log of what AI assistants did\n- name: workspace:read\n  description: Reserved. `GET /v1/ping` and `GET /v1/workspace` need no scope at all\n"
source_yaml_url: https://artifacts.apis.io/boltclaw-ai/scopes/boltclaw-ai-scopes.yml
summary_line: 22 scopes
tags:
- Social Media
- Social Media Scheduling
- Link-in-bio
- Referral Programs
- Affiliate Marketing
- Marketing Automation
- MCP
- Company
token_bound: false
token_urls: []
---
