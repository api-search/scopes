---
authorization_urls: []
description: QueryPanel does not publish a scopes reference. The JWT and React SDK docs show scopes as an optional claim on server-minted tenant JWTs ("Optional userId and scopes further limit what the embed can do") and use two example values. These are the only scope strings published; the full set is undocumented. MCP OAuth scopes are not documented.
docs: https://querypanel.io/docs/jwt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: QueryPanel Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'QueryPanel publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the QueryPanel API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: QueryPanel
provider_slug: querypanel-io
schemes:
- name: tenantJwt
  notes: scopes claim in an RS256 JWT minted by createJwt(); not OAuth2
  type: http
scope_count: 2
scope_names:
- dashboards:read
- charts:read
scopes:
- description: Shown in the createJwt() example; meaning not further documented.
  flows: []
  scope: dashboards:read
- description: Shown in the createJwt() example; meaning not further documented.
  flows: []
  scope: charts:read
slug: querypanel-io-scopes
source_filename: querypanel-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://querypanel.io/docs/jwt\ndocs: https://querypanel.io/docs/jwt\ndescription: QueryPanel does not publish a scopes reference. The JWT and React SDK docs show scopes as an optional claim on\n  server-minted tenant JWTs (\"Optional userId and scopes further limit what the embed can do\") and use two example values.\n  These are the only scope strings published; the full set is undocumented. MCP OAuth scopes are not documented.\nschemes:\n- name: tenantJwt\n  type: http\n  notes: scopes claim in an RS256 JWT minted by createJwt(); not OAuth2\nscopes:\n- scope: dashboards:read\n  description: Shown in the createJwt() example; meaning not further documented.\n  schemes:\n  - tenantJwt\n- scope: charts:read\n  description: Shown in the createJwt() example; meaning not further documented.\n  schemes:\n  - tenantJwt\n"
source_yaml_url: https://artifacts.apis.io/querypanel-io/scopes/querypanel-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Embedded Analytics
- Analytics
- Artificial Intelligence
- Text To SQL
- SaaS
- Multi-Tenant
- SDK
- MCP
- Dashboards
token_bound: false
token_urls: []
---
