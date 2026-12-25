---
api_specs:
- filename: swamp-club-collectives-api-openapi.yml
  format: yaml
  label: Swamp Club Collectives API
  slug: swamp-club-collectives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swamp-club/openapi/swamp-club-collectives-api-openapi.yml
authorization_urls: []
description: ''
docs: https://swamp-club.com/manual/reference/api-key-authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Swamp Club Scopes
name_suffix: OAuth Scopes
note: These are collective API token scopes, not OAuth 2.0 scopes; the OpenAPI declares bearer schemes only. A personal key carries all scopes implicitly; a collective token must include the required scope explicitly or the server returns HTTP 403. tokens:mint is never granted by a wildcard.
oauth_evidence: true
overview: 'Swamp Club publishes 24 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Swamp Club API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Swamp Club
provider_slug: swamp-club
schemes: []
scope_count: 24
scope_names:
- extensions:push
- extensions:promote
- extensions:read
- extensions:lifecycle
- extensions:*
- lab:read
- lab:write
- lab:*
- profile:read
- profile:write
- profile:*
- collective:read
- collective:write
- collective:*
- billing:manage
- feed:write
- notifications:read
- notifications:write
- notifications:*
- oauth:manage
- serve:*
- datastore:*
- vault:*
- tokens:mint
scopes:
- description: Push extensions on behalf of the collective, and make the collective's extensions public
  flows: []
  scope: extensions:push
- description: Promote extension versions
  flows: []
  scope: extensions:promote
- description: Search and pull public and private extensions. Every collective token holds it
  flows: []
  scope: extensions:read
- description: Yank
  flows: []
  scope: extensions:lifecycle
- description: All extension operations
  flows: []
  scope: extensions:*
- description: Read lab issues
  flows: []
  scope: lab:read
- description: Create and update lab issues
  flows: []
  scope: lab:write
- description: All lab operations
  flows: []
  scope: lab:*
- description: Read operative profiles
  flows: []
  scope: profile:read
- description: Update operative profiles
  flows: []
  scope: profile:write
- description: All profile operations
  flows: []
  scope: profile:*
- description: Read collective metadata
  flows: []
  scope: collective:read
- description: Update collective settings
  flows: []
  scope: collective:write
- description: All collective operations
  flows: []
  scope: collective:*
- description: Manage billing and subscriptions
  flows: []
  scope: billing:manage
- description: Submit feed posts
  flows: []
  scope: feed:write
- description: Read notifications
  flows: []
  scope: notifications:read
- description: Mark notifications as read
  flows: []
  scope: notifications:write
- description: All notification operations
  flows: []
  scope: notifications:*
- description: Manage OAuth applications and consents (headless OAuth client registration for swamp serve; list and delete the collective's OAuth clients)
  flows: []
  scope: oauth:manage
- description: Start swamp serve with --auth-mode token or --auth-mode oauth
  flows: []
  scope: serve:*
- description: Set up external datastores (S3
  flows: []
  scope: datastore:*
- description: Create and manage non-local vault configurations
  flows: []
  scope: vault:*
- description: Mint expiring collective tokens through the API
  flows: []
  scope: tokens:mint
slug: swamp-club-scopes
source_filename: swamp-club-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://swamp-club.com/manual/reference/api-key-authentication\ndocs: https://swamp-club.com/manual/reference/api-key-authentication\nnote: These are collective API token scopes, not OAuth 2.0 scopes; the OpenAPI declares bearer schemes only. A personal\n  key carries all scopes implicitly; a collective token must include the required scope explicitly or the server returns\n  HTTP 403. tokens:mint is never granted by a wildcard.\nscopes:\n- {name: 'extensions:push', description: \"Push extensions on behalf of the collective, and make the collective's extensions public\"}\n- {name: 'extensions:promote', description: Promote extension versions}\n- {name: 'extensions:read', description: Search and pull public and private extensions. Every collective token holds it}\n- {name: 'extensions:lifecycle', description: Yank, unyank, deprecate, and undeprecate extensions}\n- {name: 'extensions:*', description: All extension operations}\n\
  - {name: 'lab:read', description: Read lab issues}\n- {name: 'lab:write', description: Create and update lab issues}\n- {name: 'lab:*', description: All lab operations}\n- {name: 'profile:read', description: Read operative profiles}\n- {name: 'profile:write', description: Update operative profiles}\n- {name: 'profile:*', description: All profile operations}\n- {name: 'collective:read', description: Read collective metadata}\n- {name: 'collective:write', description: Update collective settings}\n- {name: 'collective:*', description: All collective operations}\n- {name: 'billing:manage', description: Manage billing and subscriptions}\n- {name: 'feed:write', description: Submit feed posts}\n- {name: 'notifications:read', description: Read notifications}\n- {name: 'notifications:write', description: Mark notifications as read}\n- {name: 'notifications:*', description: All notification operations}\n- {name: 'oauth:manage', description: Manage OAuth applications and consents (headless OAuth\
  \ client registration for swamp serve; list and delete the collective's OAuth clients)}\n- {name: 'serve:*', description: Start swamp serve with --auth-mode token or --auth-mode oauth}\n- {name: 'datastore:*', description: Set up external datastores (S3, GCS, extension-provided backends)}\n- {name: 'vault:*', description: Create and manage non-local vault configurations}\n- {name: 'tokens:mint', description: Mint expiring collective tokens through the API}\n"
source_yaml_url: https://artifacts.apis.io/swamp-club/scopes/swamp-club-scopes.yml
summary_line: 24 scopes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Automation
- Workflows
- Developer Tools
- CLI
- Extensions
token_bound: false
token_urls: []
---
