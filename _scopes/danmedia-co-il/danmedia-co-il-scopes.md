---
api_specs:
- filename: danmedia-co-il-agency-api-openapi.yml
  format: yaml
  label: Dan Media Agency API
  slug: danmedia-co-il-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-agency-api-openapi.yml
- filename: danmedia-co-il-content-api-openapi.yml
  format: yaml
  label: Dan Media Content API
  slug: danmedia-co-il-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-content-api-openapi.yml
- filename: danmedia-co-il-inquiries-api-openapi.yml
  format: yaml
  label: Dan Media Inquiries API
  slug: danmedia-co-il-inquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-inquiries-api-openapi.yml
- filename: danmedia-co-il-jobs-api-openapi.yml
  format: yaml
  label: Dan Media Jobs API
  slug: danmedia-co-il-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-jobs-api-openapi.yml
- filename: danmedia-co-il-meta-api-openapi.yml
  format: yaml
  label: Dan Media Meta API
  slug: danmedia-co-il-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-meta-api-openapi.yml
- filename: danmedia-co-il-nlweb-api-openapi.yml
  format: yaml
  label: Dan Media NL Web API
  slug: danmedia-co-il-nlweb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/danmedia-co-il/openapi/danmedia-co-il-nlweb-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Dan Media Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Dan Media publishes 1 OAuth 2.0 scope via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dan Media API on a user''s behalf.


  Tokens are issued from https://danmedia.co.il/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dan Media
provider_slug: danmedia-co-il
schemes:
- description: Optional. The API is public; a token only gives the client its own rate limit of 600 requests per 60 seconds. Register at POST https://danmedia.co.il/oauth/register (RFC 7591), then get a token with the client credentials grant.
  flows:
  - flow: clientCredentials
    tokenUrl: https://danmedia.co.il/oauth/token
  name: oauth2
  source: openapi/danmedia-co-il-openapi.json
scope_count: 1
scope_names:
- api
scopes:
- description: Use the Dan Media API with a per-client rate limit.
  flows:
  - clientCredentials
  scope: api
slug: danmedia-co-il-scopes
source_filename: danmedia-co-il-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: derived\nsource: openapi/danmedia-co-il-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/danmedia-co-il-openapi.json\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://danmedia.co.il/oauth/token\n  description: Optional. The API is public; a token only gives the client its own rate limit\n    of 600 requests per 60 seconds. Register at POST https://danmedia.co.il/oauth/register (RFC\n    7591), then get a token with the client credentials grant.\nscopes:\n- scope: api\n  description: Use the Dan Media API with a per-client rate limit.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/danmedia-co-il-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/danmedia-co-il/scopes/danmedia-co-il-scopes.yml
summary_line: 1 scope · clientCredentials
tags:
- Shopify
- E-commerce
- Israel
- Agency
- Select Partner
token_bound: false
token_urls:
- https://danmedia.co.il/oauth/token
---
