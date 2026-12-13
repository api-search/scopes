---
api_specs:
- filename: propertypixel-app-account-api-openapi.yml
  format: yaml
  label: PropertyPixel Account API
  slug: propertypixel-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-account-api-openapi.yml
- filename: propertypixel-app-downloads-api-openapi.yml
  format: yaml
  label: PropertyPixel Downloads API
  slug: propertypixel-app-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-downloads-api-openapi.yml
- filename: propertypixel-app-edit-options-api-openapi.yml
  format: yaml
  label: PropertyPixel Edit options API
  slug: propertypixel-app-edit-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-edit-options-api-openapi.yml
- filename: propertypixel-app-editing-api-openapi.yml
  format: yaml
  label: PropertyPixel Editing API
  slug: propertypixel-app-editing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-editing-api-openapi.yml
- filename: propertypixel-app-jobs-api-openapi.yml
  format: yaml
  label: PropertyPixel Jobs API
  slug: propertypixel-app-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-jobs-api-openapi.yml
- filename: propertypixel-app-listing-videos-api-openapi.yml
  format: yaml
  label: PropertyPixel Listing videos API
  slug: propertypixel-app-listing-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-listing-videos-api-openapi.yml
- filename: propertypixel-app-photos-api-openapi.yml
  format: yaml
  label: PropertyPixel Photos API
  slug: propertypixel-app-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-photos-api-openapi.yml
- filename: propertypixel-app-projects-api-openapi.yml
  format: yaml
  label: PropertyPixel Projects API
  slug: propertypixel-app-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-projects-api-openapi.yml
- filename: propertypixel-app-quotes-api-openapi.yml
  format: yaml
  label: PropertyPixel Quotes API
  slug: propertypixel-app-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-quotes-api-openapi.yml
- filename: propertypixel-app-recommendations-api-openapi.yml
  format: yaml
  label: PropertyPixel Recommendations API
  slug: propertypixel-app-recommendations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-recommendations-api-openapi.yml
- filename: propertypixel-app-uploads-api-openapi.yml
  format: yaml
  label: PropertyPixel Uploads API
  slug: propertypixel-app-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertypixel-app/openapi/propertypixel-app-uploads-api-openapi.yml
authorization_urls:
- https://llflgtovnkrsjqydycyu.supabase.co/auth/v1/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: PropertyPixel Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'PropertyPixel uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://llflgtovnkrsjqydycyu.supabase.co/auth/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PropertyPixel
provider_slug: propertypixel-app
schemes:
- description: OAuth 2.1 with PKCE, for apps acting for a user. The user picks a workspace and access level on the consent screen.
  flows:
  - authorizationUrl: https://llflgtovnkrsjqydycyu.supabase.co/auth/v1/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://llflgtovnkrsjqydycyu.supabase.co/auth/v1/oauth/token
  name: oauth2
  source: openapi/propertypixel-app-openapi.json
scope_count: 0
scope_names: []
scopes: []
slug: propertypixel-app-scopes
source_filename: propertypixel-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: none\nsource: openapi/propertypixel-app-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/propertypixel-app-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://llflgtovnkrsjqydycyu.supabase.co/auth/v1/oauth/authorize\n    tokenUrl: https://llflgtovnkrsjqydycyu.supabase.co/auth/v1/oauth/token\n  description: OAuth 2.1 with PKCE, for apps acting for a user. The user picks a workspace and\n    access level on the consent screen.\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/propertypixel-app/scopes/propertypixel-app-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Real Estate
- Artificial Intelligence
- Photo Editing
- Virtual Staging
- Marketing
token_bound: false
token_urls:
- https://llflgtovnkrsjqydycyu.supabase.co/auth/v1/oauth/token
---
