---
api_specs:
- filename: youspot-com-ask-api-openapi.yml
  format: yaml
  label: YouSpot Ask API
  slug: youspot-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-ask-api-openapi.yml
- filename: youspot-com-commerce-api-openapi.yml
  format: yaml
  label: YouSpot Commerce API
  slug: youspot-com-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-commerce-api-openapi.yml
- filename: youspot-com-directory-api-openapi.yml
  format: yaml
  label: YouSpot Directory API
  slug: youspot-com-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-directory-api-openapi.yml
- filename: youspot-com-discovery-api-openapi.yml
  format: yaml
  label: YouSpot Discovery API
  slug: youspot-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-discovery-api-openapi.yml
- filename: youspot-com-jobs-api-openapi.yml
  format: yaml
  label: YouSpot Jobs API
  slug: youspot-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-jobs-api-openapi.yml
- filename: youspot-com-mcp-api-openapi.yml
  format: yaml
  label: YouSpot MCP API
  slug: youspot-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-mcp-api-openapi.yml
- filename: youspot-com-oauth-api-openapi.yml
  format: yaml
  label: YouSpot OAuth API
  slug: youspot-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youspot-com/openapi/youspot-com-oauth-api-openapi.yml
authorization_urls:
- https://youspot.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: YouSpot Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'YouSpot publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the YouSpot API on a user''s behalf.


  Tokens are issued from https://youspot.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: YouSpot
provider_slug: youspot-com
schemes:
- description: Authorization code with PKCE S256. Register at https://youspot.com/oauth/register; the metadata is at https://youspot.com/.well-known/oauth-authorization-server.
  flows:
  - authorizationUrl: https://youspot.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://youspot.com/oauth/token
  name: oauth2
  source: openapi/youspot-com-openapi.json
scope_count: 1
scope_names:
- linkedin
scopes:
- description: Read and write the signed-in person's own CRM.
  flows:
  - authorizationCode
  scope: linkedin
slug: youspot-com-scopes
source_filename: youspot-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/youspot-com-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/youspot-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://youspot.com/oauth/authorize\n    tokenUrl: https://youspot.com/oauth/token\n  description: Authorization code with PKCE S256. Register at https://youspot.com/oauth/register;\n    the metadata is at https://youspot.com/.well-known/oauth-authorization-server.\nscopes:\n- scope: linkedin\n  description: Read and write the signed-in person's own CRM.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/youspot-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/youspot-com/scopes/youspot-com-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Company
- Artificial Intelligence
- CRM
- Personal
- Software-as-a-Service
- Startups
token_bound: false
token_urls:
- https://youspot.com/oauth/token
---
