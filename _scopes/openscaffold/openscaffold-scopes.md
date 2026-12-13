---
api_specs:
- filename: openscaffold-openapi-generated.yml
  format: yaml
  label: OpenScaffold Custom Source API
  slug: openscaffold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscaffold/openapi/_ae-authored/openscaffold-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: OpenScaffold Scopes
name_suffix: OAuth Scopes
note: scopes_supported as advertised by the authorization server (Clerk) named in the osm MCP server's protected-resource metadata. The docs publish no scope reference; these are the sign-in provider's scopes, not per-tool permissions.
oauth_evidence: true
overview: 'OpenScaffold publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the OpenScaffold API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: OpenScaffold
provider_slug: openscaffold
schemes: []
scope_count: 7
scope_names:
- openid
- profile
- email
- public_metadata
- private_metadata
- offline_access
- user:org:read
scopes:
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: public_metadata
- description: ''
  flows: []
  scope: private_metadata
- description: ''
  flows: []
  scope: offline_access
- description: ''
  flows: []
  scope: user:org:read
slug: openscaffold-scopes
source_filename: openscaffold-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-09''

  method: probed

  source: https://clerk.openscaffold.ai/.well-known/oauth-authorization-server

  name: OpenScaffold OAuth scopes

  note: scopes_supported as advertised by the authorization server (Clerk) named in the osm MCP server''s protected-resource metadata. The docs publish no scope reference; these are the sign-in provider''s scopes, not per-tool permissions.

  authorization_server: https://clerk.openscaffold.ai

  scopes:

  - {name: openid}

  - {name: profile}

  - {name: email}

  - {name: public_metadata}

  - {name: private_metadata}

  - {name: offline_access}

  - {name: user:org:read}

  '
source_yaml_url: https://artifacts.apis.io/openscaffold/scopes/openscaffold-scopes.yml
summary_line: 7 scopes
tags:
- Deployment
- AI Agents
- Customer Intelligence
- MCP
- Developer Tools
- Playbooks
- Integration
token_bound: false
token_urls: []
---
