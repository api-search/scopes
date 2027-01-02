---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Ontra Mobility Scopes
name_suffix: OAuth Scopes
note: Scope names only; the provider publishes no descriptions for them.
oauth_evidence: true
overview: 'Ontra Mobility publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ontra Mobility API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ontra Mobility
provider_slug: ontra-mobility
schemes: []
scope_count: 4
scope_names:
- ontra:read
- ontra:write
- openid
- offline_access
scopes:
- description: ''
  flows: []
  scope: ontra:read
- description: ''
  flows: []
  scope: ontra:write
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: offline_access
slug: ontra-mobility-scopes
source_filename: ontra-mobility-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://www.ontramobility.com/.well-known/oauth-protected-resource\n- https://www.ontramobility.com/.well-known/oauth-authorization-server/api/oauth\nscopes:\n- name: ontra:read\n  source: oauth-protected-resource scopes_supported\n  resource: https://www.ontramobility.com/api/mcp/v1\n- name: ontra:write\n  source: oauth-protected-resource scopes_supported\n  resource: https://www.ontramobility.com/api/mcp/v1\n- name: openid\n  source: authorization-server scopes_supported\n- name: offline_access\n  source: authorization-server scopes_supported\ndocs: null\nnote: Scope names only; the provider publishes no descriptions for them.\n"
source_yaml_url: https://artifacts.apis.io/ontra-mobility/scopes/ontra-mobility-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Transit
- Transportation Planning
- Public Transit
- Mobility
- GTFS
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
