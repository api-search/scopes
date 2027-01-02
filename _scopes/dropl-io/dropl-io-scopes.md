---
api_specs:
- filename: dropl-io-collection-items-api-openapi.yml
  format: yaml
  label: Dropl Collection items API
  slug: dropl-io-collection-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-collection-items-api-openapi.yml
- filename: dropl-io-collections-api-openapi.yml
  format: yaml
  label: Dropl Collections API
  slug: dropl-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-collections-api-openapi.yml
- filename: dropl-io-device-sign-in-api-openapi.yml
  format: yaml
  label: Dropl Device sign-in API
  slug: dropl-io-device-sign-in-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-device-sign-in-api-openapi.yml
- filename: dropl-io-embeds-api-openapi.yml
  format: yaml
  label: Dropl Embeds API
  slug: dropl-io-embeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-embeds-api-openapi.yml
- filename: dropl-io-feedback-api-openapi.yml
  format: yaml
  label: Dropl Feedback API
  slug: dropl-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-feedback-api-openapi.yml
- filename: dropl-io-meta-api-openapi.yml
  format: yaml
  label: Dropl Meta API
  slug: dropl-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-meta-api-openapi.yml
- filename: dropl-io-projects-api-openapi.yml
  format: yaml
  label: Dropl Projects API
  slug: dropl-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-projects-api-openapi.yml
- filename: dropl-io-showcases-api-openapi.yml
  format: yaml
  label: Dropl Showcases API
  slug: dropl-io-showcases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-showcases-api-openapi.yml
- filename: dropl-io-sites-api-openapi.yml
  format: yaml
  label: Dropl Sites API
  slug: dropl-io-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-sites-api-openapi.yml
- filename: dropl-io-uploads-api-openapi.yml
  format: yaml
  label: Dropl Uploads API
  slug: dropl-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-uploads-api-openapi.yml
- filename: dropl-io-usage-api-openapi.yml
  format: yaml
  label: Dropl Usage API
  slug: dropl-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-usage-api-openapi.yml
- filename: dropl-io-videos-api-openapi.yml
  format: yaml
  label: Dropl Videos API
  slug: dropl-io-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dropl-io/openapi/dropl-io-videos-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.dropl.io/docs/ai-and-api/api-keys#scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Dropl Scopes
name_suffix: OAuth Scopes
note: Scopes are attached to API keys (created in the dashboard or via the OAuth device flow POST /v1/auth/device). Each operation declares its scope in x-required-scope.
oauth_evidence: true
overview: 'Dropl publishes 13 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Dropl API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Dropl
provider_slug: dropl-io
schemes: []
scope_count: 13
scope_names:
- sites:read
- sites:write
- showcases:read
- showcases:write
- videos:read
- media:write
- embed:read
- usage:read
- collections:read
- collections:write
- collections:schema
- feedback:read
- feedback:write
scopes:
- description: See your client sites
  flows: []
  scope: sites:read
- description: Create client sites
  flows: []
  scope: sites:write
- description: See showcases and their categories
  flows: []
  scope: showcases:read
- description: Create and edit showcases, categories, and tags
  flows: []
  scope: showcases:write
- description: See videos in your library
  flows: []
  scope: videos:read
- description: Upload photos and videos
  flows: []
  scope: media:write
- description: Get embed codes
  flows: []
  scope: embed:read
- description: See storage and delivery usage
  flows: []
  scope: usage:read
- description: See collections, their fields, and items (drafts included)
  flows: []
  scope: collections:read
- description: Add, edit, reorder, and delete collection items
  flows: []
  scope: collections:write
- description: Create collections and change their fields (structure)
  flows: []
  scope: collections:schema
- description: See website change requests from clients, with their context and replies
  flows: []
  scope: feedback:read
- description: Reply to change requests and update their status
  flows: []
  scope: feedback:write
slug: dropl-io-scopes
source_filename: dropl-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.dropl.io/docs/ai-and-api/api-keys#scopes\ndocs: https://www.dropl.io/docs/ai-and-api/api-keys#scopes\nnote: Scopes are attached to API keys (created in the dashboard or via the OAuth device flow POST /v1/auth/device). Each operation\n  declares its scope in x-required-scope.\nscopes:\n- name: sites:read\n  description: See your client sites\n- name: sites:write\n  description: Create client sites\n- name: showcases:read\n  description: See showcases and their categories\n- name: showcases:write\n  description: Create and edit showcases, categories, and tags\n- name: videos:read\n  description: See videos in your library\n- name: media:write\n  description: Upload photos and videos\n- name: embed:read\n  description: Get embed codes\n- name: usage:read\n  description: See storage and delivery usage\n- name: collections:read\n  description: See collections, their fields, and items (drafts included)\n- name: collections:write\n\
  \  description: Add, edit, reorder, and delete collection items\n- name: collections:schema\n  description: Create collections and change their fields (structure)\n- name: feedback:read\n  description: See website change requests from clients, with their context and replies\n- name: feedback:write\n  description: Reply to change requests and update their status\n"
source_yaml_url: https://artifacts.apis.io/dropl-io/scopes/dropl-io-scopes.yml
summary_line: 13 scopes
tags:
- Company
- Video Hosting
- Media
- Galleries
- Content Management
- Web Design
- Agencies
- MCP
- AI Agents
token_bound: false
token_urls: []
---
