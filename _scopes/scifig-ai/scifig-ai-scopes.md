---
api_specs:
- filename: scifig-ai-capabilities-api-openapi.yml
  format: yaml
  label: SciFig Capabilities API
  slug: scifig-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-capabilities-api-openapi.yml
- filename: scifig-ai-charts-api-openapi.yml
  format: yaml
  label: SciFig Charts API
  slug: scifig-ai-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-charts-api-openapi.yml
- filename: scifig-ai-credits-api-openapi.yml
  format: yaml
  label: SciFig Credits API
  slug: scifig-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-credits-api-openapi.yml
- filename: scifig-ai-files-api-openapi.yml
  format: yaml
  label: SciFig Files API
  slug: scifig-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-files-api-openapi.yml
- filename: scifig-ai-flowcharts-api-openapi.yml
  format: yaml
  label: SciFig Flowcharts API
  slug: scifig-ai-flowcharts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-flowcharts-api-openapi.yml
- filename: scifig-ai-images-api-openapi.yml
  format: yaml
  label: SciFig Images API
  slug: scifig-ai-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-images-api-openapi.yml
- filename: scifig-ai-jobs-api-openapi.yml
  format: yaml
  label: SciFig Jobs API
  slug: scifig-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-jobs-api-openapi.yml
- filename: scifig-ai-openapi-json-api-openapi.yml
  format: yaml
  label: SciFig Openapi.json API
  slug: scifig-ai-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-openapi-json-api-openapi.yml
- filename: scifig-ai-openapi-yaml-api-openapi.yml
  format: yaml
  label: SciFig Openapi.yaml API
  slug: scifig-ai-openapi-yaml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-openapi-yaml-api-openapi.yml
- filename: scifig-ai-pricing-api-openapi.yml
  format: yaml
  label: SciFig Pricing API
  slug: scifig-ai-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scifig-ai/openapi/scifig-ai-pricing-api-openapi.yml
authorization_urls:
- https://scifig.ai/api/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: SciFig Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SciFig publishes 8 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the SciFig API on a user''s behalf.


  Tokens are issued from https://scifig.ai/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SciFig
provider_slug: scifig-ai
schemes:
- flows:
  - authorizationUrl: https://scifig.ai/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://scifig.ai/api/auth/oauth2/token
  name: oauth
  source: openapi/scifig-ai-openapi.json
scope_count: 8
scope_names:
- charts:generate
- credits:read
- files:write
- flowcharts:generate
- images:convert
- images:edit
- images:generate
- jobs:read
scopes:
- description: charts:generate
  flows:
  - authorizationCode
  scope: charts:generate
- description: credits:read
  flows:
  - authorizationCode
  scope: credits:read
- description: files:write
  flows:
  - authorizationCode
  scope: files:write
- description: flowcharts:generate
  flows:
  - authorizationCode
  scope: flowcharts:generate
- description: images:convert
  flows:
  - authorizationCode
  scope: images:convert
- description: images:edit
  flows:
  - authorizationCode
  scope: images:edit
- description: images:generate
  flows:
  - authorizationCode
  scope: images:generate
- description: jobs:read
  flows:
  - authorizationCode
  scope: jobs:read
slug: scifig-ai-scopes
source_filename: scifig-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/scifig-ai-openapi.json\nschemes:\n- name: oauth\n  source: openapi/scifig-ai-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://scifig.ai/api/auth/oauth2/authorize\n    tokenUrl: https://scifig.ai/api/auth/oauth2/token\nscopes:\n- scope: charts:generate\n  description: charts:generate\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/scifig-ai-openapi.json\n- scope: credits:read\n  description: credits:read\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/scifig-ai-openapi.json\n- scope: files:write\n  description: files:write\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/scifig-ai-openapi.json\n- scope: flowcharts:generate\n  description: flowcharts:generate\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/scifig-ai-openapi.json\n- scope: images:convert\n  description: images:convert\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/scifig-ai-openapi.json\n\
  - scope: images:edit\n  description: images:edit\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/scifig-ai-openapi.json\n- scope: images:generate\n  description: images:generate\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/scifig-ai-openapi.json\n- scope: jobs:read\n  description: jobs:read\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/scifig-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/scifig-ai/scopes/scifig-ai-scopes.yml
summary_line: 8 scopes · authorizationCode
tags:
- Artificial Intelligence
- Scientific Figures
- Image Generation
- Software-as-a-Service
- Company
token_bound: false
token_urls:
- https://scifig.ai/api/auth/oauth2/token
---
