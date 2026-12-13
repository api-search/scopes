---
api_specs:
- filename: rightis-org-console-api-openapi.yml
  format: yaml
  label: Rightis Console API
  slug: rightis-org-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-console-api-openapi.yml
- filename: rightis-org-datasets-api-openapi.yml
  format: yaml
  label: Rightis Datasets API
  slug: rightis-org-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-datasets-api-openapi.yml
- filename: rightis-org-ip-assets-api-openapi.yml
  format: yaml
  label: Rightis Ip Assets API
  slug: rightis-org-ip-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-ip-assets-api-openapi.yml
- filename: rightis-org-licenses-api-openapi.yml
  format: yaml
  label: Rightis Licenses API
  slug: rightis-org-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-licenses-api-openapi.yml
- filename: rightis-org-persona-licenses-api-openapi.yml
  format: yaml
  label: Rightis Persona Licenses API
  slug: rightis-org-persona-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-persona-licenses-api-openapi.yml
- filename: rightis-org-proposals-api-openapi.yml
  format: yaml
  label: Rightis Proposals API
  slug: rightis-org-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-proposals-api-openapi.yml
- filename: rightis-org-provenance-api-openapi.yml
  format: yaml
  label: Rightis Provenance API
  slug: rightis-org-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-provenance-api-openapi.yml
- filename: rightis-org-public-api-openapi.yml
  format: yaml
  label: Rightis Public API
  slug: rightis-org-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-public-api-openapi.yml
- filename: rightis-org-rights-api-openapi.yml
  format: yaml
  label: Rightis Rights API
  slug: rightis-org-rights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-rights-api-openapi.yml
- filename: rightis-org-rights-holders-api-openapi.yml
  format: yaml
  label: Rightis Rights Holders API
  slug: rightis-org-rights-holders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-rights-holders-api-openapi.yml
- filename: rightis-org-sandbox-api-openapi.yml
  format: yaml
  label: Rightis Sandbox API
  slug: rightis-org-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-sandbox-api-openapi.yml
- filename: rightis-org-settlements-api-openapi.yml
  format: yaml
  label: Rightis Settlements API
  slug: rightis-org-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-settlements-api-openapi.yml
- filename: rightis-org-usage-api-openapi.yml
  format: yaml
  label: Rightis Usage API
  slug: rightis-org-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rightis-org/openapi/rightis-org-usage-api-openapi.yml
authorization_urls:
- https://rightis.org/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Rightis Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Rightis publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Rightis API on a user''s behalf.


  Tokens are issued from https://rightis.org/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Rightis
provider_slug: rightis-org
schemes:
- flows:
  - authorizationUrl: https://rightis.org/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://rightis.org/api/oauth/token
  name: oauth2
  source: openapi/rightis-org-openapi.json
scope_count: 2
scope_names:
- console:manage
- rights:check
scopes:
- description: 'Developer console: organisation, apps and keys (OAuth only, never on an API key)'
  flows:
  - authorizationCode
  scope: console:manage
- description: Check rights
  flows:
  - authorizationCode
  scope: rights:check
slug: rightis-org-scopes
source_filename: rightis-org-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rightis-org-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/rightis-org-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://rightis.org/oauth/authorize\n    tokenUrl: https://rightis.org/api/oauth/token\nscopes:\n- scope: console:manage\n  description: 'Developer console: organisation, apps and keys (OAuth only, never on an API\n    key)'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rightis-org-openapi.json\n- scope: rights:check\n  description: Check rights\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rightis-org-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/rightis-org/scopes/rightis-org-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Identity
- Rights
- Artificial Intelligence
- Registry
- Privacy
token_bound: false
token_urls:
- https://rightis.org/api/oauth/token
---
