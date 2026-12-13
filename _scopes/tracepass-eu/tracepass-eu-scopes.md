---
api_specs:
- filename: tracepass-eu-openapi.yml
  format: yaml
  label: TracePass API
  slug: tracepass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracepass-eu/openapi/tracepass-eu-openapi.yml
authorization_urls:
- https://app.tracepass.eu/api/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: TracePass Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'TracePass publishes 10 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the TracePass API on a user''s behalf.


  Tokens are issued from https://app.tracepass.eu/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: TracePass
provider_slug: tracepass-eu
schemes:
- description: 'OAuth 2.0 with PKCE — the user-authorized method, best for

    third-party apps and AI assistants that act on a user''s

    behalf. A user grants specific scopes on a consent screen;

    the resulting access token is limited to the intersection of

    the user''s dashboard role and the granted scopes. Register an

    app at Developer → OAuth Apps, or via Dynamic Client

    Registration (RFC 7591) at `/api/oauth/register`. Discovery

    metadata is at `/.well-known/oauth-authorization-server`.'
  flows:
  - authorizationUrl: https://app.tracepass.eu/api/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://app.tracepass.eu/api/oauth/token
  name: OAuth2
  source: openapi/tracepass-eu-openapi.yml
scope_count: 10
scope_names:
- access_grants:read
- access_grants:write
- documents:read
- documents:write
- offline_access
- passports:read
- passports:write
- regulatory:read
- suppliers:read
- suppliers:write
scopes:
- description: See who you have shared restricted passport data with
  flows:
  - authorizationCode
  scope: access_grants:read
- description: Share restricted passport data with partners and revoke it (admin role)
  flows:
  - authorizationCode
  scope: access_grants:write
- description: Read uploaded documents and extractions
  flows:
  - authorizationCode
  scope: documents:read
- description: Upload documents and run AI extractions
  flows:
  - authorizationCode
  scope: documents:write
- description: Issue a refresh token (stay connected)
  flows:
  - authorizationCode
  scope: offline_access
- description: View products and digital product passports
  flows:
  - authorizationCode
  scope: passports:read
- description: Create and update passports (publishing stays in the dashboard)
  flows:
  - authorizationCode
  scope: passports:write
- description: Check product scope against EU DPP regulations
  flows:
  - authorizationCode
  scope: regulatory:read
- description: View supplier requests
  flows:
  - authorizationCode
  scope: suppliers:read
- description: Create and manage supplier requests
  flows:
  - authorizationCode
  scope: suppliers:write
slug: tracepass-eu-scopes
source_filename: tracepass-eu-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/tracepass-eu-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/tracepass-eu-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.tracepass.eu/api/oauth/authorize\n    tokenUrl: https://app.tracepass.eu/api/oauth/token\n  description: |-\n    OAuth 2.0 with PKCE — the user-authorized method, best for\n    third-party apps and AI assistants that act on a user's\n    behalf. A user grants specific scopes on a consent screen;\n    the resulting access token is limited to the intersection of\n    the user's dashboard role and the granted scopes. Register an\n    app at Developer → OAuth Apps, or via Dynamic Client\n    Registration (RFC 7591) at `/api/oauth/register`. Discovery\n    metadata is at `/.well-known/oauth-authorization-server`.\nscopes:\n- scope: access_grants:read\n  description: See who you have shared restricted passport data with\n  flows:\n  - authorizationCode\n  sources:\n\
  \  - openapi/tracepass-eu-openapi.yml\n- scope: access_grants:write\n  description: Share restricted passport data with partners and revoke it (admin role)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tracepass-eu-openapi.yml\n- scope: documents:read\n  description: Read uploaded documents and extractions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tracepass-eu-openapi.yml\n- scope: documents:write\n  description: Upload documents and run AI extractions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tracepass-eu-openapi.yml\n- scope: offline_access\n  description: Issue a refresh token (stay connected)\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tracepass-eu-openapi.yml\n- scope: passports:read\n  description: View products and digital product passports\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tracepass-eu-openapi.yml\n- scope: passports:write\n  description: Create and update passports (publishing stays in the dashboard)\n\
  \  flows:\n  - authorizationCode\n  sources:\n  - openapi/tracepass-eu-openapi.yml\n- scope: regulatory:read\n  description: Check product scope against EU DPP regulations\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tracepass-eu-openapi.yml\n- scope: suppliers:read\n  description: View supplier requests\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tracepass-eu-openapi.yml\n- scope: suppliers:write\n  description: Create and manage supplier requests\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/tracepass-eu-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/tracepass-eu/scopes/tracepass-eu-scopes.yml
summary_line: 10 scopes · authorizationCode
tags:
- Company
- Artificial Intelligence
- Digital Product Passport
- EU-Regulation
- Sustainability
token_bound: false
token_urls:
- https://app.tracepass.eu/api/oauth/token
---
