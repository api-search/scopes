---
api_specs:
- filename: anywhere-calendar-api-openapi.yml
  format: yaml
  label: Anywhere Calendar API
  slug: anywhere-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-calendar-api-openapi.yml
- filename: anywhere-chats-api-openapi.yml
  format: yaml
  label: Anywhere Chats API
  slug: anywhere-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-chats-api-openapi.yml
- filename: anywhere-friends-api-openapi.yml
  format: yaml
  label: Anywhere Friends API
  slug: anywhere-friends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-friends-api-openapi.yml
- filename: anywhere-history-api-openapi.yml
  format: yaml
  label: Anywhere History API
  slug: anywhere-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-history-api-openapi.yml
- filename: anywhere-location-api-openapi.yml
  format: yaml
  label: Anywhere Location API
  slug: anywhere-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-location-api-openapi.yml
- filename: anywhere-map-api-openapi.yml
  format: yaml
  label: Anywhere Map API
  slug: anywhere-map-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-map-api-openapi.yml
- filename: anywhere-person-api-openapi.yml
  format: yaml
  label: Anywhere Person API
  slug: anywhere-person-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-person-api-openapi.yml
- filename: anywhere-places-api-openapi.yml
  format: yaml
  label: Anywhere Places API
  slug: anywhere-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-places-api-openapi.yml
- filename: anywhere-tags-api-openapi.yml
  format: yaml
  label: Anywhere Tags API
  slug: anywhere-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-tags-api-openapi.yml
- filename: anywhere-watches-api-openapi.yml
  format: yaml
  label: Anywhere Watches API
  slug: anywhere-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/anywhere/openapi/anywhere-watches-api-openapi.yml
authorization_urls: []
description: ''
docs: https://github.com/fenn-chat/anywhere-api#getting-a-token
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Anywhere Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares only the personalToken bearer scheme; the oauth2 scope is published in the well-known metadata.
oauth_evidence: true
overview: 'Anywhere publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Anywhere API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Anywhere
provider_slug: anywhere
schemes: []
scope_count: 1
scope_names:
- anywhere
scopes:
- description: The single scope (scopes_supported in the authorization-server and protected-resource metadata). "All capabilities share one scope" — a token opens the person's whole map, history, location, calendar, friends' shared data and chats.
  flows: []
  scope: anywhere
slug: anywhere-scopes
source_filename: anywhere-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://anywhere.place/.well-known/oauth-authorization-server\ndocs: https://github.com/fenn-chat/anywhere-api#getting-a-token\nscopes:\n- name: anywhere\n  description: The single scope (scopes_supported in the authorization-server and protected-resource metadata). \"All capabilities share one scope\" — a token opens the person's whole map, history, location, calendar, friends' shared data and chats.\n  sources:\n  - https://anywhere.place/.well-known/oauth-authorization-server\n  - https://anywhere.place/.well-known/oauth-protected-resource\n  - https://github.com/fenn-chat/anywhere-api#getting-a-token\nnote: The OpenAPI declares only the personalToken bearer scheme; the oauth2 scope is published in the well-known metadata.\n"
source_yaml_url: https://artifacts.apis.io/anywhere/scopes/anywhere-scopes.yml
summary_line: 1 scope
tags:
- Company
- Maps
- Location Sharing
- AI Agents
- Consumer App
- Social
- Y Combinator
token_bound: false
token_urls: []
---
