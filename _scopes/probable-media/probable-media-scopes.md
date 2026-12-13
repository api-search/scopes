---
api_specs:
- filename: probable-media-agent-signups-api-openapi.yml
  format: yaml
  label: Probable Agent Signups API
  slug: probable-media-agent-signups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-agent-signups-api-openapi.yml
- filename: probable-media-auth-api-openapi.yml
  format: yaml
  label: Probable Auth API
  slug: probable-media-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-auth-api-openapi.yml
- filename: probable-media-base-rates-api-openapi.yml
  format: yaml
  label: Probable Base Rates API
  slug: probable-media-base-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-base-rates-api-openapi.yml
- filename: probable-media-brief-api-openapi.yml
  format: yaml
  label: Probable Brief API
  slug: probable-media-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-brief-api-openapi.yml
- filename: probable-media-bundle-api-openapi.yml
  format: yaml
  label: Probable Bundle API
  slug: probable-media-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-bundle-api-openapi.yml
- filename: probable-media-cards-api-openapi.yml
  format: yaml
  label: Probable Cards API
  slug: probable-media-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-cards-api-openapi.yml
- filename: probable-media-context-api-openapi.yml
  format: yaml
  label: Probable Context API
  slug: probable-media-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-context-api-openapi.yml
- filename: probable-media-discovery-api-openapi.yml
  format: yaml
  label: Probable Discovery API
  slug: probable-media-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-discovery-api-openapi.yml
- filename: probable-media-edition-api-openapi.yml
  format: yaml
  label: Probable Edition API
  slug: probable-media-edition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-edition-api-openapi.yml
- filename: probable-media-editions-api-openapi.yml
  format: yaml
  label: Probable Editions API
  slug: probable-media-editions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-editions-api-openapi.yml
- filename: probable-media-event-rates-api-openapi.yml
  format: yaml
  label: Probable Event Rates API
  slug: probable-media-event-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-event-rates-api-openapi.yml
- filename: probable-media-events-api-openapi.yml
  format: yaml
  label: Probable Events API
  slug: probable-media-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-events-api-openapi.yml
- filename: probable-media-health-api-openapi.yml
  format: yaml
  label: Probable Health API
  slug: probable-media-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-health-api-openapi.yml
- filename: probable-media-join-api-openapi.yml
  format: yaml
  label: Probable Join API
  slug: probable-media-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-join-api-openapi.yml
- filename: probable-media-mcp-api-openapi.yml
  format: yaml
  label: Probable MCP API
  slug: probable-media-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-mcp-api-openapi.yml
- filename: probable-media-member-api-openapi.yml
  format: yaml
  label: Probable Member API
  slug: probable-media-member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-member-api-openapi.yml
- filename: probable-media-membership-api-openapi.yml
  format: yaml
  label: Probable Membership API
  slug: probable-media-membership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-membership-api-openapi.yml
- filename: probable-media-probable-public-api-api-openapi.yml
  format: yaml
  label: Probable Probable Public API
  slug: probable-media-probable-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-probable-public-api-api-openapi.yml
- filename: probable-media-score-headline-api-openapi.yml
  format: yaml
  label: Probable Score Headline API
  slug: probable-media-score-headline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-score-headline-api-openapi.yml
- filename: probable-media-subscribe-api-openapi.yml
  format: yaml
  label: Probable Subscribe API
  slug: probable-media-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-subscribe-api-openapi.yml
- filename: probable-media-taxonomy-api-openapi.yml
  format: yaml
  label: Probable Taxonomy API
  slug: probable-media-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/probable-media/openapi/probable-media-taxonomy-api-openapi.yml
authorization_urls:
- https://probable.media/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Probable Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Probable publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Probable API on a user''s behalf.


  Tokens are issued from https://probable.media/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Probable
provider_slug: probable-media
schemes:
- description: Optional browser-delegated authorization for scoped Founding Pro tools on the canonical /mcp endpoint. Anonymous MCP tools remain public.
  flows:
  - authorizationUrl: https://probable.media/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://probable.media/oauth/token
  name: memberOAuth
  source: openapi/probable-media-openapi.json
scope_count: 4
scope_names:
- editions:read
- exports:read
- watches:read
- watches:write
scopes:
- description: Read member archive editions
  flows:
  - authorizationCode
  scope: editions:read
- description: Export member research notes
  flows:
  - authorizationCode
  scope: exports:read
- description: List saved watches and their matches
  flows:
  - authorizationCode
  scope: watches:read
- description: Create, update, and acknowledge saved watches
  flows:
  - authorizationCode
  scope: watches:write
slug: probable-media-scopes
source_filename: probable-media-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/probable-media-openapi.json\nschemes:\n- name: memberOAuth\n  source: openapi/probable-media-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://probable.media/oauth/authorize\n    tokenUrl: https://probable.media/oauth/token\n  description: Optional browser-delegated authorization for scoped Founding Pro tools on the\n    canonical /mcp endpoint. Anonymous MCP tools remain public.\nscopes:\n- scope: editions:read\n  description: Read member archive editions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/probable-media-openapi.json\n- scope: exports:read\n  description: Export member research notes\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/probable-media-openapi.json\n- scope: watches:read\n  description: List saved watches and their matches\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/probable-media-openapi.json\n- scope: watches:write\n  description:\
  \ Create, update, and acknowledge saved watches\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/probable-media-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/probable-media/scopes/probable-media-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- News
- Data
- Analytics
- Artificial Intelligence
- Media
token_bound: false
token_urls:
- https://probable.media/oauth/token
---
