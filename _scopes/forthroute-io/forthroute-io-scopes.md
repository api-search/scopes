---
authorization_urls: []
description: ''
docs: https://app.forthroute.io/docs/ai-connector
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Forthroute Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Forthroute publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Forthroute API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Forthroute
provider_slug: forthroute-io
schemes: []
scope_count: 2
scope_names:
- returns:read
- returns:write
scopes:
- description: Read store returns - search_returns, get_return, get_returns_overview, get_return_reason_and_sku_analytics, explain_label_failure, get_label_costs (per llms.txt); docs list simulate_return_policy_change and detect_return_abuse as Read too.
  flows: []
  scope: returns:read
- description: Optional - approve_return, decline_return (and batch_triage_returns per the docs table "Write (optional)"). Granted only when the merchant ticks "Also allow approving and declining returns".
  flows: []
  scope: returns:write
slug: forthroute-io-scopes
source_filename: forthroute-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Forthroute OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://app.forthroute.io/llms.txt\ndocs: https://app.forthroute.io/docs/ai-connector\ndiscovery: https://app.forthroute.io/.well-known/oauth-protected-resource/mcp\nscopes:\n- name: returns:read\n  description: Read store returns - search_returns, get_return, get_returns_overview, get_return_reason_and_sku_analytics,\n    explain_label_failure, get_label_costs (per llms.txt); docs list simulate_return_policy_change and detect_return_abuse\n    as Read too.\n- name: returns:write\n  description: Optional - approve_return, decline_return (and batch_triage_returns per the docs table \"Write (optional)\").\n    Granted only when the merchant ticks \"Also allow approving and declining returns\".\n"
source_yaml_url: https://artifacts.apis.io/forthroute-io/scopes/forthroute-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Returns Management
- Exchanges
- Shopify
- E-Commerce
- Shipping Labels
- MCP
token_bound: false
token_urls: []
---
