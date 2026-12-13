---
api_specs:
- filename: sirion-contract-requests-api-openapi.yml
  format: yaml
  label: Sirion Contract Requests API
  slug: sirion-contract-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sirion/openapi/sirion-contract-requests-api-openapi.yml
- filename: sirion-contracts-api-openapi.yml
  format: yaml
  label: Sirion Contracts API
  slug: sirion-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sirion/openapi/sirion-contracts-api-openapi.yml
- filename: sirion-metadata-clauses-api-openapi.yml
  format: yaml
  label: Sirion Metadata & Clauses API
  slug: sirion-metadata-clauses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sirion/openapi/sirion-metadata-clauses-api-openapi.yml
- filename: sirion-obligations-api-openapi.yml
  format: yaml
  label: Sirion Obligations API
  slug: sirion-obligations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sirion/openapi/sirion-obligations-api-openapi.yml
- filename: sirion-suppliers-api-openapi.yml
  format: yaml
  label: Sirion Suppliers API
  slug: sirion-suppliers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sirion/openapi/sirion-suppliers-api-openapi.yml
- filename: sirion-webhooks-api-openapi.yml
  format: yaml
  label: Sirion Webhooks API
  slug: sirion-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sirion/openapi/sirion-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: none
name: Sirion Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Sirion uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://your-org.sirioncloud.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Sirion
provider_slug: sirion
schemes:
- description: 'OAuth 2.0 client credentials grant. CONFIRMED: a Sirion tenant admin generates an OAuth Client Id and OAuth Client Secret under Admin 2.0 -> Business API & Integrations (OAuth Client Setup), used to obtain an access token for the Sirion B2B APIs. The token URL below is MODELED / tenant-specific and must be replaced with your tenant''s actual token endpoint.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-org.sirioncloud.com/oauth/token
  name: oauth2ClientCredentials
  source: openapi/sirion-contract-requests-api-openapi.yml
- description: 'OAuth 2.0 client credentials grant. CONFIRMED: a Sirion tenant admin generates an OAuth Client Id and OAuth Client Secret under Admin 2.0 -> Business API & Integrations (OAuth Client Setup), used to obtain an access token for the Sirion B2B APIs. The token URL below is MODELED / tenant-specific and must be replaced with your tenant''s actual token endpoint.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-org.sirioncloud.com/oauth/token
  name: oauth2ClientCredentials
  source: openapi/sirion-contracts-api-openapi.yml
- description: 'OAuth 2.0 client credentials grant. CONFIRMED: a Sirion tenant admin generates an OAuth Client Id and OAuth Client Secret under Admin 2.0 -> Business API & Integrations (OAuth Client Setup), used to obtain an access token for the Sirion B2B APIs. The token URL below is MODELED / tenant-specific and must be replaced with your tenant''s actual token endpoint.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-org.sirioncloud.com/oauth/token
  name: oauth2ClientCredentials
  source: openapi/sirion-metadata-clauses-api-openapi.yml
- description: 'OAuth 2.0 client credentials grant. CONFIRMED: a Sirion tenant admin generates an OAuth Client Id and OAuth Client Secret under Admin 2.0 -> Business API & Integrations (OAuth Client Setup), used to obtain an access token for the Sirion B2B APIs. The token URL below is MODELED / tenant-specific and must be replaced with your tenant''s actual token endpoint.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-org.sirioncloud.com/oauth/token
  name: oauth2ClientCredentials
  source: openapi/sirion-obligations-api-openapi.yml
- description: 'OAuth 2.0 client credentials grant. CONFIRMED: a Sirion tenant admin generates an OAuth Client Id and OAuth Client Secret under Admin 2.0 -> Business API & Integrations (OAuth Client Setup), used to obtain an access token for the Sirion B2B APIs. The token URL below is MODELED / tenant-specific and must be replaced with your tenant''s actual token endpoint.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-org.sirioncloud.com/oauth/token
  name: oauth2ClientCredentials
  source: openapi/sirion-suppliers-api-openapi.yml
- description: 'OAuth 2.0 client credentials grant. CONFIRMED: a Sirion tenant admin generates an OAuth Client Id and OAuth Client Secret under Admin 2.0 -> Business API & Integrations (OAuth Client Setup), used to obtain an access token for the Sirion B2B APIs. The token URL below is MODELED / tenant-specific and must be replaced with your tenant''s actual token endpoint.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://your-org.sirioncloud.com/oauth/token
  name: oauth2ClientCredentials
  source: openapi/sirion-webhooks-api-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: sirion-scopes
