---
api_specs:
- filename: untax-io-audits-api-openapi.yml
  format: yaml
  label: Untax Audits API
  slug: untax-io-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-audits-api-openapi.yml
- filename: untax-io-escrow-api-openapi.yml
  format: yaml
  label: Untax Escrow API
  slug: untax-io-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-escrow-api-openapi.yml
- filename: untax-io-evidence-api-openapi.yml
  format: yaml
  label: Untax Evidence API
  slug: untax-io-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-evidence-api-openapi.yml
- filename: untax-io-mcp-api-openapi.yml
  format: yaml
  label: Untax MCP API
  slug: untax-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-mcp-api-openapi.yml
- filename: untax-io-microtransactions-api-openapi.yml
  format: yaml
  label: Untax Microtransactions API
  slug: untax-io-microtransactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-microtransactions-api-openapi.yml
- filename: untax-io-oauth-api-openapi.yml
  format: yaml
  label: Untax OAuth API
  slug: untax-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-oauth-api-openapi.yml
- filename: untax-io-pay-api-openapi.yml
  format: yaml
  label: Untax Pay API
  slug: untax-io-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-pay-api-openapi.yml
- filename: untax-io-properties-api-openapi.yml
  format: yaml
  label: Untax Properties API
  slug: untax-io-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-properties-api-openapi.yml
- filename: untax-io-veteran-api-openapi.yml
  format: yaml
  label: Untax Veteran API
  slug: untax-io-veteran-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-veteran-api-openapi.yml
- filename: untax-io-webhooks-api-openapi.yml
  format: yaml
  label: Untax Webhooks API
  slug: untax-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untax-io/openapi/untax-io-webhooks-api-openapi.yml
authorization_urls:
- https://untax.io/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Untax Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Untax publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Untax API on a user''s behalf.


  Tokens are issued from https://untax.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Untax
provider_slug: untax-io
schemes:
- description: Explicit account consent with an exact product audience and supported permissions.
  flows:
  - authorizationUrl: https://untax.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://untax.io/oauth/token
  name: oauth2
  source: openapi/untax-io-openapi.yml
scope_count: 3
scope_names:
- owner:read
- owner:sandbox
- owner:va
scopes:
- description: Read explicitly consented saved property reviews
  flows:
  - authorizationCode
  scope: owner:read
- description: Run explicitly enabled test checkout and draft delivery
  flows:
  - authorizationCode
  scope: owner:sandbox
- description: Review separately consented saved VA sandbox verification
  flows:
  - authorizationCode
  scope: owner:va
slug: untax-io-scopes
source_filename: untax-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/untax-io-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/untax-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://untax.io/oauth/authorize\n    tokenUrl: https://untax.io/oauth/token\n  description: Explicit account consent with an exact product audience and supported permissions.\nscopes:\n- scope: owner:read\n  description: Read explicitly consented saved property reviews\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/untax-io-openapi.yml\n- scope: owner:sandbox\n  description: Run explicitly enabled test checkout and draft delivery\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/untax-io-openapi.yml\n- scope: owner:va\n  description: Review separately consented saved VA sandbox verification\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/untax-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/untax-io/scopes/untax-io-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Company
- Property Tax
- Veteran Owned
- Real Estate
- Financial Tech
token_bound: false
token_urls:
- https://untax.io/oauth/token
---
