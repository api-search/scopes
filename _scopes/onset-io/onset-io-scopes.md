---
api_specs:
- filename: onset-io-contributors-api-openapi.yml
  format: yaml
  label: Onset Contributors API
  slug: onset-io-contributors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-contributors-api-openapi.yml
- filename: onset-io-incoming-webhooks-api-openapi.yml
  format: yaml
  label: Onset Incoming Webhooks API
  slug: onset-io-incoming-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-incoming-webhooks-api-openapi.yml
- filename: onset-io-labels-api-openapi.yml
  format: yaml
  label: Onset Labels API
  slug: onset-io-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-labels-api-openapi.yml
- filename: onset-io-milestones-api-openapi.yml
  format: yaml
  label: Onset Milestones API
  slug: onset-io-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-milestones-api-openapi.yml
- filename: onset-io-projects-api-openapi.yml
  format: yaml
  label: Onset Projects API
  slug: onset-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-projects-api-openapi.yml
- filename: onset-io-releases-api-openapi.yml
  format: yaml
  label: Onset Releases API
  slug: onset-io-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-releases-api-openapi.yml
- filename: onset-io-subscriber-lists-api-openapi.yml
  format: yaml
  label: Onset Subscriber Lists API
  slug: onset-io-subscriber-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-subscriber-lists-api-openapi.yml
- filename: onset-io-subscribers-api-openapi.yml
  format: yaml
  label: Onset Subscribers API
  slug: onset-io-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-subscribers-api-openapi.yml
- filename: onset-io-webhooks-api-openapi.yml
  format: yaml
  label: Onset Webhooks API
  slug: onset-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-webhooks-api-openapi.yml
- filename: onset-io-workspace-api-openapi.yml
  format: yaml
  label: Onset Workspace API
  slug: onset-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onset-io/openapi/onset-io-workspace-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.onset.io/docs/developers/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Onset Scopes
name_suffix: OAuth Scopes
note: 'Authorization is workspace-scoped rather than scope-scoped: the user picks one workspace at authorization and it is bound into the access token.'
oauth_evidence: true
overview: 'Onset publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Onset API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Onset
provider_slug: onset-io
schemes: []
scope_count: 2
scope_names:
- openid
- offline_access
scopes:
- description: OpenID Connect sign-in (scopes_supported in authorization server metadata)
  flows: []
  scope: openid
- description: Refresh tokens (scopes_supported in authorization server metadata)
  flows: []
  scope: offline_access
slug: onset-io-scopes
source_filename: onset-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://app.onset.io/.well-known/oauth-authorization-server/api/auth\napplies_to: Onset MCP Server (https://mcp.onset.io/mcp); the REST API uses workspace API keys, not OAuth scopes\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (scopes_supported in authorization server metadata)\n- name: offline_access\n  description: Refresh tokens (scopes_supported in authorization server metadata)\nnote: 'Authorization is workspace-scoped rather than scope-scoped: the user picks one workspace at authorization and it is bound into the access token.'\ndocs: https://www.onset.io/docs/developers/mcp\n"
source_yaml_url: https://artifacts.apis.io/onset-io/scopes/onset-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Changelog
- Release Notes
- Product Updates
- Developer Tools
- Software-as-a-Service
- MCP
- Webhook
token_bound: false
token_urls: []
---