source_filename: sirion-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: none\nsource: openapi/sirion-contract-requests-api-openapi.yml, openapi/sirion-contracts-api-openapi.yml,\n  openapi/sirion-metadata-clauses-api-openapi.yml, openapi/sirion-obligations-api-openapi.yml,\n  openapi/sirion-suppliers-api-openapi.yml, openapi/sirion-webhooks-api-openapi.yml\nschemes:\n- name: oauth2ClientCredentials\n  source: openapi/sirion-contract-requests-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-org.sirioncloud.com/oauth/token\n  description: 'OAuth 2.0 client credentials grant. CONFIRMED: a Sirion tenant admin generates\n    an OAuth Client Id and OAuth Client Secret under Admin 2.0 -> Business API & Integrations\n    (OAuth Client Setup), used to obtain an access token for the Sirion B2B APIs. The token\n    URL below is MODELED / tenant-specific and must be replaced with your tenant''s actual token\n    endpoint.'\n- name: oauth2ClientCredentials\n  source: openapi/sirion-contracts-api-openapi.yml\n\
  \  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-org.sirioncloud.com/oauth/token\n  description: 'OAuth 2.0 client credentials grant. CONFIRMED: a Sirion tenant admin generates\n    an OAuth Client Id and OAuth Client Secret under Admin 2.0 -> Business API & Integrations\n    (OAuth Client Setup), used to obtain an access token for the Sirion B2B APIs. The token\n    URL below is MODELED / tenant-specific and must be replaced with your tenant''s actual token\n    endpoint.'\n- name: oauth2ClientCredentials\n  source: openapi/sirion-metadata-clauses-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-org.sirioncloud.com/oauth/token\n  description: 'OAuth 2.0 client credentials grant. CONFIRMED: a Sirion tenant admin generates\n    an OAuth Client Id and OAuth Client Secret under Admin 2.0 -> Business API & Integrations\n    (OAuth Client Setup), used to obtain an access token for the Sirion B2B APIs. The token\n    URL below is MODELED /\
  \ tenant-specific and must be replaced with your tenant''s actual token\n    endpoint.'\n- name: oauth2ClientCredentials\n  source: openapi/sirion-obligations-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-org.sirioncloud.com/oauth/token\n  description: 'OAuth 2.0 client credentials grant. CONFIRMED: a Sirion tenant admin generates\n    an OAuth Client Id and OAuth Client Secret under Admin 2.0 -> Business API & Integrations\n    (OAuth Client Setup), used to obtain an access token for the Sirion B2B APIs. The token\n    URL below is MODELED / tenant-specific and must be replaced with your tenant''s actual token\n    endpoint.'\n- name: oauth2ClientCredentials\n  source: openapi/sirion-suppliers-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-org.sirioncloud.com/oauth/token\n  description: 'OAuth 2.0 client credentials grant. CONFIRMED: a Sirion tenant admin generates\n    an OAuth Client Id and OAuth Client Secret\
  \ under Admin 2.0 -> Business API & Integrations\n    (OAuth Client Setup), used to obtain an access token for the Sirion B2B APIs. The token\n    URL below is MODELED / tenant-specific and must be replaced with your tenant''s actual token\n    endpoint.'\n- name: oauth2ClientCredentials\n  source: openapi/sirion-webhooks-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://your-org.sirioncloud.com/oauth/token\n  description: 'OAuth 2.0 client credentials grant. CONFIRMED: a Sirion tenant admin generates\n    an OAuth Client Id and OAuth Client Secret under Admin 2.0 -> Business API & Integrations\n    (OAuth Client Setup), used to obtain an access token for the Sirion B2B APIs. The token\n    URL below is MODELED / tenant-specific and must be replaced with your tenant''s actual token\n    endpoint.'\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/sirion/scopes/sirion-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Contract Management
- Contract Lifecycle Management
- Contracts
- Artificial Intelligence
- Enterprise
- Legal
- Agreements
- Supplier Management
- Obligations
token_bound: false
token_urls:
- https://your-org.sirioncloud.com/oauth/token
---
