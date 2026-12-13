---
api_specs:
- filename: thommidhi-com-briefs-api-openapi.yml
  format: yaml
  label: Thommidhi Briefs API
  slug: thommidhi-com-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-briefs-api-openapi.yml
- filename: thommidhi-com-deals-api-openapi.yml
  format: yaml
  label: Thommidhi Deals API
  slug: thommidhi-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-deals-api-openapi.yml
- filename: thommidhi-com-offers-api-openapi.yml
  format: yaml
  label: Thommidhi Offers API
  slug: thommidhi-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-offers-api-openapi.yml
- filename: thommidhi-com-plans-api-openapi.yml
  format: yaml
  label: Thommidhi Plans API
  slug: thommidhi-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-plans-api-openapi.yml
- filename: thommidhi-com-profile-api-openapi.yml
  format: yaml
  label: Thommidhi Profile API
  slug: thommidhi-com-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-profile-api-openapi.yml
- filename: thommidhi-com-terms-api-openapi.yml
  format: yaml
  label: Thommidhi Terms API
  slug: thommidhi-com-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thommidhi-com/openapi/thommidhi-com-terms-api-openapi.yml
authorization_urls:
- https://thommidhi.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Thommidhi Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Thommidhi publishes 6 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Thommidhi API on a user''s behalf.


  Tokens are issued from https://thommidhi.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Thommidhi
provider_slug: thommidhi-com
schemes:
- description: PKCE (S256) required. Access tokens last 60 minutes; refresh tokens rotate.
  flows:
  - authorizationUrl: https://thommidhi.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://thommidhi.com/oauth/token
  name: oauth
  source: openapi/thommidhi-com-openapi.json
scope_count: 6
scope_names:
- briefs:read
- deals:read
- deals:write
- profile:read
- terms:read
- terms:write
scopes:
- description: Paid briefs open to you
  flows:
  - authorizationCode
  scope: briefs:read
- description: Your deals and plans
  flows:
  - authorizationCode
  scope: deals:read
- description: Save deals and plans
  flows:
  - authorizationCode
  scope: deals:write
- description: Your creator profile
  flows:
  - authorizationCode
  scope: profile:read
- description: Your terms for brand work
  flows:
  - authorizationCode
  scope: terms:read
- description: Update your terms
  flows:
  - authorizationCode
  scope: terms:write
slug: thommidhi-com-scopes
source_filename: thommidhi-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/thommidhi-com-openapi.json\nschemes:\n- name: oauth\n  source: openapi/thommidhi-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://thommidhi.com/oauth/authorize\n    tokenUrl: https://thommidhi.com/oauth/token\n  description: PKCE (S256) required. Access tokens last 60 minutes; refresh tokens rotate.\nscopes:\n- scope: briefs:read\n  description: Paid briefs open to you\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/thommidhi-com-openapi.json\n- scope: deals:read\n  description: Your deals and plans\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/thommidhi-com-openapi.json\n- scope: deals:write\n  description: Save deals and plans\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/thommidhi-com-openapi.json\n- scope: profile:read\n  description: Your creator profile\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/thommidhi-com-openapi.json\n-\
  \ scope: terms:read\n  description: Your terms for brand work\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/thommidhi-com-openapi.json\n- scope: terms:write\n  description: Update your terms\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/thommidhi-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/thommidhi-com/scopes/thommidhi-com-scopes.yml
summary_line: 6 scopes · authorizationCode
tags:
- Creator Marketing
- Influencer Discovery
- Indian Languages
- Brand Engagement
- Free for Brands
token_bound: false
token_urls:
- https://thommidhi.com/oauth/token
---
