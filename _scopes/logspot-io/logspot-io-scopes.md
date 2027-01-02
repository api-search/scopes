---
api_specs:
- filename: logspot-io-actions-api-openapi.yml
  format: yaml
  label: Leapio Actions API
  slug: logspot-io-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-actions-api-openapi.yml
- filename: logspot-io-analytics-api-openapi.yml
  format: yaml
  label: Leapio Analytics API
  slug: logspot-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-analytics-api-openapi.yml
- filename: logspot-io-companies-api-openapi.yml
  format: yaml
  label: Leapio Companies API
  slug: logspot-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-companies-api-openapi.yml
- filename: logspot-io-consent-api-openapi.yml
  format: yaml
  label: Leapio Consent API
  slug: logspot-io-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-consent-api-openapi.yml
- filename: logspot-io-events-api-openapi.yml
  format: yaml
  label: Leapio Events API
  slug: logspot-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-events-api-openapi.yml
- filename: logspot-io-groups-api-openapi.yml
  format: yaml
  label: Leapio Groups API
  slug: logspot-io-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-groups-api-openapi.yml
- filename: logspot-io-identities-api-openapi.yml
  format: yaml
  label: Leapio Identities API
  slug: logspot-io-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-identities-api-openapi.yml
- filename: logspot-io-identity-api-openapi.yml
  format: yaml
  label: Leapio Identity API
  slug: logspot-io-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-identity-api-openapi.yml
- filename: logspot-io-organization-api-openapi.yml
  format: yaml
  label: Leapio Organization API
  slug: logspot-io-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-organization-api-openapi.yml
- filename: logspot-io-privacy-requests-api-openapi.yml
  format: yaml
  label: Leapio Privacy Requests API
  slug: logspot-io-privacy-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-privacy-requests-api-openapi.yml
- filename: logspot-io-revenue-api-openapi.yml
  format: yaml
  label: Leapio Revenue API
  slug: logspot-io-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/logspot-io/openapi/logspot-io-revenue-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.leapio.com/docs/api-authentication
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: Leapio Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Leapio publishes 15 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Leapio API on a user''s behalf.


  Tokens are issued from https://api.leapio.com/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Leapio
provider_slug: logspot-io
schemes:
- description: 'Organization OAuth client for machine-to-machine access. Exchange the client id and secret for a short-lived access token with `client_credentials`, passing `resource=<server>/v1`, then send it as `Authorization: Bearer`. Scopes are limited to the client ceiling set when it was created.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.leapio.com/api/auth/oauth2/token
  name: oauthClient
  source: openapi/logspot-io-openapi.yml
scope_count: 15
scope_names:
- actions:read
- actions:write
- analytics:read
- companies:write
- consent:write
- events:read
- events:write
- groups:write
- identities:read
- identities:write
- organization:read
- privacy_requests:read
- privacy_requests:write
- projects:read
- revenue:read
scopes:
- description: List saved actions and the action catalog.
  flows:
  - clientCredentials
  scope: actions:read
- description: Create saved actions and run them (running may spend credits).
  flows:
  - clientCredentials
  scope: actions:write
- description: Read analytics counts, aggregates, and metrics. Property totals can add up amounts sent on events.
  flows:
  - clientCredentials
  scope: analytics:read
- description: Create Target Accounts and update company profiles.
  flows:
  - clientCredentials
  scope: companies:write
- description: Record consent server-side via /consent.
  flows:
  - clientCredentials
  scope: consent:write
- description: Search raw events via /search-events, including any amounts sent on them.
  flows:
  - clientCredentials
  scope: events:read
- description: Send events server-side via /track.
  flows:
  - clientCredentials
  scope: events:write
- description: Associate users with groups via /group.
  flows:
  - clientCredentials
  scope: groups:write
- description: Read identity profiles, sessions, and activity. Includes personal data.
  flows:
  - clientCredentials
  scope: identities:read
- description: Identify users server-side via /identify.
  flows:
  - clientCredentials
  scope: identities:write
- description: Read organization members and settings metadata.
  flows:
  - clientCredentials
  scope: organization:read
- description: Read the status and results of privacy requests (deletion and export, also called DSR/DSAR).
  flows:
  - clientCredentials
  scope: privacy_requests:read
- description: File deletion and export (DSAR) privacy requests for the organization.
  flows:
  - clientCredentials
  scope: privacy_requests:write
- description: List the organization's projects.
  flows:
  - clientCredentials
  scope: projects:read
- description: Read revenue metrics, attribution, and cohorts, plus the revenue on company and user metrics.
  flows:
  - clientCredentials
  scope: revenue:read
slug: logspot-io-scopes
source_filename: logspot-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.leapio.com/docs/api-authentication\nschemes:\n- name: oauthClient\n  source: openapi/logspot-io-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.leapio.com/api/auth/oauth2/token\n  description: 'Organization OAuth client for machine-to-machine access. Exchange the client id and secret for a short-lived access token with `client_credentials`, passing `resource=<server>/v1`, then\n    send it as `Authorization: Bearer`. Scopes are limited to the client ceiling set when it was created.'\nscopes:\n- scope: actions:read\n  description: List saved actions and the action catalog.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n- scope: actions:write\n  description: Create saved actions and run them (running may spend credits).\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n- scope: analytics:read\n  description: Read analytics\
  \ counts, aggregates, and metrics. Property totals can add up amounts sent on events.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n- scope: companies:write\n  description: Create Target Accounts and update company profiles.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n- scope: consent:write\n  description: Record consent server-side via /consent.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n- scope: events:read\n  description: Search raw events via /search-events, including any amounts sent on them.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n- scope: events:write\n  description: Send events server-side via /track.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n- scope: groups:write\n  description: Associate users with groups via /group.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n\
  - scope: identities:read\n  description: Read identity profiles, sessions, and activity. Includes personal data.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n- scope: identities:write\n  description: Identify users server-side via /identify.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n- scope: organization:read\n  description: Read organization members and settings metadata.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n- scope: privacy_requests:read\n  description: Read the status and results of privacy requests (deletion and export, also called DSR/DSAR).\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n- scope: privacy_requests:write\n  description: File deletion and export (DSAR) privacy requests for the organization.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n- scope: projects:read\n  description: List\
  \ the organization's projects.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\n- scope: revenue:read\n  description: Read revenue metrics, attribution, and cohorts, plus the revenue on company and user metrics.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/logspot-io-openapi.yml\ndocs: https://www.leapio.com/docs/api-authentication\nplan_note: Docs table marks events:read, analytics:read, revenue:read, identities:read, projects:read and organization:read as Pro; write scopes and privacy_requests scopes as All.\n"
source_yaml_url: https://artifacts.apis.io/logspot-io/scopes/logspot-io-scopes.yml
summary_line: 15 scopes · clientCredentials
tags:
- Company
- Analytics
- Product Analytics
- Go-To-Market
- Identity Resolution
- Revenue Attribution
- MCP
- Consent
token_bound: false
token_urls:
- https://api.leapio.com/api/auth/oauth2/token
---
