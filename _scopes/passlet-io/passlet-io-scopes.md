---
api_specs:
- filename: passlet-io-connection-api-openapi.yml
  format: yaml
  label: Passlet Connection API
  slug: passlet-io-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-connection-api-openapi.yml
- filename: passlet-io-passes-api-openapi.yml
  format: yaml
  label: Passlet Passes API
  slug: passlet-io-passes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-passes-api-openapi.yml
- filename: passlet-io-projects-api-openapi.yml
  format: yaml
  label: Passlet Projects API
  slug: passlet-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-projects-api-openapi.yml
- filename: passlet-io-scans-api-openapi.yml
  format: yaml
  label: Passlet Scans API
  slug: passlet-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-scans-api-openapi.yml
- filename: passlet-io-template-versions-api-openapi.yml
  format: yaml
  label: Passlet Template Versions API
  slug: passlet-io-template-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-template-versions-api-openapi.yml
- filename: passlet-io-templates-api-openapi.yml
  format: yaml
  label: Passlet Templates API
  slug: passlet-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-templates-api-openapi.yml
- filename: passlet-io-webhook-events-api-openapi.yml
  format: yaml
  label: Passlet Webhook Events API
  slug: passlet-io-webhook-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-webhook-events-api-openapi.yml
- filename: passlet-io-webhooks-api-openapi.yml
  format: yaml
  label: Passlet Webhooks API
  slug: passlet-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passlet-io/openapi/passlet-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.passlet.io/developers/access-tokens
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Passlet Scopes
name_suffix: OAuth Scopes
note: REST access tokens (plt_) carry these scopes; the spec lists each operation's requirement as x-required-scopes. The MCP server's OAuth authorization server advertises templates:read, templates:write, passes:read and passes:write plus openid, profile, email and offline_access.
oauth_evidence: true
overview: 'Passlet publishes 14 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Passlet API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Passlet
provider_slug: passlet-io
schemes: []
scope_count: 14
scope_names:
- passes:read
- passes:write
- pass-notifications:read
- pass-notifications:write
- templates:read
- templates:write
- webhooks:read
- webhooks:write
- scans:read
- scans:write
- openid
- profile
- email
- offline_access
scopes:
- description: Read passes
  flows: []
  scope: passes:read
- description: Issue, update, upgrade, and void passes; manage links
  flows: []
  scope: passes:write
- description: Read pass notifications and delivery status
  flows: []
  scope: pass-notifications:read
- description: Send, schedule, and cancel pass notifications
  flows: []
  scope: pass-notifications:write
- description: Read templates and template versions
  flows: []
  scope: templates:read
- description: Create and edit pass templates (MCP OAuth scope; named "Create and edit pass templates" in the AI assistants docs)
  flows: []
  scope: templates:write
- description: Read webhook endpoints and deliveries
  flows: []
  scope: webhooks:read
- description: Manage webhook endpoints, redeliver
  flows: []
  scope: webhooks:write
- description: Read scan history
  flows: []
  scope: scans:read
- description: Used by Passlet Scanner devices to record scans; integrations only need scans:read
  flows: []
  scope: scans:write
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
  scope: offline_access
slug: passlet-io-scopes
source_filename: passlet-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.passlet.io/developers/access-tokens.md\n- https://mcp.passlet.io/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.passlet.io/developers/access-tokens\nnote: REST access tokens (plt_) carry these scopes; the spec lists each operation's requirement as\n  x-required-scopes. The MCP server's OAuth authorization server advertises templates:read,\n  templates:write, passes:read and passes:write plus openid, profile, email and offline_access.\nscopes:\n- name: passes:read\n  description: Read passes\n  surfaces: [rest, mcp]\n- name: passes:write\n  description: Issue, update, upgrade, and void passes; manage links\n  surfaces: [rest, mcp]\n- name: pass-notifications:read\n  description: Read pass notifications and delivery status\n  surfaces: [rest]\n- name: pass-notifications:write\n  description: Send, schedule, and cancel pass notifications\n  surfaces: [rest]\n- name: templates:read\n  description:\
  \ Read templates and template versions\n  surfaces: [rest, mcp]\n- name: templates:write\n  description: Create and edit pass templates (MCP OAuth scope; named \"Create and edit pass templates\" in the AI assistants docs)\n  surfaces: [mcp]\n- name: webhooks:read\n  description: Read webhook endpoints and deliveries\n  surfaces: [rest]\n- name: webhooks:write\n  description: Manage webhook endpoints, redeliver\n  surfaces: [rest]\n- name: scans:read\n  description: Read scan history\n  surfaces: [rest]\n- name: scans:write\n  description: Used by Passlet Scanner devices to record scans; integrations only need scans:read\n  surfaces: [rest]\n- name: openid\n  surfaces: [mcp]\n- name: profile\n  surfaces: [mcp]\n- name: email\n  surfaces: [mcp]\n- name: offline_access\n  surfaces: [mcp]\n"
source_yaml_url: https://artifacts.apis.io/passlet-io/scopes/passlet-io-scopes.yml
summary_line: 14 scopes
tags:
- Company
- Apple Wallet
- Google Wallet
- Digital Passes
- Loyalty
- Ticketing
- Webhook
- MCP
token_bound: false
token_urls: []
---
