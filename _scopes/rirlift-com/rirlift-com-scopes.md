---
api_specs:
- filename: rirlift-com-exercises-api-openapi.yml
  format: yaml
  label: RIRLift Exercises API
  slug: rirlift-com-exercises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-exercises-api-openapi.yml
- filename: rirlift-com-program-drafts-api-openapi.yml
  format: yaml
  label: RIRLift Program Drafts API
  slug: rirlift-com-program-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-program-drafts-api-openapi.yml
- filename: rirlift-com-program-format-api-openapi.yml
  format: yaml
  label: RIRLift Program Format API
  slug: rirlift-com-program-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-program-format-api-openapi.yml
- filename: rirlift-com-rir-accuracy-api-openapi.yml
  format: yaml
  label: RIRLift Rir Accuracy API
  slug: rirlift-com-rir-accuracy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-rir-accuracy-api-openapi.yml
- filename: rirlift-com-training-api-openapi.yml
  format: yaml
  label: RIRLift Training API
  slug: rirlift-com-training-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-training-api-openapi.yml
- filename: rirlift-com-volume-recovery-api-openapi.yml
  format: yaml
  label: RIRLift Volume Recovery API
  slug: rirlift-com-volume-recovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-volume-recovery-api-openapi.yml
- filename: rirlift-com-workouts-api-openapi.yml
  format: yaml
  label: RIRLift Workouts API
  slug: rirlift-com-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rirlift-com/openapi/rirlift-com-workouts-api-openapi.yml
authorization_urls:
- https://mcp.rirlift.com/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: RIRLift Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'RIRLift publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the RIRLift API on a user''s behalf.


  Tokens are issued from https://mcp.rirlift.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: RIRLift
provider_slug: rirlift-com
schemes:
- flows:
  - authorizationUrl: https://mcp.rirlift.com/authorize
    flow: authorizationCode
    tokenUrl: https://mcp.rirlift.com/token
  name: rirliftOAuth
  source: openapi/rirlift-com-openapi.json
scope_count: 2
scope_names:
- rirlift.read
- rirlift.write
scopes:
- description: Read the lifter's consented RIRLift training snapshot
  flows:
  - authorizationCode
  scope: rirlift.read
- description: Stage program drafts for the lifter to review in RIRLift
  flows:
  - authorizationCode
  scope: rirlift.write
slug: rirlift-com-scopes
source_filename: rirlift-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rirlift-com-openapi.json\nschemes:\n- name: rirliftOAuth\n  source: openapi/rirlift-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.rirlift.com/authorize\n    tokenUrl: https://mcp.rirlift.com/token\nscopes:\n- scope: rirlift.read\n  description: Read the lifter's consented RIRLift training snapshot\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rirlift-com-openapi.json\n- scope: rirlift.write\n  description: Stage program drafts for the lifter to review in RIRLift\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/rirlift-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/rirlift-com/scopes/rirlift-com-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Workout Tracker
- Weightlifting
token_bound: false
token_urls:
- https://mcp.rirlift.com/token
---
