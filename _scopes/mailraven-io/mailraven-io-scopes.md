---
authorization_urls: []
description: ''
docs: https://mailraven.io/docs/agent-controls
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Mailraven Scopes
name_suffix: OAuth Scopes
note: Scope names come from scopes_supported in the protected-resource metadata (HTTP 200). The authorization-server metadata adds the OIDC scopes openid, profile, email, phone, address. The Allow-page permission labels come from the Agent controls docs. The docs do not publish the mapping from those labels to scope strings; the "maps_to_allow_page" and "tools" values below are our reading of matching names, not a published mapping. The docs say the Account tools (get_account_status, send_feedback) need "No permission needed".
oauth_evidence: true
overview: 'Mailraven publishes 15 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Mailraven API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Mailraven
provider_slug: mailraven-io
schemes: []
scope_count: 15
scope_names:
- brand:read
- brand:write
- sending:read
- sending:write
- contacts:read
- contacts:write
- emails:read
- emails:write
- campaigns:read
- campaigns:write
- openid
- profile
- email
- phone
- address
scopes:
- description: ''
  flows: []
  scope: brand:read
- description: ''
  flows: []
  scope: brand:write
- description: ''
  flows: []
  scope: sending:read
- description: ''
  flows: []
  scope: sending:write
- description: ''
  flows: []
  scope: contacts:read
- description: ''
  flows: []
  scope: contacts:write
- description: ''
  flows: []
  scope: emails:read
- description: ''
  flows: []
  scope: emails:write
- description: ''
  flows: []
  scope: campaigns:read
- description: ''
  flows: []
  scope: campaigns:write
- description: OIDC scope listed in authorization-server metadata
  flows: []
  scope: openid
- description: OIDC scope listed in authorization-server metadata
  flows: []
  scope: profile
- description: OIDC scope listed in authorization-server metadata
  flows: []
  scope: email
- description: OIDC scope listed in authorization-server metadata
  flows: []
  scope: phone
- description: OIDC scope listed in authorization-server metadata
  flows: []
  scope: address
slug: mailraven-io-scopes
source_filename: mailraven-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.mailraven.io/.well-known/oauth-protected-resource/mcp\ndocs: https://mailraven.io/docs/agent-controls\nnote: >-\n  Scope names come from scopes_supported in the protected-resource metadata (HTTP 200). The\n  authorization-server metadata adds the OIDC scopes openid, profile, email, phone, address. The Allow-page\n  permission labels come from the Agent controls docs. The docs do not publish the mapping from those labels\n  to scope strings; the \"maps_to_allow_page\" and \"tools\" values below are our reading of matching names, not a published mapping. The docs say the\n  Account tools (get_account_status, send_feedback) need \"No permission needed\".\nscopes:\n- {name: 'brand:read', maps_to_allow_page: Update your brand, tools: [get_brand]}\n- {name: 'brand:write', maps_to_allow_page: Update your brand, tools: [update_brand]}\n- {name: 'sending:read', maps_to_allow_page: Set up your sender, tools: [get_sender, check_domain]}\n\
  - {name: 'sending:write', maps_to_allow_page: Set up your sender, tools: [update_sender, add_domain]}\n- {name: 'contacts:read', maps_to_allow_page: Add and import contacts, tools: [list_lists, search_contacts]}\n- {name: 'contacts:write', maps_to_allow_page: Add and import contacts, tools: [add_contact, import_contacts, set_up_signup]}\n- {name: 'emails:read', maps_to_allow_page: Write and edit emails, tools: [list_emails, get_email, preview_email, get_email_report]}\n- {name: 'emails:write', maps_to_allow_page: Write and edit emails, tools: [draft_email, test_email, send_email]}\n- {name: 'campaigns:read', maps_to_allow_page: Plan campaigns, tools: [list_campaigns]}\n- {name: 'campaigns:write', maps_to_allow_page: Plan campaigns, tools: [plan_campaign]}\n- {name: openid, description: OIDC scope listed in authorization-server metadata}\n- {name: profile, description: OIDC scope listed in authorization-server metadata}\n- {name: email, description: OIDC scope listed in authorization-server\
  \ metadata}\n- {name: phone, description: OIDC scope listed in authorization-server metadata}\n- {name: address, description: OIDC scope listed in authorization-server metadata}\n"
source_yaml_url: https://artifacts.apis.io/mailraven-io/scopes/mailraven-io-scopes.yml
summary_line: 15 scopes
tags:
- Company
- Email Marketing
- Newsletters
- Email Campaigns
- MCP
- AI Agents
- European Union
token_bound: false
token_urls: []
---
