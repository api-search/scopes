---
api_specs:
- filename: halmos-labs-catalogue-api-openapi.yml
  format: yaml
  label: Halmos Labs Catalogue API
  slug: halmos-labs-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-catalogue-api-openapi.yml
- filename: halmos-labs-companies-api-openapi.yml
  format: yaml
  label: Halmos Labs Companies API
  slug: halmos-labs-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-companies-api-openapi.yml
- filename: halmos-labs-facilities-api-openapi.yml
  format: yaml
  label: Halmos Labs Facilities API
  slug: halmos-labs-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-facilities-api-openapi.yml
- filename: halmos-labs-requests-api-openapi.yml
  format: yaml
  label: Halmos Labs Requests API
  slug: halmos-labs-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-requests-api-openapi.yml
- filename: halmos-labs-vocabulary-api-openapi.yml
  format: yaml
  label: Halmos Labs Vocabulary API
  slug: halmos-labs-vocabulary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-vocabulary-api-openapi.yml
authorization_urls: []
description: ''
docs: https://physicalvalidation.com/docs/cli
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Halmos Labs Scopes
name_suffix: OAuth Scopes
note: No OAuth scopes are declared in the OpenAPI. The docs describe two API-key permission levels; a key lacking the needed level gets 403 INSUFFICIENT_SCOPE. Names below are the docs wording, not machine scope strings.
oauth_evidence: true
overview: 'Halmos Labs publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Halmos Labs API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Halmos Labs
provider_slug: halmos-labs
schemes: []
scope_count: 2
scope_names:
- read-only
- read/write
scopes:
- description: Read-only keys allow reads and request preparation.
  flows: []
  scope: read-only
- description: Read/write keys also allow saving, deleting, uploading and submitting.
  flows: []
  scope: read/write
slug: halmos-labs-scopes
source_filename: halmos-labs-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://physicalvalidation.com/docs/cli\ndocs: https://physicalvalidation.com/docs/cli\nnote: No OAuth scopes are declared in the OpenAPI. The docs describe two API-key permission levels; a\n  key lacking the needed level gets 403 INSUFFICIENT_SCOPE. Names below are the docs wording, not machine\n  scope strings.\nscopes:\n- name: read-only\n  description: Read-only keys allow reads and request preparation.\n- name: read/write\n  description: Read/write keys also allow saving, deleting, uploading and submitting.\n"
source_yaml_url: https://artifacts.apis.io/halmos-labs/scopes/halmos-labs-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Drug Development
- Life Sciences
- Laboratory Automation
- AI Agents
- Biotechnology
- Scientific Research
- MCP
token_bound: false
token_urls: []
---
