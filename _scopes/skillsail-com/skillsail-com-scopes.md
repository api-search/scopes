---
api_specs:
- filename: skillsail-com-health-api-openapi.yml
  format: yaml
  label: Skillsail Health API
  slug: skillsail-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsail-com/openapi/skillsail-com-health-api-openapi.yml
- filename: skillsail-com-mcp-api-openapi.yml
  format: yaml
  label: Skillsail MCP API
  slug: skillsail-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsail-com/openapi/skillsail-com-mcp-api-openapi.yml
- filename: skillsail-com-openapi-json-api-openapi.yml
  format: yaml
  label: Skillsail Openapi.json API
  slug: skillsail-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsail-com/openapi/skillsail-com-openapi-json-api-openapi.yml
- filename: skillsail-com-well-known-api-openapi.yml
  format: yaml
  label: Skillsail .well Known API
  slug: skillsail-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsail-com/openapi/skillsail-com-well-known-api-openapi.yml
authorization_urls:
- https://rich-lyric-91.authkit.app/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Skillsail Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Skillsail publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Skillsail API on a user''s behalf.


  Tokens are issued from https://rich-lyric-91.authkit.app/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Skillsail
provider_slug: skillsail-com
schemes:
- flows:
  - authorizationUrl: https://rich-lyric-91.authkit.app/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://rich-lyric-91.authkit.app/oauth2/token
  name: skillsailOAuth
  source: openapi/skillsail-com-openapi.yml
scope_count: 4
scope_names:
- email
- offline_access
- openid
- profile
scopes:
- description: Access the authorized user's email address.
  flows:
  - authorizationCode
  scope: email
- description: Refresh access when permitted by the user.
  flows:
  - authorizationCode
  scope: offline_access
- description: Authenticate the authorized user.
  flows:
  - authorizationCode
  scope: openid
- description: Access the authorized user's profile.
  flows:
  - authorizationCode
  scope: profile
slug: skillsail-com-scopes
source_filename: skillsail-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: derived\nsource: openapi/skillsail-com-openapi.yml\nschemes:\n- name: skillsailOAuth\n  source: openapi/skillsail-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://rich-lyric-91.authkit.app/oauth2/authorize\n    tokenUrl: https://rich-lyric-91.authkit.app/oauth2/token\nscopes:\n- scope: email\n  description: Access the authorized user's email address.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/skillsail-com-openapi.yml\n- scope: offline_access\n  description: Refresh access when permitted by the user.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/skillsail-com-openapi.yml\n- scope: openid\n  description: Authenticate the authorized user.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/skillsail-com-openapi.yml\n- scope: profile\n  description: Access the authorized user's profile.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/skillsail-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/skillsail-com/scopes/skillsail-com-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- E-Learning
- Artificial Intelligence
- Course Authoring
- SCORM
- Localization
- Translation
- MCP
token_bound: false
token_urls:
- https://rich-lyric-91.authkit.app/oauth2/token
---
