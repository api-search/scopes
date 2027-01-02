---
authorization_urls: []
description: ''
docs: https://docs.easybook.ai/assistants/getting-started/overview
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: EasyBook AI Scopes
name_suffix: OAuth Scopes
note: Scope names read from the authorization server metadata scopes_supported and each MCP resource's protected-resource metadata; the provider publishes no scope descriptions.
oauth_evidence: true
overview: 'EasyBook AI publishes 13 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the EasyBook AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: EasyBook AI
provider_slug: easybook-ai
schemes: []
scope_count: 13
scope_names:
- openid
- email
- profile
- bookings:read
- bookings:write
- calendar:read
- calendar:write
- appointments:read
- appointments:write
- clients:read
- clients:write
- business:read
- business:write
scopes:
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: bookings:read
- description: ''
  flows: []
  scope: bookings:write
- description: ''
  flows: []
  scope: calendar:read
- description: ''
  flows: []
  scope: calendar:write
- description: ''
  flows: []
  scope: appointments:read
- description: ''
  flows: []
  scope: appointments:write
- description: ''
  flows: []
  scope: clients:read
- description: ''
  flows: []
  scope: clients:write
- description: ''
  flows: []
  scope: business:read
- description: ''
  flows: []
  scope: business:write
slug: easybook-ai-scopes
source_filename: easybook-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://auth.easybook.ai/.well-known/oauth-authorization-server\n- https://mcp.easybook.ai/.well-known/oauth-protected-resource/mcp\n- https://mcp.easybook.ai/.well-known/oauth-protected-resource/business/mcp\ndocs: https://docs.easybook.ai/assistants/getting-started/overview\nscopes:\n- name: openid\n  resources: []\n- name: email\n  resources: []\n- name: profile\n  resources: []\n- name: bookings:read\n  resources:\n  - https://mcp.easybook.ai/mcp\n  - https://mcp.easybook.ai/business/mcp\n- name: bookings:write\n  resources:\n  - https://mcp.easybook.ai/mcp\n  - https://mcp.easybook.ai/business/mcp\n- name: calendar:read\n  resources:\n  - https://mcp.easybook.ai/mcp\n  - https://mcp.easybook.ai/business/mcp\n- name: calendar:write\n  resources: []\n- name: appointments:read\n  resources:\n  - https://mcp.easybook.ai/business/mcp\n- name: appointments:write\n  resources:\n  - https://mcp.easybook.ai/business/mcp\n- name:\
  \ clients:read\n  resources:\n  - https://mcp.easybook.ai/business/mcp\n- name: clients:write\n  resources:\n  - https://mcp.easybook.ai/business/mcp\n- name: business:read\n  resources:\n  - https://mcp.easybook.ai/business/mcp\n- name: business:write\n  resources:\n  - https://mcp.easybook.ai/business/mcp\nnote: Scope names read from the authorization server metadata scopes_supported and each MCP resource's protected-resource metadata; the provider publishes no scope descriptions.\n"
source_yaml_url: https://artifacts.apis.io/easybook-ai/scopes/easybook-ai-scopes.yml
summary_line: 13 scopes
tags:
- Company
- Appointment Booking
- Scheduling
- Beauty and Wellness
- MCP
- OAuth
- Albania
token_bound: false
token_urls: []
---
