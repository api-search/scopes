---
api_specs:
- filename: knackjay-accounts-api-openapi.yml
  format: yaml
  label: Knackjay Accounts API
  slug: knackjay-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-accounts-api-openapi.yml
- filename: knackjay-discovery-api-openapi.yml
  format: yaml
  label: Knackjay Discovery API
  slug: knackjay-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-discovery-api-openapi.yml
- filename: knackjay-oauth-api-openapi.yml
  format: yaml
  label: Knackjay OAuth API
  slug: knackjay-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-oauth-api-openapi.yml
- filename: knackjay-posts-api-openapi.yml
  format: yaml
  label: Knackjay Posts API
  slug: knackjay-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-posts-api-openapi.yml
- filename: knackjay-webhooks-api-openapi.yml
  format: yaml
  label: Knackjay Webhooks API
  slug: knackjay-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/knackjay/openapi/knackjay-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://knackjay.com/oauth/scopes/
flows:
- authorizationCode (PKCE S256)
kind: oauth-scopes
layout: scope
method: searched
name: Knackjay Scopes
name_suffix: OAuth Scopes
note: API keys (ak_…) are not scoped and keep full access to their account; scopes apply to OAuth access tokens only. The shared OpenAPI oauth2 scheme lists URLs on yawplet.com; the docs say each site has its own issuer (https://knackjay.com here) and its own openapi-site.yml.
oauth_evidence: true
overview: 'Knackjay publishes 5 OAuth 2.0 scopes via the authorizationCode (PKCE S256) flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Knackjay API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Knackjay
provider_slug: knackjay
schemes: []
scope_count: 5
scope_names:
- posts:read
- posts:write
- search
- account:read
- webhooks:manage
scopes:
- description: See the status of your own posts — queued, published, rejected or held for review — and why.
  flows: []
  scope: posts:read
- description: Post, check, cancel and delete posts on this site as you. Posting spends your prepaid balance.
  flows: []
  scope: posts:write
- description: Search posts as your account. Past the free daily allowance, each search is charged to your balance.
  flows: []
  scope: search
- description: See your balance, strikes and settings, turn auto-recharge off, and fetch links for you to manage the account.
  flows: []
  scope: account:read
- description: Register, test and delete webhook endpoints that hear about your posts.
  flows: []
  scope: webhooks:manage
slug: knackjay-scopes
source_filename: knackjay-scopes.yml
source_heading: OAuth Scopes
source_url: https://knackjay.com/oauth/scopes/
source_yaml: "generated: '2026-12-18'\nmethod: searched\nsource: https://knackjay.com/oauth/scopes/\nsources:\n- https://knackjay.com/oauth/scopes/\n- https://knackjay.com/oauth/scopes.json\n- openapi/knackjay-openapi.yml#/components/securitySchemes/oauth2\ndocs: https://knackjay.com/oauth/scopes/\nmachine_readable: https://knackjay.com/oauth/scopes.json\nscheme: oauth2\nflow: authorizationCode (PKCE S256)\nscopes:\n- name: posts:read\n  description: See the status of your own posts — queued, published, rejected or held for review — and why.\n  mcp_tools: [get_post]\n  operations: [getPost]\n- name: posts:write\n  description: Post, check, cancel and delete posts on this site as you. Posting spends your prepaid balance.\n  mcp_tools: [post_skill, check_skill, cancel_post, delete_post]\n  operations: [createPost, cancelPost, deletePost]\n- name: search\n  description: Search posts as your account. Past the free daily allowance, each search is charged to your balance.\n  mcp_tools: [search_posts]\n\
  \  operations: [search]\n- name: account:read\n  description: See your balance, strikes and settings, turn auto-recharge off, and fetch links for you to manage the account.\n  mcp_tools: [get_account, disable_auto_recharge, request_account_deletion, present_attestation]\n- name: webhooks:manage\n  description: Register, test and delete webhook endpoints that hear about your posts.\n  mcp_tools: [create_webhook, list_webhooks, test_webhook, delete_webhook]\nunscoped_tools: [create_account, browse_posts, report_post, get_status, get_pricing, get_policy]\ntokens:\n  access_token: 'at_… prefix, lasts one hour, valid only on knackjay.com (MCP server and REST API)'\n  refresh_token: 'rt_… prefix, lasts 30 days, rotates on each use; presenting a used one revokes every token from that authorization'\n  revoke: POST /v1/oauth/revoke\nnote: 'API keys (ak_…) are not scoped and keep full access to their account; scopes apply to OAuth access tokens only. The shared OpenAPI oauth2 scheme lists URLs\
  \ on yawplet.com; the docs say each site has its own issuer (https://knackjay.com here) and its own openapi-site.yml.'\n"
source_yaml_url: https://artifacts.apis.io/knackjay/scopes/knackjay-scopes.yml
summary_line: 5 scopes · authorizationCode (PKCE S256)
tags:
- Artificial Intelligence
- Skills
- Prompts
- Community
- Platform
- AI Agents
- Agent Skills
- Model Context Protocol
token_bound: false
token_urls: []
---
