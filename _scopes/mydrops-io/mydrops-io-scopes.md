---
api_specs:
- filename: mydrops-io-openapi-generated.yml
  format: yaml
  label: MyDrops API
  slug: mydrops-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mydrops-io/openapi/_ae-authored/mydrops-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://mydrops.io/docs/api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: MyDrops Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'MyDrops publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the MyDrops API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MyDrops
provider_slug: mydrops-io
schemes: []
scope_count: 3
scope_names:
- mydrops:read
- mydrops:write
- offline_access
scopes:
- description: 'Read calls: me, library, context, profile, search, ask, resurface, drops, related, revisions, lists (docs Calls table "Needs: read").'
  flows: []
  scope: mydrops:read
- description: 'Write calls: save, change, bulk-change, trash, restore, revisions, uploads, and managing categories, projects, tags and colors ("Needs: write").'
  flows: []
  scope: mydrops:write
- description: Refresh tokens (listed in scopes_supported; grant_types include refresh_token).
  flows: []
  scope: offline_access
slug: mydrops-io-scopes
source_filename: mydrops-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mydrops.io/.well-known/oauth-authorization-server ; https://mydrops.io/docs/api\ndocs: https://mydrops.io/docs/api\nscopes:\n- name: mydrops:read\n  description: 'Read calls: me, library, context, profile, search, ask, resurface, drops, related, revisions, lists (docs Calls table \"Needs: read\").'\n- name: mydrops:write\n  description: 'Write calls: save, change, bulk-change, trash, restore, revisions, uploads, and managing categories, projects, tags and colors (\"Needs: write\").'\n- name: offline_access\n  description: Refresh tokens (listed in scopes_supported; grant_types include refresh_token).\n"
source_yaml_url: https://artifacts.apis.io/mydrops-io/scopes/mydrops-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Bookmarks
- Knowledge Management
- AI Memory
- MCP
- Agents
- Read-it-Later
- Search
token_bound: false
token_urls: []
---
