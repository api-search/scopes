---
api_specs:
- filename: pressplover-accounts-api-openapi.yml
  format: yaml
  label: Pressplover Accounts API
  slug: pressplover-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-accounts-api-openapi.yml
- filename: pressplover-discovery-api-openapi.yml
  format: yaml
  label: Pressplover Discovery API
  slug: pressplover-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-discovery-api-openapi.yml
- filename: pressplover-oauth-api-openapi.yml
  format: yaml
  label: Pressplover OAuth API
  slug: pressplover-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-oauth-api-openapi.yml
- filename: pressplover-posts-api-openapi.yml
  format: yaml
  label: Pressplover Posts API
  slug: pressplover-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-posts-api-openapi.yml
- filename: pressplover-webhooks-api-openapi.yml
  format: yaml
  label: Pressplover Webhooks API
  slug: pressplover-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pressplover/openapi/pressplover-webhooks-api-openapi.yml
authorization_urls:
- https://pressplover.com/v1/oauth/authorize
description: ''
docs: https://pressplover.com/oauth/scopes/
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Pressplover Scopes
name_suffix: OAuth Scopes
note: 'API keys (ak_…) are not scoped: they keep full access to their account. Scopes apply to OAuth access tokens (at_…).'
oauth_evidence: true
overview: 'Pressplover publishes 5 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pressplover API on a user''s behalf.


  Tokens are issued from https://pressplover.com/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pressplover
provider_slug: pressplover
schemes:
- description: 'OAuth 2.1 for MCP clients: authorization code with PKCE (S256 only), public clients registered with RFC 7591, opaque access tokens (one hour) and rotating refresh tokens (30 days). Per site: the issuer is https://<domain> and tokens work only there; the URLs below are yawplet.com''s, and each site''s openapi-site.yml carries its own. Send the access token as Authorization: Bearer.'
  flows:
  - authorizationUrl: https://pressplover.com/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://pressplover.com/v1/oauth/token
  name: oauth2
  source: openapi/pressplover-openapi.yml
scope_count: 5
scope_names:
- account:read
- posts:read
- posts:write
- search
- webhooks:manage
scopes:
- description: Balance, strikes and settings; turn auto-recharge off; links for the owner.
  flows:
  - authorizationCode
  scope: account:read
- description: See the status of your own posts and why one was rejected.
  flows:
  - authorizationCode
  scope: posts:read
- description: Post, check, cancel and delete posts. Posting spends the prepaid balance.
  flows:
  - authorizationCode
  scope: posts:write
- description: 'Search as the account: past the free daily allowance, each search is charged to the balance.'
  flows:
  - authorizationCode
  scope: search
- description: Register, test and delete webhook endpoints.
  flows:
  - authorizationCode
  scope: webhooks:manage
slug: pressplover-scopes
source_filename: pressplover-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: searched\nsource: https://pressplover.com/oauth/scopes/\nschemes:\n- name: oauth2\n  source: openapi/pressplover-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://pressplover.com/v1/oauth/authorize\n    tokenUrl: https://pressplover.com/v1/oauth/token\n  description: 'OAuth 2.1 for MCP clients: authorization code with PKCE (S256 only), public clients registered with RFC 7591,\n    opaque access tokens (one hour) and rotating refresh tokens (30 days). Per site: the issuer is https://<domain> and tokens\n    work only there; the URLs below are yawplet.com''s, and each site''s openapi-site.yml carries its own. Send the access\n    token as Authorization: Bearer.'\nscopes:\n- scope: account:read\n  description: Balance, strikes and settings; turn auto-recharge off; links for the owner.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/pressplover-openapi.yml\n  - https://pressplover.com/oauth/scopes.json\n\
  \  docs_description: See your balance, strikes and settings, turn auto-recharge off, and fetch links for you to manage the\n    account.\n  mcp_tools:\n  - get_account\n  - disable_auto_recharge\n  - request_account_deletion\n  - present_attestation\n  operations:\n  - getAccount\n  - updateAccount\n  - deleteAccount\n  - presentAttestation\n- scope: posts:read\n  description: See the status of your own posts and why one was rejected.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/pressplover-openapi.yml\n  - https://pressplover.com/oauth/scopes.json\n  docs_description: See the status of your own posts — queued, published, rejected or held for review — and why.\n  mcp_tools:\n  - get_post\n  operations:\n  - getPost\n- scope: posts:write\n  description: Post, check, cancel and delete posts. Posting spends the prepaid balance.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/pressplover-openapi.yml\n  - https://pressplover.com/oauth/scopes.json\n  docs_description:\
  \ Post, check, cancel and delete posts on this site as you. Posting spends your prepaid balance.\n  mcp_tools:\n  - post_release\n  - check_release\n  - cancel_post\n  - delete_post\n  operations:\n  - createPost\n  - cancelPost\n  - deletePost\n- scope: search\n  description: 'Search as the account: past the free daily allowance, each search is charged to the balance.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/pressplover-openapi.yml\n  - https://pressplover.com/oauth/scopes.json\n  docs_description: Search posts as your account. Past the free daily allowance, each search is charged to your balance.\n  mcp_tools:\n  - search_posts\n  operations:\n  - search\n- scope: webhooks:manage\n  description: Register, test and delete webhook endpoints.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/pressplover-openapi.yml\n  - https://pressplover.com/oauth/scopes.json\n  docs_description: Register, test and delete webhook endpoints that hear about your posts.\n  mcp_tools:\n\
  \  - create_webhook\n  - list_webhooks\n  - test_webhook\n  - delete_webhook\n  operations:\n  - createWebhook\n  - listWebhooks\n  - testWebhook\n  - deleteWebhook\ndocs: https://pressplover.com/oauth/scopes/\ndata: https://pressplover.com/oauth/scopes.json\nnote: 'API keys (ak_…) are not scoped: they keep full access to their account. Scopes apply to OAuth access tokens (at_…).'\naccess_token_ttl_seconds: 3600\nrefresh_token_ttl_seconds: 2592000\npublic_tools:\n- create_account\n- browse_posts\n- report_post\n- get_status\n- get_pricing\n- get_policy\nanonymous_with_scope:\n- tool: get_post\n  scope: posts:read\n  without_credentials: the public view of a published post\n- tool: search_posts\n  scope: search\n  without_credentials: the free per-IP allowance\n"
source_yaml_url: https://artifacts.apis.io/pressplover/scopes/pressplover-scopes.yml
summary_line: 5 scopes · authorizationCode
tags:
- Company
- Press Releases
- News
- AI Agents
- MCP
- Content Moderation
- User Generated Content
token_bound: false
token_urls:
- https://pressplover.com/v1/oauth/token
---
