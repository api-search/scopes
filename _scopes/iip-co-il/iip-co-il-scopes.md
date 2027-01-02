---
api_specs:
- filename: iip-co-il-company-api-openapi.yml
  format: yaml
  label: Aqua Flow Company API
  slug: iip-co-il-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-company-api-openapi.yml
- filename: iip-co-il-contact-requests-api-openapi.yml
  format: yaml
  label: Aqua Flow Contact Requests API
  slug: iip-co-il-contact-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-contact-requests-api-openapi.yml
- filename: iip-co-il-search-api-openapi.yml
  format: yaml
  label: Aqua Flow Search API
  slug: iip-co-il-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-search-api-openapi.yml
- filename: iip-co-il-services-api-openapi.yml
  format: yaml
  label: Aqua Flow Services API
  slug: iip-co-il-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iip-co-il/openapi/iip-co-il-services-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Aqua Flow Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Aqua Flow publishes 2 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Aqua Flow API on a user''s behalf.


  Tokens are issued from https://iip.co.il/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Aqua Flow
provider_slug: iip-co-il
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://iip.co.il/oauth/token
  name: oauth2
  source: openapi/iip-co-il-openapi.json
scope_count: 2
scope_names:
- company.read
- leads.write
scopes:
- description: Read company facts, services and site search
  flows:
  - clientCredentials
  scope: company.read
- description: Send a contact request on behalf of a person who agreed to share their details
  flows:
  - clientCredentials
  scope: leads.write
slug: iip-co-il-scopes
source_filename: iip-co-il-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: derived\nsource: openapi/iip-co-il-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/iip-co-il-openapi.json\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://iip.co.il/oauth/token\nscopes:\n- scope: company.read\n  description: Read company facts, services and site search\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/iip-co-il-openapi.json\n- scope: leads.write\n  description: Send a contact request on behalf of a person who agreed to share their details\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/iip-co-il-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/iip-co-il/scopes/iip-co-il-scopes.yml
summary_line: 2 scopes · clientCredentials
tags:
- Company
- Water
- Filtration
- UV
- Israeli
token_bound: false
token_urls:
- https://iip.co.il/oauth/token
---
