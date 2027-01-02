---
api_specs:
- filename: adbtd-com-account-api-openapi.yml
  format: yaml
  label: adbtd Account API
  slug: adbtd-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-account-api-openapi.yml
- filename: adbtd-com-check-api-openapi.yml
  format: yaml
  label: adbtd Check API
  slug: adbtd-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-check-api-openapi.yml
- filename: adbtd-com-deliverability-api-openapi.yml
  format: yaml
  label: adbtd Deliverability API
  slug: adbtd-com-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-deliverability-api-openapi.yml
- filename: adbtd-com-domains-api-openapi.yml
  format: yaml
  label: adbtd Domains API
  slug: adbtd-com-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-domains-api-openapi.yml
- filename: adbtd-com-ips-api-openapi.yml
  format: yaml
  label: adbtd Ips API
  slug: adbtd-com-ips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-ips-api-openapi.yml
- filename: adbtd-com-mailboxes-api-openapi.yml
  format: yaml
  label: adbtd Mailboxes API
  slug: adbtd-com-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-mailboxes-api-openapi.yml
- filename: adbtd-com-me-api-openapi.yml
  format: yaml
  label: adbtd Me API
  slug: adbtd-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-me-api-openapi.yml
- filename: adbtd-com-messages-api-openapi.yml
  format: yaml
  label: adbtd Messages API
  slug: adbtd-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adbtd-com/openapi/adbtd-com-messages-api-openapi.yml
authorization_urls:
- https://adbtd.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: adbtd Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'adbtd publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the adbtd API on a user''s behalf.


  Tokens are issued from https://adbtd.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: adbtd
provider_slug: adbtd-com
schemes:
- description: OAuth 2.1 authorization code flow with PKCE (`S256` only). Issued tokens are `adbtd_mcp_…` keys and work on this API exactly like dashboard keys.
  flows:
  - authorizationUrl: https://adbtd.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://adbtd.com/oauth/token
  name: oauth2
  source: openapi/adbtd-com-openapi.json
scope_count: 1
scope_names:
- workspace
scopes:
- description: Full access to one workspace
  flows:
  - authorizationCode
  scope: workspace
slug: adbtd-com-scopes
source_filename: adbtd-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/adbtd-com-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/adbtd-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://adbtd.com/oauth/authorize\n    tokenUrl: https://adbtd.com/oauth/token\n  description: OAuth 2.1 authorization code flow with PKCE (`S256` only). Issued tokens are\n    `adbtd_mcp_…` keys and work on this API exactly like dashboard keys.\nscopes:\n- scope: workspace\n  description: Full access to one workspace\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/adbtd-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/adbtd-com/scopes/adbtd-com-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Email Infrastructure
- SMTP
- IMAP
- Dedicated IP
- Deliverability
- Webhook
- MCP
token_bound: false
token_urls:
- https://adbtd.com/oauth/token
---
