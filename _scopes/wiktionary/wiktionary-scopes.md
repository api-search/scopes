---
api_specs:
- filename: wiktionary-definition-api-openapi.yml
  format: yaml
  label: Wiktionary Definition API
  slug: wiktionary-definition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-definition-api-openapi.yml
- filename: wiktionary-expandtemplates-api-openapi.yml
  format: yaml
  label: Wiktionary ExpandTemplates API
  slug: wiktionary-expandtemplates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-expandtemplates-api-openapi.yml
- filename: wiktionary-file-api-openapi.yml
  format: yaml
  label: Wiktionary File API
  slug: wiktionary-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-file-api-openapi.yml
- filename: wiktionary-history-api-openapi.yml
  format: yaml
  label: Wiktionary History API
  slug: wiktionary-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-history-api-openapi.yml
- filename: wiktionary-page-api-openapi.yml
  format: yaml
  label: Wiktionary Page API
  slug: wiktionary-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-page-api-openapi.yml
- filename: wiktionary-parse-api-openapi.yml
  format: yaml
  label: Wiktionary Parse API
  slug: wiktionary-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-parse-api-openapi.yml
- filename: wiktionary-query-api-openapi.yml
  format: yaml
  label: Wiktionary Query API
  slug: wiktionary-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-query-api-openapi.yml
- filename: wiktionary-search-api-openapi.yml
  format: yaml
  label: Wiktionary Search API
  slug: wiktionary-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-search-api-openapi.yml
- filename: wiktionary-transform-api-openapi.yml
  format: yaml
  label: Wiktionary Transform API
  slug: wiktionary-transform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-transform-api-openapi.yml
- filename: wiktionary-citation-api-openapi.yml
  format: yaml
  label: Wiktionary Citation API
  slug: wiktionary-citation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-citation-api-openapi.yml
- filename: wiktionary-math-api-openapi.yml
  format: yaml
  label: Wiktionary Math API
  slug: wiktionary-math-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-math-api-openapi.yml
- filename: wiktionary-mobile-api-openapi.yml
  format: yaml
  label: Wiktionary Mobile API
  slug: wiktionary-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-mobile-api-openapi.yml
- filename: wiktionary-offline-api-openapi.yml
  format: yaml
  label: Wiktionary Offline API
  slug: wiktionary-offline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-offline-api-openapi.yml
- filename: wiktionary-reading-lists-api-openapi.yml
  format: yaml
  label: Wiktionary Reading lists API
  slug: wiktionary-reading-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-reading-lists-api-openapi.yml
- filename: wiktionary-transforms-api-openapi.yml
  format: yaml
  label: Wiktionary Transforms API
  slug: wiktionary-transforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-transforms-api-openapi.yml
- filename: wiktionary-open-search-api-openapi.yml
  format: yaml
  label: Wiktionary Open Search API
  slug: wiktionary-open-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-open-search-api-openapi.yml
- filename: wiktionary-page-content-api-openapi.yml
  format: yaml
  label: Wiktionary Page Content API
  slug: wiktionary-page-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wiktionary/openapi/wiktionary-page-content-api-openapi.yml
authorization_urls:
- https://meta.wikimedia.org/w/rest.php/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Wiktionary Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Wiktionary publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Wiktionary API on a user''s behalf.


  Tokens are issued from https://meta.wikimedia.org/w/rest.php/oauth2/access_token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Wiktionary
provider_slug: wiktionary
schemes:
- description: OAuth 2.0 access tokens issued via api.wikimedia.org.
  flows:
  - authorizationUrl: https://meta.wikimedia.org/w/rest.php/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://meta.wikimedia.org/w/rest.php/oauth2/access_token
  name: oauth2
  source: openapi/wiktionary-core-rest-api-openapi-original.yml
- description: OAuth 2.0 access tokens issued via api.wikimedia.org.
  flows:
  - authorizationUrl: https://meta.wikimedia.org/w/rest.php/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://meta.wikimedia.org/w/rest.php/oauth2/access_token
  name: oauth2
  source: openapi/wiktionary-mediawiki-action-api-openapi-original.yml
scope_count: 3
scope_names:
- basic
- createeditmovepage
- highvolume
scopes:
- description: Basic read access to user identity
  flows:
  - authorizationCode
  scope: basic
- description: Create, edit, and move pages
  flows:
  - authorizationCode
  scope: createeditmovepage
- description: Higher rate limits for bot use
  flows:
  - authorizationCode
  scope: highvolume
slug: wiktionary-scopes
source_filename: wiktionary-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/wiktionary-core-rest-api-openapi-original.yml, openapi/wiktionary-mediawiki-action-api-openapi-original.yml\nschemes:\n- name: oauth2\n  source: openapi/wiktionary-core-rest-api-openapi-original.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://meta.wikimedia.org/w/rest.php/oauth2/authorize\n    tokenUrl: https://meta.wikimedia.org/w/rest.php/oauth2/access_token\n  description: OAuth 2.0 access tokens issued via api.wikimedia.org.\n- name: oauth2\n  source: openapi/wiktionary-mediawiki-action-api-openapi-original.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://meta.wikimedia.org/w/rest.php/oauth2/authorize\n    tokenUrl: https://meta.wikimedia.org/w/rest.php/oauth2/access_token\n  description: OAuth 2.0 access tokens issued via api.wikimedia.org.\nscopes:\n- scope: basic\n  description: Basic read access to user identity\n  flows:\n  - authorizationCode\n  sources:\n\
  \  - openapi/wiktionary-core-rest-api-openapi-original.yml\n  - openapi/wiktionary-mediawiki-action-api-openapi-original.yml\n- scope: createeditmovepage\n  description: Create, edit, and move pages\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/wiktionary-mediawiki-action-api-openapi-original.yml\n- scope: highvolume\n  description: Higher rate limits for bot use\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/wiktionary-mediawiki-action-api-openapi-original.yml\n"
source_yaml_url: https://artifacts.apis.io/wiktionary/scopes/wiktionary-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Dictionaries
- Open Source
- Wikimedia
- Media Wiki
- Linguistics
- Open Data
- Public APIs
token_bound: false
token_urls:
- https://meta.wikimedia.org/w/rest.php/oauth2/access_token
---
