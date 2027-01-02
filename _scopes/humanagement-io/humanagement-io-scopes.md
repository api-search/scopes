---
authorization_urls: []
description: ''
docs: https://help.humanagement.io/articles/public/humanagement/details/18028
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Humanagement Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Humanagement publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Humanagement API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Humanagement
provider_slug: humanagement-io
schemes: []
scope_count: 2
scope_names:
- mcp
- offline_access
scopes:
- description: Access to the Humanagement MCP connector (scopes_supported in the protected-resource and authorization-server metadata; also named in the 401 WWW-Authenticate challenge). What a tool may do is further limited by the user's Humanagement role permissions.
  flows: []
  scope: mcp
- description: Refresh tokens (authorization server advertises refresh_token grant).
  flows: []
  scope: offline_access
slug: humanagement-io-scopes
source_filename: humanagement-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://mcp.humanagement.io/.well-known/oauth-authorization-server\n- https://mcp.humanagement.io/.well-known/oauth-protected-resource/mcp\ndocs: https://help.humanagement.io/articles/public/humanagement/details/18028\nscopes:\n- name: mcp\n  description: Access to the Humanagement MCP connector (scopes_supported in the protected-resource and authorization-server metadata; also named in the 401 WWW-Authenticate challenge). What a tool may do is further limited by the user's Humanagement role permissions.\n  resource: https://mcp.humanagement.io/mcp\n- name: offline_access\n  description: Refresh tokens (authorization server advertises refresh_token grant).\n  resource: https://mcp.humanagement.io\n"
source_yaml_url: https://artifacts.apis.io/humanagement-io/scopes/humanagement-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Employee Training
- Knowledge Management
- LMS
- Compliance
- Human Resources
- MCP
- Software-as-a-Service
token_bound: false
token_urls: []
---
