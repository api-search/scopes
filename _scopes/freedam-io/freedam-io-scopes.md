---
api_specs:
- filename: freedam-io-asset-api-openapi.yml
  format: yaml
  label: Freedam Asset API
  slug: freedam-io-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-asset-api-openapi.yml
- filename: freedam-io-assetembed-api-openapi.yml
  format: yaml
  label: Freedam Asset Embed API
  slug: freedam-io-assetembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-assetembed-api-openapi.yml
- filename: freedam-io-collection-api-openapi.yml
  format: yaml
  label: Freedam Collection API
  slug: freedam-io-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-collection-api-openapi.yml
- filename: freedam-io-consent-api-openapi.yml
  format: yaml
  label: Freedam Consent API
  slug: freedam-io-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-consent-api-openapi.yml
- filename: freedam-io-metadata-api-openapi.yml
  format: yaml
  label: Freedam Metadata API
  slug: freedam-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-metadata-api-openapi.yml
- filename: freedam-io-operation-api-openapi.yml
  format: yaml
  label: Freedam Operation API
  slug: freedam-io-operation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-operation-api-openapi.yml
- filename: freedam-io-publication-api-openapi.yml
  format: yaml
  label: Freedam Publication API
  slug: freedam-io-publication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-publication-api-openapi.yml
- filename: freedam-io-share-api-openapi.yml
  format: yaml
  label: Freedam Share API
  slug: freedam-io-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-share-api-openapi.yml
- filename: freedam-io-suggestion-api-openapi.yml
  format: yaml
  label: Freedam Suggestion API
  slug: freedam-io-suggestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-suggestion-api-openapi.yml
- filename: freedam-io-upload-api-openapi.yml
  format: yaml
  label: Freedam Upload API
  slug: freedam-io-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-upload-api-openapi.yml
- filename: freedam-io-usage-api-openapi.yml
  format: yaml
  label: Freedam Usage API
  slug: freedam-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-usage-api-openapi.yml
- filename: freedam-io-user-api-openapi.yml
  format: yaml
  label: Freedam User API
  slug: freedam-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-user-api-openapi.yml
- filename: freedam-io-webhook-api-openapi.yml
  format: yaml
  label: Freedam Webhook API
  slug: freedam-io-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-webhook-api-openapi.yml
- filename: freedam-io-api-token-api-openapi.yml
  format: yaml
  label: Freedam API Token API
  slug: freedam-io-api-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-api-token-api-openapi.yml
authorization_urls: []
description: ''
docs: https://freedam.io/docs/api-authentication#token-permissions-scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Freedam Scopes
name_suffix: OAuth Scopes
note: 'Freedam API tokens carry abilities (scopes) chosen at creation; a request lacking one gets 403 with required_abilities. The MCP OAuth protected resource advertises scopes_supported: [mcp].'
oauth_evidence: true
overview: 'Freedam publishes 22 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Freedam API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Freedam
provider_slug: freedam-io
schemes: []
scope_count: 22
scope_names:
- assets:read
- assets:write
- assets:delete
- assets:download
- collections:read
- collections:write
- collections:delete
- uploads:manage
- metadata:read
- metadata:write
- shares:read
- shares:manage
- publications:read
- analytics:read
- consents:read
- webhooks:manage
- brand-guide:read
- brand-guide:write
- config:read
- config:write
- pages:read
- admin:full
scopes:
- description: View assets, their metadata, and previews
  flows: []
  scope: assets:read
- description: Edit asset metadata and properties
  flows: []
  scope: assets:write
- description: Move assets to the Trash
  flows: []
  scope: assets:delete
- description: Reserved. No current endpoint requires it
  flows: []
  scope: assets:download
- description: View collections and their contents
  flows: []
  scope: collections:read
- description: Create and edit collections, add or remove assets
  flows: []
  scope: collections:write
- description: Delete collections
  flows: []
  scope: collections:delete
- description: Create upload batches, upload files, and check batch status
  flows: []
  scope: uploads:manage
- description: Read metadata definitions, vocabularies, and terms
  flows: []
  scope: metadata:read
- description: Reserved. No current endpoint requires it; asset metadata edits use `assets:write`
  flows: []
  scope: metadata:write
- description: View existing share links, their settings and video embed codes
  flows: []
  scope: shares:read
- description: Create, edit, and revoke share links and video embed codes
  flows: []
  scope: shares:manage
- description: List the website publication channels and the published URLs of the assets they publish (see Published URLs). Needs the `assets.view` permission
  flows: []
  scope: publications:read
