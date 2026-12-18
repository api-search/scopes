---
api_specs:
- filename: helixdb-cypher-api-openapi.yml
  format: yaml
  label: HelixDB Cypher API
  slug: helixdb-cypher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-cypher-api-openapi.yml
- filename: helixdb-health-api-openapi.yml
  format: yaml
  label: HelixDB Health API
  slug: helixdb-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-health-api-openapi.yml
- filename: helixdb-ontologies-api-openapi.yml
  format: yaml
  label: HelixDB Ontologies API
  slug: helixdb-ontologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-ontologies-api-openapi.yml
- filename: helixdb-queries-api-openapi.yml
  format: yaml
  label: HelixDB Queries API
  slug: helixdb-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-queries-api-openapi.yml
- filename: helixdb-sources-api-openapi.yml
  format: yaml
  label: HelixDB Sources API
  slug: helixdb-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-sources-api-openapi.yml
- filename: helixdb-sql-api-openapi.yml
  format: yaml
  label: HelixDB SQL API
  slug: helixdb-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-sql-api-openapi.yml
authorization_urls:
- https://mcp.dev.helix-db.com/apps/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: HelixDB Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'HelixDB publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the HelixDB API on a user''s behalf.


  Tokens are issued from https://mcp.dev.helix-db.com/apps/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: HelixDB
provider_slug: helixdb
schemes:
- description: 'A partner app Helix registered (a confidential client: client_secret_basic, PKCE S256). The workspace owner or admin who approves it picks the workspace, the scopes and the sources it reads; its token reads as a grantee of those sources. Send the access token as a bearer. Access tokens last an hour; each refresh rotates the refresh token, so refresh one at a time per install. The authorization server''s metadata is at /.well-known/oauth-authorization-server/apps on the same host (issuer: the host followed by /apps).'
  flows:
  - authorizationUrl: https://mcp.dev.helix-db.com/apps/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://mcp.dev.helix-db.com/apps/oauth/token
  name: partnerOAuth
  source: openapi/helixdb-foundry-openapi.yml
scope_count: 3
scope_names:
- foundry.ask
- foundry.read
- foundry.write
scopes:
- description: Ask questions of the sources approved, within the app's own Ask budget, and read them.
  flows:
  - authorizationCode
  scope: foundry.ask
- description: Read the ontologies, schemas, graph, loads, documents and questions of the sources approved.
  flows:
  - authorizationCode
  scope: foundry.read
- description: Send pieces of data to the API sources approved, and list them.
  flows:
  - authorizationCode
  scope: foundry.write
slug: helixdb-scopes
source_filename: helixdb-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/helixdb-foundry-openapi.yml\nschemes:\n- name: partnerOAuth\n  source: openapi/helixdb-foundry-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.dev.helix-db.com/apps/oauth/authorize\n    tokenUrl: https://mcp.dev.helix-db.com/apps/oauth/token\n  description: 'A partner app Helix registered (a confidential client: client_secret_basic,\n    PKCE S256). The workspace owner or admin who approves it picks the workspace, the scopes\n    and the sources it reads; its token reads as a grantee of those sources. Send the access\n    token as a bearer. Access tokens last an hour; each refresh rotates the refresh token, so\n    refresh one at a time per install. The authorization server''s metadata is at /.well-known/oauth-authorization-server/apps\n    on the same host (issuer: the host followed by /apps).'\nscopes:\n- scope: foundry.ask\n  description: Ask questions of the sources approved,\
  \ within the app's own Ask budget, and read\n    them.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/helixdb-foundry-openapi.yml\n- scope: foundry.read\n  description: Read the ontologies, schemas, graph, loads, documents and questions of the sources\n    approved.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/helixdb-foundry-openapi.yml\n- scope: foundry.write\n  description: Send pieces of data to the API sources approved, and list them.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/helixdb-foundry-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/helixdb/scopes/helixdb-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Company
- Database
- Graph Database
- Vector Database
- AI Memory
- Business Intelligence
- Open Source
- AI Agents
token_bound: false
token_urls:
- https://mcp.dev.helix-db.com/apps/oauth/token
---
