---
api_specs:
- filename: potarix-com-account-api-openapi.yml
  format: yaml
  label: Potarix Account API
  slug: potarix-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-account-api-openapi.yml
- filename: potarix-com-admin-api-openapi.yml
  format: yaml
  label: Potarix Admin API
  slug: potarix-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-admin-api-openapi.yml
- filename: potarix-com-billing-api-openapi.yml
  format: yaml
  label: Potarix Billing API
  slug: potarix-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-billing-api-openapi.yml
- filename: potarix-com-enrich-api-openapi.yml
  format: yaml
  label: Potarix Enrich API
  slug: potarix-com-enrich-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-enrich-api-openapi.yml
- filename: potarix-com-enrichment-api-openapi.yml
  format: yaml
  label: Potarix Enrichment API
  slug: potarix-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-enrichment-api-openapi.yml
- filename: potarix-com-health-api-openapi.yml
  format: yaml
  label: Potarix Health API
  slug: potarix-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-health-api-openapi.yml
- filename: potarix-com-ledger-api-openapi.yml
  format: yaml
  label: Potarix Ledger API
  slug: potarix-com-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/potarix-com/openapi/potarix-com-ledger-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Potarix Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Potarix publishes 3 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Potarix API on a user''s behalf.


  Tokens are issued from https://api.potarix.com/enricher/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Potarix
provider_slug: potarix-com
schemes:
- description: 'OAuth 2.0 client-credentials flow (RFC 6749 section 4.4) for agents that prefer short-lived bearer tokens. Use your ptk_live_ API key as the client_secret (client_id is the key prefix). The minted access token resolves to the same account and credit balance as the API key. Discovery: /.well-known/oauth-authorization-server (RFC 8414) and /.well-known/oauth-protected-resource (RFC 9728).'
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.potarix.com/enricher/oauth/token
  name: OAuth2ClientCredentials
  source: openapi/potarix-com-enricher.yaml
scope_count: 3
scope_names:
- enricher:all
- enricher:read
- enricher:write
scopes:
- description: Full access to every enrichment, account, and billing endpoint.
  flows:
  - clientCredentials
  scope: enricher:all
- description: Read-only enrichment and account lookups.
  flows:
  - clientCredentials
  scope: enricher:read
- description: Billable mutations such as billing top-ups and checkout.
  flows:
  - clientCredentials
  scope: enricher:write
slug: potarix-com-scopes
source_filename: potarix-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/potarix-com-enricher.yaml\nschemes:\n- name: OAuth2ClientCredentials\n  source: openapi/potarix-com-enricher.yaml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.potarix.com/enricher/oauth/token\n  description: 'OAuth 2.0 client-credentials flow (RFC 6749 section 4.4) for agents that prefer\n    short-lived bearer tokens. Use your ptk_live_ API key as the client_secret (client_id is\n    the key prefix). The minted access token resolves to the same account and credit balance\n    as the API key. Discovery: /.well-known/oauth-authorization-server (RFC 8414) and /.well-known/oauth-protected-resource\n    (RFC 9728).'\nscopes:\n- scope: enricher:all\n  description: Full access to every enrichment, account, and billing endpoint.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/potarix-com-enricher.yaml\n- scope: enricher:read\n  description: Read-only enrichment and account lookups.\n  flows:\n\
  \  - clientCredentials\n  sources:\n  - openapi/potarix-com-enricher.yaml\n- scope: enricher:write\n  description: Billable mutations such as billing top-ups and checkout.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/potarix-com-enricher.yaml\n"
source_yaml_url: https://artifacts.apis.io/potarix-com/scopes/potarix-com-scopes.yml
summary_line: 3 scopes · clientCredentials
tags:
- Company
- Data
- Startups
- Funding
- Research
token_bound: false
token_urls:
- https://api.potarix.com/enricher/oauth/token
---
