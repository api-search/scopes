---
authorization_urls: []
description: ''
docs: https://app.pcow.io/docs/developers
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Purple Cow Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Purple Cow publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Purple Cow API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Purple Cow
provider_slug: pcow-io
schemes: []
scope_count: 6
scope_names:
- pcow.profile.read
- pcow.campaigns.read
- pcow.creators.read
- pcow.wallet.summary.read
- pcow.campaigns.draft.write
- offline_access
scopes:
- description: See your business profile and account summary
  flows: []
  scope: pcow.profile.read
- description: See your campaigns, applicants, deliverables and price quotes
  flows: []
  scope: pcow.campaigns.read
- description: Search and match creators (public profile information only)
  flows: []
  scope: pcow.creators.read
- description: See your wallet balance summary
  flows: []
  scope: pcow.wallet.summary.read
- description: Create and edit campaign drafts only. It can never publish a campaign or spend money.
  flows: []
  scope: pcow.campaigns.draft.write
- description: Refresh-token issuance (listed in the authorization server's scopes_supported; not described on the developers page)
  flows: []
  scope: offline_access
slug: pcow-io-scopes
source_filename: pcow-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Purple Cow OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.pcow.io/docs/developers\n- https://api.pcow.io/.well-known/oauth-authorization-server\n- https://mcp.pcow.io/.well-known/oauth-protected-resource/mcp\ndocs: https://app.pcow.io/docs/developers\nscopes:\n- name: pcow.profile.read\n  description: See your business profile and account summary\n  tools:\n  - pcow_account_get\n  access: read\n- name: pcow.campaigns.read\n  description: See your campaigns, applicants, deliverables and price quotes\n  tools:\n  - pcow_campaigns_list\n  - pcow_campaign_get\n  - pcow_applications_list\n  - pcow_deliverables_list\n  - pcow_pricing_quote\n  access: read\n- name: pcow.creators.read\n  description: Search and match creators (public profile information only)\n  tools:\n  - pcow_creators_match\n  - pcow_creators_marketplace_search\n  access: read\n- name: pcow.wallet.summary.read\n  description: See your wallet balance summary\n  tools:\n  - pcow_wallet_balance\n\
  \  access: read\n- name: pcow.campaigns.draft.write\n  description: Create and edit campaign drafts only. It can never publish a campaign or spend money.\n  tools:\n  - pcow_campaign_draft_update\n  - pcow_campaign_draft_create\n  access: write\n- name: offline_access\n  description: Refresh-token issuance (listed in the authorization server's scopes_supported; not described on the developers page)\n  tools: []\n  access: n/a\n"
source_yaml_url: https://artifacts.apis.io/pcow-io/scopes/pcow-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Creator Marketing
- UGC
- Influencer Marketing
- Marketplace
- MCP
- Video
- Middle East
token_bound: false
token_urls: []
---
