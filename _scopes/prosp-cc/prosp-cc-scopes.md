---
api_specs:
- filename: prosp-cc-credits-api-openapi.yml
  format: yaml
  label: Prosp Credits API
  slug: prosp-cc-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-credits-api-openapi.yml
- filename: prosp-cc-discoveries-api-openapi.yml
  format: yaml
  label: Prosp Discoveries API
  slug: prosp-cc-discoveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-discoveries-api-openapi.yml
- filename: prosp-cc-discovery-api-openapi.yml
  format: yaml
  label: Prosp Discovery API
  slug: prosp-cc-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-discovery-api-openapi.yml
- filename: prosp-cc-icps-api-openapi.yml
  format: yaml
  label: Prosp Icps API
  slug: prosp-cc-icps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-icps-api-openapi.yml
- filename: prosp-cc-message-intelligence-api-openapi.yml
  format: yaml
  label: Prosp Message Intelligence API
  slug: prosp-cc-message-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-message-intelligence-api-openapi.yml
- filename: prosp-cc-opportunities-api-openapi.yml
  format: yaml
  label: Prosp Opportunities API
  slug: prosp-cc-opportunities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-opportunities-api-openapi.yml
- filename: prosp-cc-prospects-api-openapi.yml
  format: yaml
  label: Prosp Prospects API
  slug: prosp-cc-prospects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-prospects-api-openapi.yml
- filename: prosp-cc-system-api-openapi.yml
  format: yaml
  label: Prosp System API
  slug: prosp-cc-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-system-api-openapi.yml
- filename: prosp-cc-tenant-api-openapi.yml
  format: yaml
  label: Prosp Tenant API
  slug: prosp-cc-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosp-cc/openapi/prosp-cc-tenant-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Prosp Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Prosp publishes 1 OAuth 2.0 scope via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Prosp API on a user''s behalf.


  Tokens are issued from https://prosp-mcp-641053169627.auth.eu-central-1.amazoncognito.com/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Prosp
provider_slug: prosp-cc
schemes:
- description: 'OAuth 2.0 machine-to-machine using the `client_credentials` grant (the

    OpenAPI `flows.clientCredentials` object below). This is the ONLY supported grant — do

    NOT use the interactive `authorization_code` flow that the identity provider''s discovery

    document may advertise; it is for a different (user-facing) client and rejects M2M.

    Your `client_id`/`client_secret` are issued per customer (via the Telegram

    `/credentials` flow). POST them to the `tokenUrl` below to obtain an access token, then

    send it as `Authorization: Bearer <token>` on every request.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://prosp-mcp-641053169627.auth.eu-central-1.amazoncognito.com/oauth2/token
  name: cognitoClientCredentials
  source: openapi/prosp-cc-openapi.yaml
scope_count: 1
scope_names:
- mcp/execute
scopes:
- description: Start and manage discoveries and read prospects.
  flows:
  - clientCredentials
  scope: mcp/execute
slug: prosp-cc-scopes
source_filename: prosp-cc-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/prosp-cc-openapi.yaml\nschemes:\n- name: cognitoClientCredentials\n  source: openapi/prosp-cc-openapi.yaml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://prosp-mcp-641053169627.auth.eu-central-1.amazoncognito.com/oauth2/token\n  description: |-\n    OAuth 2.0 machine-to-machine using the `client_credentials` grant (the\n    OpenAPI `flows.clientCredentials` object below). This is the ONLY supported grant — do\n    NOT use the interactive `authorization_code` flow that the identity provider's discovery\n    document may advertise; it is for a different (user-facing) client and rejects M2M.\n    Your `client_id`/`client_secret` are issued per customer (via the Telegram\n    `/credentials` flow). POST them to the `tokenUrl` below to obtain an access token, then\n    send it as `Authorization: Bearer <token>` on every request.\nscopes:\n- scope: mcp/execute\n  description: Start and manage discoveries and\
  \ read prospects.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/prosp-cc-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/prosp-cc/scopes/prosp-cc-scopes.yml
summary_line: 1 scope · clientCredentials
tags:
- Company
- B2B
- Sales
- Outreach
- Market Research
token_bound: false
token_urls:
- https://prosp-mcp-641053169627.auth.eu-central-1.amazoncognito.com/oauth2/token
---
