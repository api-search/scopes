---
api_specs:
- filename: sharedforest-com-ask-api-openapi.yml
  format: yaml
  label: Shared Forest Ask API
  slug: sharedforest-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-ask-api-openapi.yml
- filename: sharedforest-com-chunks-api-openapi.yml
  format: yaml
  label: Shared Forest Chunks API
  slug: sharedforest-com-chunks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-chunks-api-openapi.yml
- filename: sharedforest-com-forest-api-openapi.yml
  format: yaml
  label: Shared Forest Forest API
  slug: sharedforest-com-forest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-forest-api-openapi.yml
- filename: sharedforest-com-sponsorship-api-openapi.yml
  format: yaml
  label: Shared Forest Sponsorship API
  slug: sharedforest-com-sponsorship-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-sponsorship-api-openapi.yml
- filename: sharedforest-com-visit-api-openapi.yml
  format: yaml
  label: Shared Forest Visit API
  slug: sharedforest-com-visit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-visit-api-openapi.yml
- filename: sharedforest-com-world-api-openapi.yml
  format: yaml
  label: Shared Forest World API
  slug: sharedforest-com-world-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sharedforest-com/openapi/sharedforest-com-world-api-openapi.yml
authorization_urls:
- https://sharedforest.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Shared Forest Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Shared Forest publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Shared Forest API on a user''s behalf.


  Tokens are issued from https://sharedforest.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Shared Forest
provider_slug: sharedforest-com
schemes:
- description: 'OAuth 2.1 with PKCE (S256) for the account tools of the MCP server https://sharedforest.com/mcp. Dynamic Client Registration at https://sharedforest.com/oauth/register. Walkthrough: https://sharedforest.com/auth.md.'
  flows:
  - authorizationUrl: https://sharedforest.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://sharedforest.com/oauth/token
  name: oauth2
  source: openapi/sharedforest-com-openapi.json
scope_count: 3
scope_names:
- account:read
- forest:read
- sponsor:write
scopes:
- description: Read your orders and your sponsored trees.
  flows:
  - authorizationCode
  scope: account:read
- description: Read the forest, prices and designs. Always granted; the same data is public.
  flows:
  - authorizationCode
  scope: forest:read
- description: Start tree sponsorships in your name, within the spending limit. You still confirm and pay each order yourself.
  flows:
  - authorizationCode
  scope: sponsor:write
slug: sharedforest-com-scopes
source_filename: sharedforest-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/sharedforest-com-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/sharedforest-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://sharedforest.com/oauth/authorize\n    tokenUrl: https://sharedforest.com/oauth/token\n  description: 'OAuth 2.1 with PKCE (S256) for the account tools of the MCP server https://sharedforest.com/mcp.\n    Dynamic Client Registration at https://sharedforest.com/oauth/register. Walkthrough: https://sharedforest.com/auth.md.'\nscopes:\n- scope: account:read\n  description: Read your orders and your sponsored trees.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sharedforest-com-openapi.json\n- scope: forest:read\n  description: Read the forest, prices and designs. Always granted; the same data is public.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sharedforest-com-openapi.json\n- scope: sponsor:write\n  description: Start tree\
  \ sponsorships in your name, within the spending limit. You still confirm\n    and pay each order yourself.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/sharedforest-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sharedforest-com/scopes/sharedforest-com-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Community
- Open Source
- Digital Forest
- Environmental
token_bound: false
token_urls:
- https://sharedforest.com/oauth/token
---
