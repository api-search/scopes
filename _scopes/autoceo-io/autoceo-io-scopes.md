---
authorization_urls: []
description: ''
docs: https://autoceo.io/connect
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: AutoCEO Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'AutoCEO publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AutoCEO API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AutoCEO
provider_slug: autoceo-io
schemes: []
scope_count: 2
scope_names:
- autoceo.mcp
- offline_access
scopes:
- description: Published in scopes_supported of both metadata documents; grants MCP tool access to the workspace the user selects at sign-in (per /connect).
  flows: []
  scope: autoceo.mcp
- description: Published in scopes_supported; refresh_token grant is supported.
  flows: []
  scope: offline_access
slug: autoceo-io-scopes
source_filename: autoceo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: AutoCEO OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource:\n- https://autoceo.io/.well-known/oauth-protected-resource\n- https://autoceo.io/.well-known/oauth-authorization-server\ndocs: https://autoceo.io/connect\nscopes:\n- name: autoceo.mcp\n  description: Published in scopes_supported of both metadata documents; grants MCP tool access to the workspace the user selects at sign-in (per /connect).\n- name: offline_access\n  description: Published in scopes_supported; refresh_token grant is supported.\n"
source_yaml_url: https://artifacts.apis.io/autoceo-io/scopes/autoceo-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- AI Agents
- Small Business
- Business Automation
- CRM
- MCP
- Marketing
- Booking
- Invoicing
token_bound: false
token_urls: []
---
