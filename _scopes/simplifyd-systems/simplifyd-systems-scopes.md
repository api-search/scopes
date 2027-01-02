---
api_specs:
- filename: simplifyd-systems-ai-openapi-generated.yml
  format: yaml
  label: Simplifyd Cloud Computer Control API
  slug: ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifyd-systems/openapi/_ae-authored/simplifyd-systems-ai-openapi-generated.yml
- filename: simplifyd-systems-api-openapi-generated.yml
  format: yaml
  label: Simplifyd Cloud HTTP API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifyd-systems/openapi/_ae-authored/simplifyd-systems-api-openapi-generated.yml
- filename: simplifyd-systems-ui-openapi-generated.yml
  format: yaml
  label: Simplifyd Cloud Static Sites and Buckets API
  slug: ui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplifyd-systems/openapi/_ae-authored/simplifyd-systems-ui-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.cloud.simplifyd.com/docs/api/workspace-tokens
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Simplifyd Systems Scopes
name_suffix: OAuth Scopes
note: Requests outside a workspace token scope return 403. Project tokens (sk_proj_) are scoped by project and optionally environment rather than by named scopes.
oauth_evidence: true
overview: 'Simplifyd Systems publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Simplifyd Systems API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Simplifyd Systems
provider_slug: simplifyd-systems
schemes: []
scope_count: 5
scope_names:
- identity
- workspace
- offline_access
- domains
- dns
scopes:
- description: ''
  flows: []
  scope: identity
- description: Access to the workspaces the user chooses when connecting (per the MCP page and privacy policy).
  flows: []
  scope: workspace
- description: Refresh tokens (refresh_token grant supported).
  flows: []
  scope: offline_access
- description: 'Search, quote, list and get domains; buy and renew from the wallet; toggle auto-renew and transfer lock; read the saved registrant. Refused: other registrants, changing the registrant, revealing transfer codes.'
  flows: []
  scope: domains
- description: 'List and get zones and check delegation; list, add, change and delete records except platform records. Refused: adding or deleting a zone.'
  flows: []
  scope: dns
slug: simplifyd-systems-scopes
source_filename: simplifyd-systems-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.cloud.simplifyd.com/docs/api/workspace-tokens\ndocs: https://docs.cloud.simplifyd.com/docs/api/workspace-tokens\nname: Simplifyd Cloud scopes\nscopes:\n- name: identity\n  kind: oauth2\n  description: null\n  source: https://api.cloud.simplifyd.com/.well-known/oauth-authorization-server\n- name: workspace\n  kind: oauth2\n  description: Access to the workspaces the user chooses when connecting (per the MCP page and privacy policy).\n  source: https://api.cloud.simplifyd.com/.well-known/oauth-authorization-server\n- name: offline_access\n  kind: oauth2\n  description: Refresh tokens (refresh_token grant supported).\n  source: https://api.cloud.simplifyd.com/.well-known/oauth-authorization-server\n- name: domains\n  kind: workspace-token\n  description: 'Search, quote, list and get domains; buy and renew from the wallet; toggle auto-renew and transfer lock; read\n    the saved registrant. Refused: other registrants,\
  \ changing the registrant, revealing transfer codes.'\n  source: https://docs.cloud.simplifyd.com/docs/api/workspace-tokens\n- name: dns\n  kind: workspace-token\n  description: 'List and get zones and check delegation; list, add, change and delete records except platform records. Refused:\n    adding or deleting a zone.'\n  source: https://docs.cloud.simplifyd.com/docs/api/workspace-tokens\nnote: Requests outside a workspace token scope return 403. Project tokens (sk_proj_) are scoped by project and optionally\n  environment rather than by named scopes.\n"
source_yaml_url: https://artifacts.apis.io/simplifyd-systems/scopes/simplifyd-systems-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Cloud Hosting
- Containers
- Database
- Object Storage
- Zero Rating
- Nigeria
- Africa
- Developer Platform
- MCP
token_bound: false
token_urls: []
---
