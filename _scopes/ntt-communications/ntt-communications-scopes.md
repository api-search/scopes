---
api_specs:
- filename: ntt-communications-openapi-generated.yml
  format: yaml
  label: NTT Communications API
  slug: ntt-communications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ntt-communications/openapi/_ae-authored/ntt-communications-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: NTT Communications Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'NTT Communications publishes 2 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the NTT Communications API on a user''s behalf.


  Tokens are issued from https://api.ntt.com/v1/oauth/accesstokens.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: NTT Communications
provider_slug: ntt-communications
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://api.ntt.com/v1/oauth/accesstokens
  name: OAuth2
  source: openapi/ntt-communications-openapi-generated.yml
scope_count: 2
scope_names:
- READ
- WRITE
scopes:
- description: ''
  flows:
  - clientCredentials
  scope: READ
- description: ''
  flows:
  - clientCredentials
  scope: WRITE
slug: ntt-communications-scopes
source_filename: ntt-communications-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: derived\nsource: openapi/ntt-communications-openapi-generated.yml\nschemes:\n- name: OAuth2\n  source: openapi/ntt-communications-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.ntt.com/v1/oauth/accesstokens\nscopes:\n- scope: READ\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/ntt-communications-openapi-generated.yml\n- scope: WRITE\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/ntt-communications-openapi-generated.yml\n"
source_yaml_url: https://artifacts.apis.io/ntt-communications/scopes/ntt-communications-scopes.yml
summary_line: 2 scopes · clientCredentials
tags:
- Company
- Telecommunications
- Cloud
- Data Center
- Security
- Enterprise
token_bound: false
token_urls:
- https://api.ntt.com/v1/oauth/accesstokens
---
