---
api_specs:
- filename: vakantio-de-auth-api-openapi.yml
  format: yaml
  label: Vakantio Auth API
  slug: vakantio-de-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-auth-api-openapi.yml
- filename: vakantio-de-blog-api-openapi.yml
  format: yaml
  label: Vakantio Blog API
  slug: vakantio-de-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-blog-api-openapi.yml
- filename: vakantio-de-destination-api-openapi.yml
  format: yaml
  label: Vakantio Destination API
  slug: vakantio-de-destination-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-destination-api-openapi.yml
- filename: vakantio-de-destinations-api-openapi.yml
  format: yaml
  label: Vakantio Destinations API
  slug: vakantio-de-destinations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-destinations-api-openapi.yml
- filename: vakantio-de-like-post-api-openapi.yml
  format: yaml
  label: Vakantio Like Post API
  slug: vakantio-de-like-post-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-like-post-api-openapi.yml
- filename: vakantio-de-mcp-api-openapi.yml
  format: yaml
  label: Vakantio MCP API
  slug: vakantio-de-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-mcp-api-openapi.yml
- filename: vakantio-de-posts-api-openapi.yml
  format: yaml
  label: Vakantio Posts API
  slug: vakantio-de-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-posts-api-openapi.yml
- filename: vakantio-de-search-api-openapi.yml
  format: yaml
  label: Vakantio Search API
  slug: vakantio-de-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-search-api-openapi.yml
- filename: vakantio-de-user-api-openapi.yml
  format: yaml
  label: Vakantio User API
  slug: vakantio-de-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vakantio-de/openapi/vakantio-de-user-api-openapi.yml
authorization_urls:
- https://api.vakantio.de/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Vakantio Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Vakantio publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Vakantio API on a user''s behalf.


  Tokens are issued from https://api.vakantio.de/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Vakantio
provider_slug: vakantio-de
schemes:
- description: OAuth 2.1 authorization code + PKCE with dynamic client registration (https://api.vakantio.de/register). Used automatically by MCP clients.
  flows:
  - authorizationUrl: https://api.vakantio.de/authorize
    flow: authorizationCode
    tokenUrl: https://api.vakantio.de/token
  name: oauth2
  source: openapi/vakantio-de-openapi.json
scope_count: 1
scope_names:
- vakantio:full
scopes:
- description: 'Full access to the authorizing user''s account: read and write posts, drafts, blogs, trips, and comments.'
  flows:
  - authorizationCode
  scope: vakantio:full
slug: vakantio-de-scopes
source_filename: vakantio-de-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/vakantio-de-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/vakantio-de-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.vakantio.de/authorize\n    tokenUrl: https://api.vakantio.de/token\n  description: OAuth 2.1 authorization code + PKCE with dynamic client registration (https://api.vakantio.de/register).\n    Used automatically by MCP clients.\nscopes:\n- scope: vakantio:full\n  description: 'Full access to the authorizing user''s account: read and write posts, drafts,\n    blogs, trips, and comments.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/vakantio-de-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/vakantio-de/scopes/vakantio-de-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
token_bound: false
token_urls:
- https://api.vakantio.de/token
---
