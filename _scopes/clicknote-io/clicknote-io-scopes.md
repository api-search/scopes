---
api_specs:
- filename: clicknote-io-events-api-openapi.yml
  format: yaml
  label: ClickNote Events API
  slug: clicknote-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-events-api-openapi.yml
- filename: clicknote-io-notes-api-openapi.yml
  format: yaml
  label: ClickNote Notes API
  slug: clicknote-io-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-notes-api-openapi.yml
- filename: clicknote-io-openapi-json-api-openapi.yml
  format: yaml
  label: ClickNote Openapi.json API
  slug: clicknote-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-openapi-json-api-openapi.yml
- filename: clicknote-io-projects-api-openapi.yml
  format: yaml
  label: ClickNote Projects API
  slug: clicknote-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-projects-api-openapi.yml
- filename: clicknote-io-replies-api-openapi.yml
  format: yaml
  label: ClickNote Replies API
  slug: clicknote-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-replies-api-openapi.yml
- filename: clicknote-io-rounds-api-openapi.yml
  format: yaml
  label: ClickNote Rounds API
  slug: clicknote-io-rounds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-rounds-api-openapi.yml
- filename: clicknote-io-webhooks-api-openapi.yml
  format: yaml
  label: ClickNote Webhooks API
  slug: clicknote-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-webhooks-api-openapi.yml
- filename: clicknote-io-workspace-api-openapi.yml
  format: yaml
  label: ClickNote Workspace API
  slug: clicknote-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clicknote-io/openapi/clicknote-io-workspace-api-openapi.yml
authorization_urls: []
description: ''
docs: https://clicknote.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ClickNote Scopes
name_suffix: OAuth Scopes
note: scopes_supported read from the anonymous oauth-protected-resource and oauth-authorization-server documents on app.clicknote.io (HTTP 200); descriptions are the level wording on the MCP docs page. The REST API uses the same three levels on API keys rather than OAuth.
oauth_evidence: true
overview: 'ClickNote publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ClickNote API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ClickNote
provider_slug: clicknote-io
schemes: []
scope_count: 3
scope_names:
- notes
- projects
- workspace
scopes:
- description: Read projects and notes, change a note's status and write internal notes.
  flows: []
  scope: notes
- description: Also create and change projects, review links, your clients' people and their invitations, rounds and notifications, and reply to clients in a note's thread. It can send email to your clients in your name.
  flows: []
  scope: projects
- description: Also your brands (name, logo, colours, your own address), the workspace's settings, and your team's invitations and roles.
  flows: []
  scope: workspace
slug: clicknote-io-scopes
source_filename: clicknote-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.clicknote.io/.well-known/oauth-protected-resource\ndocs: https://clicknote.io/docs/mcp\nsurface: https://app.clicknote.io/mcp\nscopes:\n- name: notes\n  level: Notes only\n  description: Read projects and notes, change a note's status and write internal notes.\n- name: projects\n  level: Notes and projects\n  description: Also create and change projects, review links, your clients' people and their invitations, rounds and notifications, and reply to clients in a note's thread. It can send email to your clients in your name.\n- name: workspace\n  level: The whole workspace\n  description: Also your brands (name, logo, colours, your own address), the workspace's settings, and your team's invitations and roles.\nnote: scopes_supported read from the anonymous oauth-protected-resource and oauth-authorization-server documents on app.clicknote.io (HTTP 200); descriptions are the level wording on the MCP docs page. The\
  \ REST API uses the same three levels on API keys rather than OAuth.\n"
source_yaml_url: https://artifacts.apis.io/clicknote-io/scopes/clicknote-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Website Feedback
- Visual Feedback
- Bug Reporting
- Agencies
- Webhook
- MCP
- White Label
token_bound: false
token_urls: []
---
