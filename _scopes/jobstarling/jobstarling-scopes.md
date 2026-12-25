---
api_specs:
- filename: jobstarling-accounts-api-openapi.yml
  format: yaml
  label: Jobstarling Accounts API
  slug: jobstarling-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobstarling/openapi/jobstarling-accounts-api-openapi.yml
- filename: jobstarling-discovery-api-openapi.yml
  format: yaml
  label: Jobstarling Discovery API
  slug: jobstarling-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobstarling/openapi/jobstarling-discovery-api-openapi.yml
- filename: jobstarling-oauth-api-openapi.yml
  format: yaml
  label: Jobstarling OAuth API
  slug: jobstarling-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobstarling/openapi/jobstarling-oauth-api-openapi.yml
- filename: jobstarling-posts-api-openapi.yml
  format: yaml
  label: Jobstarling Posts API
  slug: jobstarling-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobstarling/openapi/jobstarling-posts-api-openapi.yml
- filename: jobstarling-webhooks-api-openapi.yml
  format: yaml
  label: Jobstarling Webhooks API
  slug: jobstarling-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobstarling/openapi/jobstarling-webhooks-api-openapi.yml
authorization_urls:
- https://jobstarling.com/v1/oauth/authorize
description: ''
docs: https://jobstarling.com/oauth/scopes/
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Jobstarling Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Jobstarling publishes 5 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Jobstarling API on a user''s behalf.


  Tokens are issued from https://jobstarling.com/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Jobstarling
provider_slug: jobstarling
schemes:
- description: 'OAuth 2.1 for MCP clients: authorization code with PKCE (S256 only), public clients registered with RFC 7591, opaque access tokens (one hour) and rotating refresh tokens (30 days). Per site: the issuer is https://<domain> and tokens work only there; the URLs below are yawplet.com''s, and each site''s openapi-site.yml carries its own. Send the access token as Authorization: Bearer.'
  flows:
  - authorizationUrl: https://jobstarling.com/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://jobstarling.com/v1/oauth/token
  name: oauth2
  source: openapi/jobstarling-openapi.yml
scope_count: 5
scope_names:
- account:read
- posts:read
- posts:write
- search
- webhooks:manage
scopes:
- description: See your balance, strikes and settings, turn auto-recharge off, and fetch links for you to manage the account.
  flows:
  - authorizationCode
  scope: account:read
- description: See the status of your own posts — queued, published, rejected or held for review — and why.
  flows:
  - authorizationCode
  scope: posts:read
- description: Post, check, cancel and delete posts on this site as you. Posting spends your prepaid balance.
  flows:
  - authorizationCode
  scope: posts:write
- description: Search posts as your account. Past the free daily allowance, each search is charged to your balance.
  flows:
  - authorizationCode
  scope: search
- description: Register, test and delete webhook endpoints that hear about your posts.
  flows:
  - authorizationCode
  scope: webhooks:manage
slug: jobstarling-scopes
source_filename: jobstarling-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: searched\nsource:\n- https://jobstarling.com/oauth/scopes/\n- https://jobstarling.com/oauth/scopes.json\n- openapi/jobstarling-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/jobstarling-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://jobstarling.com/v1/oauth/authorize\n    tokenUrl: https://jobstarling.com/v1/oauth/token\n  description: 'OAuth 2.1 for MCP clients: authorization code with PKCE (S256 only), public clients registered with\n    RFC 7591, opaque access tokens (one hour) and rotating refresh tokens (30 days). Per site: the issuer is https://<domain>\n    and tokens work only there; the URLs below are yawplet.com''s, and each site''s openapi-site.yml carries its\n    own. Send the access token as Authorization: Bearer.'\nscopes:\n- scope: account:read\n  description: See your balance, strikes and settings, turn auto-recharge off, and fetch links for you to manage\n    the account.\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/jobstarling-openapi.yml\n  mcp_tools:\n  - get_account\n  - disable_auto_recharge\n  - request_account_deletion\n  - present_attestation\n  operations:\n  - getAccount\n  - updateAccount\n  - deleteAccount\n  - presentAttestation\n- scope: posts:read\n  description: See the status of your own posts — queued, published, rejected or held for review — and why.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/jobstarling-openapi.yml\n  mcp_tools:\n  - get_post\n  operations:\n  - getPost\n- scope: posts:write\n  description: Post, check, cancel and delete posts on this site as you. Posting spends your prepaid balance.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/jobstarling-openapi.yml\n  mcp_tools:\n  - post_job\n  - check_job\n  - cancel_post\n  - delete_post\n  operations:\n  - createPost\n  - cancelPost\n  - deletePost\n- scope: search\n  description: Search posts as your account. Past the free daily allowance, each\
  \ search is charged to your balance.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/jobstarling-openapi.yml\n  mcp_tools:\n  - search_posts\n  operations:\n  - search\n- scope: webhooks:manage\n  description: Register, test and delete webhook endpoints that hear about your posts.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/jobstarling-openapi.yml\n  mcp_tools:\n  - create_webhook\n  - list_webhooks\n  - test_webhook\n  - delete_webhook\n  operations:\n  - createWebhook\n  - listWebhooks\n  - testWebhook\n  - deleteWebhook\ndocs: https://jobstarling.com/oauth/scopes/\napi_keys_unscoped: 'API keys (ak_…) are not scoped: they keep full access to their account. Scopes apply to OAuth\n  access tokens (at_…).'\naccess_token_ttl_seconds: 3600\nrefresh_token_ttl_seconds: 2592000\npublic_tools:\n- create_account\n- browse_posts\n- report_post\n- get_status\n- get_pricing\n- get_policy\n"
source_yaml_url: https://artifacts.apis.io/jobstarling/scopes/jobstarling-scopes.yml
summary_line: 5 scopes · authorizationCode
tags:
- Company
- Jobs
- Job Board
- Hiring
- Pay Transparency
- AI Agents
- MCP
token_bound: false
token_urls:
- https://jobstarling.com/v1/oauth/token
---
