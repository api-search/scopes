---
api_specs:
- filename: webability-io-forms-api-openapi.yml
  format: yaml
  label: WebAbility Forms API
  slug: webability-io-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webability-io/openapi/webability-io-forms-api-openapi.yml
- filename: webability-io-scans-api-openapi.yml
  format: yaml
  label: WebAbility Scans API
  slug: webability-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webability-io/openapi/webability-io-scans-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: WebAbility Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'WebAbility publishes 4 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the WebAbility API on a user''s behalf.


  Tokens are issued from https://api.webability.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: WebAbility
provider_slug: webability-io
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://api.webability.io/oauth/token
  name: webabilityToken
  source: openapi/webability-io-openapi.json
scope_count: 4
scope_names:
- audits:write
- fixes:write
- scans:read
- sites:read
scopes:
- description: Start and retrieve paid expert audits.
  flows:
  - clientCredentials
  scope: audits:write
- description: Apply accessibility fixes to sites you own.
  flows:
  - clientCredentials
  scope: fixes:write
- description: Run a WCAG scan against a URL and read the results.
  flows:
  - clientCredentials
  scope: scans:read
- description: Read site and account accessibility state.
  flows:
  - clientCredentials
  scope: sites:read
slug: webability-io-scopes
source_filename: webability-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/webability-io-openapi.json\nschemes:\n- name: webabilityToken\n  source: openapi/webability-io-openapi.json\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.webability.io/oauth/token\nscopes:\n- scope: audits:write\n  description: Start and retrieve paid expert audits.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/webability-io-openapi.json\n- scope: fixes:write\n  description: Apply accessibility fixes to sites you own.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/webability-io-openapi.json\n- scope: scans:read\n  description: Run a WCAG scan against a URL and read the results.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/webability-io-openapi.json\n- scope: sites:read\n  description: Read site and account accessibility state.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/webability-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/webability-io/scopes/webability-io-scopes.yml
summary_line: 4 scopes · clientCredentials
tags:
- Company
- Accessibility
- Artificial Intelligence
- Compliance
- Software-as-a-Service
token_bound: false
token_urls:
- https://api.webability.io/oauth/token
---
