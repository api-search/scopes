---
authorization_urls: []
description: ''
docs: https://monjiro.io/en/edlmjihodrag
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Monjiro Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Monjiro publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Monjiro API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Monjiro
provider_slug: monjiro-io
schemes: []
scope_count: 2
scope_names:
- projects:read
- projects:write
scopes:
- description: 'Read only: list projects and pages, read page content, search, take page screenshots, read the writing guide, check translation status and read the AI chat question history.'
  flows: []
  scope: projects:read
- description: 'Read and edit: in addition to read, create projects, create/update/delete pages, add images, reorder the page tree, change page, translation, AI chat, theme and Google Analytics settings.'
  flows: []
  scope: projects:write
slug: monjiro-io-scopes
source_filename: monjiro-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://app.monjiro.io/.well-known/oauth-protected-resource/mcp\ndocs: https://monjiro.io/en/edlmjihodrag\nscopes:\n- name: projects:read\n  description: 'Read only: list projects and pages, read page content, search, take page screenshots, read the writing guide, check translation status and read the AI chat question history.'\n  evidence: scopes_supported in the protected-resource and authorization-server metadata; permission described on https://monjiro.io/en/edlmjihodrag\n- name: projects:write\n  description: 'Read and edit: in addition to read, create projects, create/update/delete pages, add images, reorder the page tree, change page, translation, AI chat, theme and Google Analytics settings.'\n  evidence: scopes_supported in the protected-resource and authorization-server metadata; permission described on https://monjiro.io/en/edlmjihodrag\n"
source_yaml_url: https://artifacts.apis.io/monjiro-io/scopes/monjiro-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Documentation
- Knowledge Base
- AI Chat
- MCP
- Help Center
- Developer Portal
- Japan
token_bound: false
token_urls: []
---
