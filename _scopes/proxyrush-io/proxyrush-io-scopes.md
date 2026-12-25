---
authorization_urls: []
description: Permissions the Proxy Rush MCP server grants per connection (OAuth sign-in or dashboard access key). The Token API documents no scopes. Tool-to-permission mapping is copied from the MCP technical reference.
docs: https://proxyrush.io/en/ai-agents
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Proxy Rush Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Proxy Rush publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Proxy Rush API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Proxy Rush
provider_slug: proxyrush-io
schemes:
- name: Proxy Rush MCP OAuth
  surface: https://proxyrush.io/mcp
  type: oauth2
scope_count: 4
scope_names:
- account:read
- proxy:use
- proxy:manage
- billing:spend
scopes:
- description: View the account
  flows: []
  scope: account:read
- description: Use the proxy
  flows: []
  scope: proxy:use
- description: Manage access
  flows: []
  scope: proxy:manage
- description: Buy with the wallet
  flows: []
  scope: billing:spend
slug: proxyrush-io-scopes
source_filename: proxyrush-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://proxyrush.io/en/ai-agents\ndocs: https://proxyrush.io/en/ai-agents\ndescription: >-\n  Permissions the Proxy Rush MCP server grants per connection (OAuth sign-in or dashboard access key).\n  The Token API documents no scopes. Tool-to-permission mapping is copied from the MCP technical reference.\nschemes:\n- name: Proxy Rush MCP OAuth\n  type: oauth2\n  surface: https://proxyrush.io/mcp\nscopes:\n- name: account:read\n  description: View the account\n  tools: [get_account, get_usage, list_traffic_log, list_credentials, list_static_ips, list_allowed_ips, list_orders, get_order, get_catalog, quote_order, get_referral, get_service_status]\n- name: proxy:use\n  description: Use the proxy\n  tools: [get_proxy_endpoint, test_proxy]\n- name: proxy:manage\n  description: Manage access\n  tools: [create_credential, update_credential, rotate_credential_password, delete_credential, add_allowed_ip, remove_allowed_ip]\n- name: billing:spend\n\
  \  description: Buy with the wallet\n  tools: [buy_with_wallet, create_payment, set_auto_renew, transfer_commission]\n"
source_yaml_url: https://artifacts.apis.io/proxyrush-io/scopes/proxyrush-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Proxies
- Residential Proxies
- Web Scraping
- Networking
- MCP
- AI Agents
token_bound: false
token_urls: []
---
