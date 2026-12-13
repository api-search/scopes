---
api_specs:
- filename: golinks-openapi-generated.yml
  format: yaml
  label: GoLinks API
  slug: golinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golinks/openapi/_ae-authored/golinks-openapi-generated.yml
authorization_urls:
- https://www.golinks.io/oauth_authorize.php
description: ''
docs: ''
flows:
- clientCredentials
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: GoLinks Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'GoLinks publishes 5 OAuth 2.0 scopes via the clientCredentials and authorizationCode flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the GoLinks API on a user''s behalf.


  Tokens are issued from /oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GoLinks
provider_slug: golinks
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: /oauth/token
  - authorizationUrl: https://www.golinks.io/oauth_authorize.php
    flow: authorizationCode
    tokenUrl: /oauth/token
  name: OAuth_2.0
  source: openapi/golinks-openapi-generated.yml
scope_count: 5
scope_names:
- admin:read
- golinks:read
- golinks:write
- search:read
- users:read
scopes:
- description: ''
  flows:
  - authorizationCode
  - clientCredentials
  scope: admin:read
- description: ''
  flows:
  - authorizationCode
  - clientCredentials
  scope: golinks:read
- description: ''
  flows:
  - authorizationCode
  - clientCredentials
  scope: golinks:write
- description: ''
  flows:
  - authorizationCode
  - clientCredentials
  scope: search:read
- description: ''
  flows:
  - authorizationCode
  - clientCredentials
  scope: users:read
slug: golinks-scopes
source_filename: golinks-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/golinks-openapi-generated.yml\nschemes:\n- name: OAuth_2.0\n  source: openapi/golinks-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: /oauth/token\n  - flow: authorizationCode\n    authorizationUrl: https://www.golinks.io/oauth_authorize.php\n    tokenUrl: /oauth/token\nscopes:\n- scope: admin:read\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/golinks-openapi-generated.yml\n- scope: golinks:read\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/golinks-openapi-generated.yml\n- scope: golinks:write\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/golinks-openapi-generated.yml\n- scope: search:read\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/golinks-openapi-generated.yml\n- scope: users:read\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n\
  \  - openapi/golinks-openapi-generated.yml\n"
source_yaml_url: https://artifacts.apis.io/golinks/scopes/golinks-scopes.yml
summary_line: 5 scopes · clientCredentials/authorizationCode
tags:
- Company
- URL Shorteners
- Knowledge Management
- Enterprise
- Artificial Intelligence
token_bound: false
token_urls:
- /oauth/token
---