- description: Reserved. No current endpoint requires it
  flows: []
  scope: analytics:read
- description: View terms-of-use acceptance status and history. Reading another user's also needs the `admin.terms_of_use` permission
  flows: []
  scope: consents:read
- description: Create and manage your webhook endpoints. It needs no permission of its own, but every subscribed event also needs its own ability, such as `assets:read` for `asset.created` (see Webhooks)
  flows: []
  scope: webhooks:manage
- description: 'Read the published brand guide, search it and read its brand tokens, through the MCP server. It needs no permission of its own: the token''s user reads what the guide''s reader settings let them read'
  flows: []
  scope: brand-guide:read
- description: Edit chapters of the brand guide draft through the MCP server; nothing is published. Needs the **Edit the brand guide** permission
  flows: []
  scope: brand-guide:write
- description: List the configuration changes the token's user may propose, read the workspace configuration and follow proposed plans, through the MCP server. Needs an admin permission
  flows: []
  scope: config:read
- description: Propose configuration changes in plans through the MCP server. Nothing changes until the user approves the plan in Freedam. Needs an admin permission, and the workspace must allow configuration changes through MCP clients
  flows: []
  scope: config:write
- description: Read pages, their blocks and the block catalog. Needs the `pages.view` permission
  flows: []
  scope: pages:read
- description: Full administrative access to every endpoint, including token management
  flows: []
  scope: admin:full
slug: freedam-io-scopes
source_filename: freedam-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://freedam.io/docs/api-authentication\ndocs: https://freedam.io/docs/api-authentication#token-permissions-scopes\nkind: token-abilities\nnote: 'Freedam API tokens carry abilities (scopes) chosen at creation; a request lacking one gets 403 with required_abilities. The MCP OAuth protected resource advertises scopes_supported: [mcp].'\nscopes:\n- name: assets:read\n  description: View assets, their metadata, and previews\n- name: assets:write\n  description: Edit asset metadata and properties\n- name: assets:delete\n  description: Move assets to the Trash\n- name: assets:download\n  description: Reserved. No current endpoint requires it\n- name: collections:read\n  description: View collections and their contents\n- name: collections:write\n  description: Create and edit collections, add or remove assets\n- name: collections:delete\n  description: Delete collections\n- name: uploads:manage\n  description: Create upload batches,\
  \ upload files, and check batch status\n- name: metadata:read\n  description: Read metadata definitions, vocabularies, and terms\n- name: metadata:write\n  description: Reserved. No current endpoint requires it; asset metadata edits use `assets:write`\n- name: shares:read\n  description: View existing share links, their settings and video embed codes\n- name: shares:manage\n  description: Create, edit, and revoke share links and video embed codes\n- name: publications:read\n  description: List the website publication channels and the published URLs of the assets they publish (see Published URLs). Needs the `assets.view` permission\n- name: analytics:read\n  description: Reserved. No current endpoint requires it\n- name: consents:read\n  description: View terms-of-use acceptance status and history. Reading another user's also needs the `admin.terms_of_use` permission\n- name: webhooks:manage\n  description: Create and manage your webhook endpoints. It needs no permission of its own, but\
  \ every subscribed event also needs its own ability, such as `assets:read` for `asset.created` (see Webhooks)\n- name: brand-guide:read\n  description: 'Read the published brand guide, search it and read its brand tokens, through the MCP server. It needs no permission of its own: the token''s user reads what the guide''s reader settings\n    let them read'\n- name: brand-guide:write\n  description: Edit chapters of the brand guide draft through the MCP server; nothing is published. Needs the **Edit the brand guide** permission\n- name: config:read\n  description: List the configuration changes the token's user may propose, read the workspace configuration and follow proposed plans, through the MCP server. Needs an admin permission\n- name: config:write\n  description: Propose configuration changes in plans through the MCP server. Nothing changes until the user approves the plan in Freedam. Needs an admin permission, and the workspace must allow configuration\n    changes through MCP clients\n\
  - name: pages:read\n  description: Read pages, their blocks and the block catalog. Needs the `pages.view` permission\n- name: admin:full\n  description: Full administrative access to every endpoint, including token management\nmcp_oauth_scopes:\n- mcp\n"
source_yaml_url: https://artifacts.apis.io/freedam-io/scopes/freedam-io-scopes.yml
summary_line: 22 scopes
tags:
- Company
- Digital Asset Management
- Brand Management
- Media Management
- MCP
- Webhook
- Content Credentials
token_bound: false
token_urls: []
---
