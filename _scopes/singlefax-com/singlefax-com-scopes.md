---
api_specs:
- filename: singlefax-com-catalog-api-openapi.yml
  format: yaml
  label: SingleFax Catalog API
  slug: singlefax-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-catalog-api-openapi.yml
- filename: singlefax-com-commerce-api-openapi.yml
  format: yaml
  label: SingleFax Commerce API
  slug: singlefax-com-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-commerce-api-openapi.yml
- filename: singlefax-com-credits-api-openapi.yml
  format: yaml
  label: SingleFax Credits API
  slug: singlefax-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-credits-api-openapi.yml
- filename: singlefax-com-faxes-api-openapi.yml
  format: yaml
  label: SingleFax Faxes API
  slug: singlefax-com-faxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-faxes-api-openapi.yml
- filename: singlefax-com-inbox-api-openapi.yml
  format: yaml
  label: SingleFax Inbox API
  slug: singlefax-com-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-inbox-api-openapi.yml
- filename: singlefax-com-machine-api-openapi.yml
  format: yaml
  label: SingleFax Machine API
  slug: singlefax-com-machine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-machine-api-openapi.yml
- filename: singlefax-com-numbers-api-openapi.yml
  format: yaml
  label: SingleFax Numbers API
  slug: singlefax-com-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-numbers-api-openapi.yml
- filename: singlefax-com-uploads-api-openapi.yml
  format: yaml
  label: SingleFax Uploads API
  slug: singlefax-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/singlefax-com/openapi/singlefax-com-uploads-api-openapi.yml
authorization_urls:
- https://api.singlefax.com/api/auth/oauth2/authorize
description: ''
docs: https://singlefax.com/auth
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: SingleFax Scopes
name_suffix: OAuth Scopes
note: 'auth.md lists scopes openid, profile, email, offline_access, fax:read, fax:draft, fax:send, inbox:read, credits:read, credits:checkout for MCP OAuth. API keys are scoped at creation (developers.md: fax:send, fax:read, inbox:read, credits:read; default keys do not include inbox:read; commerce routes need credits:checkout).'
oauth_evidence: true
overview: 'SingleFax publishes 10 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the SingleFax API on a user''s behalf.


  Tokens are issued from https://api.singlefax.com/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SingleFax
provider_slug: singlefax-com
schemes:
- description: 'OAuth 2.1 (PKCE + DCR) for MCP. Resource https://singlefax.com/mcp. Discovery: /.well-known/oauth-protected-resource'
  flows:
  - authorizationUrl: https://api.singlefax.com/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.singlefax.com/api/auth/oauth2/token
  name: oauth2
  source: openapi/singlefax-com-openapi.yml
scope_count: 10
scope_names:
- credits:checkout
- credits:read
- email
- fax:draft
- fax:read
- fax:send
- inbox:read
- offline_access
- openid
- profile
scopes:
- description: Start credit purchases; AP2 charges require separate passkey approval
  flows:
  - authorizationCode
  scope: credits:checkout
- description: Read prepaid credit balance
  flows:
  - authorizationCode
  scope: credits:read
- description: Account email
  flows:
  - authorizationCode
  scope: email
- description: Create fax drafts (MCP Checkout or page-pool send)
  flows:
  - authorizationCode
  scope: fax:draft
- description: Read fax status and history
  flows:
  - authorizationCode
  scope: fax:read
- description: Upload documents and send faxes
  flows:
  - authorizationCode
  scope: fax:send
- description: Read received faxes (non-HIPAA transcripts and fields)
  flows:
  - authorizationCode
  scope: inbox:read
- description: Refresh token for long-lived agent sessions
  flows:
  - authorizationCode
  scope: offline_access
- description: OpenID Connect identifier
  flows:
  - authorizationCode
  scope: openid
- description: Display name and profile
  flows:
  - authorizationCode
  scope: profile
slug: singlefax-com-scopes
source_filename: singlefax-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://singlefax.com/auth.md\nschemes:\n- name: oauth2\n  source: openapi/singlefax-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.singlefax.com/api/auth/oauth2/authorize\n    tokenUrl: https://api.singlefax.com/api/auth/oauth2/token\n  description: 'OAuth 2.1 (PKCE + DCR) for MCP. Resource https://singlefax.com/mcp. Discovery: /.well-known/oauth-protected-resource'\nscopes:\n- scope: credits:checkout\n  description: Start credit purchases; AP2 charges require separate passkey approval\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/singlefax-com-openapi.yml\n- scope: credits:read\n  description: Read prepaid credit balance\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/singlefax-com-openapi.yml\n- scope: email\n  description: Account email\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/singlefax-com-openapi.yml\n- scope: fax:draft\n  description: Create\
  \ fax drafts (MCP Checkout or page-pool send)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/singlefax-com-openapi.yml\n- scope: fax:read\n  description: Read fax status and history\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/singlefax-com-openapi.yml\n- scope: fax:send\n  description: Upload documents and send faxes\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/singlefax-com-openapi.yml\n- scope: inbox:read\n  description: Read received faxes (non-HIPAA transcripts and fields)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/singlefax-com-openapi.yml\n- scope: offline_access\n  description: Refresh token for long-lived agent sessions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/singlefax-com-openapi.yml\n- scope: openid\n  description: OpenID Connect identifier\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/singlefax-com-openapi.yml\n- scope: profile\n  description: Display name and profile\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/singlefax-com-openapi.yml\ndocs: https://singlefax.com/auth\nnote: 'auth.md lists scopes openid, profile, email, offline_access, fax:read, fax:draft, fax:send, inbox:read, credits:read,\n  credits:checkout for MCP OAuth. API keys are scoped at creation (developers.md: fax:send, fax:read, inbox:read,\n  credits:read; default keys do not include inbox:read; commerce routes need credits:checkout).'\n"
source_yaml_url: https://artifacts.apis.io/singlefax-com/scopes/singlefax-com-scopes.yml
summary_line: 10 scopes · authorizationCode
tags:
- Company
- Fax
- Online Fax
- Communications
- Documents
- Payments
- MCP
- AI Agents
token_bound: false
token_urls:
- https://api.singlefax.com/api/auth/oauth2/token
---
