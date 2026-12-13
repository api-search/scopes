---
api_specs:
- filename: prizmad-com-avatars-api-openapi.yml
  format: yaml
  label: Prizmad Avatars API
  slug: prizmad-com-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-avatars-api-openapi.yml
- filename: prizmad-com-templates-api-openapi.yml
  format: yaml
  label: Prizmad Templates API
  slug: prizmad-com-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-templates-api-openapi.yml
- filename: prizmad-com-upload-api-openapi.yml
  format: yaml
  label: Prizmad Upload API
  slug: prizmad-com-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-upload-api-openapi.yml
- filename: prizmad-com-videos-api-openapi.yml
  format: yaml
  label: Prizmad Videos API
  slug: prizmad-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prizmad-com/openapi/prizmad-com-videos-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Prizmad Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Prizmad publishes 2 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Prizmad API on a user''s behalf.


  Tokens are issued from https://prizmad.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Prizmad
provider_slug: prizmad-com
schemes:
- description: OAuth 2.0 client_credentials flow. Use your API key as client_secret.
  flows:
  - flow: clientCredentials
    tokenUrl: https://prizmad.com/oauth/token
  name: oauth2
  source: openapi/prizmad-com-openapi.json
scope_count: 2
scope_names:
- videos:read
- videos:write
scopes:
- description: Read video status and download
  flows:
  - clientCredentials
  scope: videos:read
- description: Create videos and upload images
  flows:
  - clientCredentials
  scope: videos:write
slug: prizmad-com-scopes
source_filename: prizmad-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/prizmad-com-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/prizmad-com-openapi.json\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://prizmad.com/oauth/token\n  description: OAuth 2.0 client_credentials flow. Use your API key as client_secret.\nscopes:\n- scope: videos:read\n  description: Read video status and download\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/prizmad-com-openapi.json\n- scope: videos:write\n  description: Create videos and upload images\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/prizmad-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/prizmad-com/scopes/prizmad-com-scopes.yml
summary_line: 2 scopes · clientCredentials
tags:
- Artificial Intelligence
- Video Ads
- E-Commerce
- Marketing
- Automation
token_bound: false
token_urls:
- https://prizmad.com/oauth/token
---
