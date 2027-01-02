---
authorization_urls: []
description: ''
docs: https://shilpa.nearia.io/security
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Nearia Scopes
name_suffix: OAuth Scopes
note: The security page states token access is limited to reading design documents and tasks and updating tasks; it does not map these to scope names.
oauth_evidence: true
overview: 'Nearia publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Nearia API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Nearia
provider_slug: nearia-io
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: ''
  flows: []
  scope: read
- description: ''
  flows: []
  scope: write
slug: nearia-io-scopes
source_filename: nearia-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://shilpa.nearia.io/.well-known/oauth-authorization-server\n- https://shilpa.nearia.io/.well-known/oauth-protected-resource/mcp\ndocs: https://shilpa.nearia.io/security\nscopes:\n- name: read\n  description: null\n  note: advertised in scopes_supported; no published description\n- name: write\n  description: null\n  note: advertised in scopes_supported; no published description\nnote: The security page states token access is limited to reading design documents and tasks and updating tasks; it does not map these to scope names.\n"
source_yaml_url: https://artifacts.apis.io/nearia-io/scopes/nearia-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Project Management
- Software Agencies
- Requirements
- Invoicing
- MCP
- OAuth
- Artificial Intelligence
- Japan
- Developer Tools
token_bound: false
token_urls: []
---
