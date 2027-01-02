---
api_specs:
- filename: qrdx-dev-ai-art-api-openapi.yml
  format: yaml
  label: QRdx AI art API
  slug: qrdx-dev-ai-art-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-ai-art-api-openapi.yml
- filename: qrdx-dev-barcodes-api-openapi.yml
  format: yaml
  label: QRdx Barcodes API
  slug: qrdx-dev-barcodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-barcodes-api-openapi.yml
- filename: qrdx-dev-codes-api-openapi.yml
  format: yaml
  label: QRdx Codes API
  slug: qrdx-dev-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-codes-api-openapi.yml
- filename: qrdx-dev-community-api-openapi.yml
  format: yaml
  label: QRdx Community API
  slug: qrdx-dev-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-community-api-openapi.yml
- filename: qrdx-dev-conversions-api-openapi.yml
  format: yaml
  label: QRdx Conversions API
  slug: qrdx-dev-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-conversions-api-openapi.yml
- filename: qrdx-dev-hooks-api-openapi.yml
  format: yaml
  label: QRdx Hooks API
  slug: qrdx-dev-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-hooks-api-openapi.yml
- filename: qrdx-dev-path-aliases-api-openapi.yml
  format: yaml
  label: QRdx Path aliases API
  slug: qrdx-dev-path-aliases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-path-aliases-api-openapi.yml
- filename: qrdx-dev-profile-api-openapi.yml
  format: yaml
  label: QRdx Profile API
  slug: qrdx-dev-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-profile-api-openapi.yml
- filename: qrdx-dev-qr-images-api-openapi.yml
  format: yaml
  label: QRdx QR images API
  slug: qrdx-dev-qr-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-qr-images-api-openapi.yml
- filename: qrdx-dev-scans-api-openapi.yml
  format: yaml
  label: QRdx Scans API
  slug: qrdx-dev-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-scans-api-openapi.yml
- filename: qrdx-dev-themes-api-openapi.yml
  format: yaml
  label: QRdx Themes API
  slug: qrdx-dev-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrdx-dev/openapi/qrdx-dev-themes-api-openapi.yml
authorization_urls:
- https://qrdx.dev/api/oauth/authorize
description: ''
docs: https://qrdx.dev/docs/developers/rest-api#scopes
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: QRdx Scopes
name_suffix: OAuth Scopes
note: API keys and OAuth apps share one set of scopes; out-of-scope requests get 403 INSUFFICIENT_SCOPE. PKCE S256 only; discovery at https://qrdx.dev/.well-known/oauth-authorization-server (RFC 8414).
oauth_evidence: true
overview: 'QRdx publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the QRdx API on a user''s behalf.


  Tokens are issued from https://qrdx.dev/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: QRdx
provider_slug: qrdx-dev
schemes:
- description: 'An OAuth 2.0 access token, sent as `Authorization: Bearer <token>`. Register an app in [Settings → API keys & apps](https://qrdx.dev/dashboard?to=settings/developers), send the user through authorization (PKCE S256), then exchange the code for a token. Access tokens last 1 hour; refresh tokens 30 days. [Step by step](https://qrdx.dev/docs/developers/rest-api#get-an-access-token).'
  flows:
  - authorizationUrl: https://qrdx.dev/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://qrdx.dev/api/oauth/token
  name: oauth2
  source: openapi/qrdx-dev-openapi.yml
scope_count: 4
scope_names:
- codes:read
- codes:write
- profile:read
- themes:read
scopes:
- description: Read your dynamic QR codes and their scan analytics
  flows:
  - authorizationCode
  scope: codes:read
- description: Create, edit and delete your dynamic QR codes, report conversions and manage webhook subscriptions
  flows:
  - authorizationCode
  scope: codes:write
- description: Read your profile (name, email and avatar)
  flows:
  - authorizationCode
  scope: profile:read
- description: Read your saved QR themes
  flows:
  - authorizationCode
  scope: themes:read
slug: qrdx-dev-scopes
source_filename: qrdx-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://qrdx.dev/docs/developers/rest-api#scopes\nschemes:\n- name: oauth2\n  source: openapi/qrdx-dev-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://qrdx.dev/api/oauth/authorize\n    tokenUrl: https://qrdx.dev/api/oauth/token\n  description: 'An OAuth 2.0 access token, sent as `Authorization: Bearer <token>`. Register an app in [Settings\n    → API keys & apps](https://qrdx.dev/dashboard?to=settings/developers), send the user through authorization (PKCE\n    S256), then exchange the code for a token. Access tokens last 1 hour; refresh tokens 30 days. [Step by step](https://qrdx.dev/docs/developers/rest-api#get-an-access-token).'\nscopes:\n- scope: codes:read\n  description: Read your dynamic QR codes and their scan analytics\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/qrdx-dev-openapi.yml\n  - https://qrdx.dev/docs/developers/rest-api#scopes\n  docs_description: Read dynamic\
  \ codes, scan analytics, saved barcodes and hooks\n- scope: codes:write\n  description: Create, edit and delete your dynamic QR codes, report conversions and manage webhook subscriptions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/qrdx-dev-openapi.yml\n  - https://qrdx.dev/docs/developers/rest-api#scopes\n  docs_description: Everything `codes:read` allows, plus creating, editing and deleting codes and barcodes, AI art,\n    reporting conversions and managing hooks\n- scope: profile:read\n  description: Read your profile (name, email and avatar)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/qrdx-dev-openapi.yml\n  - https://qrdx.dev/docs/developers/rest-api#scopes\n  docs_description: 'Read the user''s name, email and avatar: `GET /v1/me`, `GET /api/oauth/userinfo`'\n- scope: themes:read\n  description: Read your saved QR themes\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/qrdx-dev-openapi.yml\n  - https://qrdx.dev/docs/developers/rest-api#scopes\n\
  \  docs_description: 'Read saved QR themes and the workspace Brand Kit: `GET /v1/themes`, `GET /v1/themes/{id}`,\n    `GET /v1/brand-kit`'\ndocs: https://qrdx.dev/docs/developers/rest-api#scopes\nnote: API keys and OAuth apps share one set of scopes; out-of-scope requests get 403 INSUFFICIENT_SCOPE. PKCE S256\n  only; discovery at https://qrdx.dev/.well-known/oauth-authorization-server (RFC 8414).\n"
source_yaml_url: https://artifacts.apis.io/qrdx-dev/scopes/qrdx-dev-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- QR Codes
- Dynamic QR Codes
- Barcodes
- Analytics
- Open Source
- MCP
- REST API
token_bound: false
token_urls:
- https://qrdx.dev/api/oauth/token
---
