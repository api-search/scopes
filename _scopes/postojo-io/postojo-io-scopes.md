---
api_specs:
- filename: postojo-io-openapi-generated.yml
  format: yaml
  label: Postojo Developer API
  slug: postojo-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postojo-io/openapi/_ae-authored/postojo-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Postojo Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Postojo publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Postojo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Postojo
provider_slug: postojo-io
schemes: []
scope_count: 2
scope_names:
- postojo.read
- postojo.generate
scopes:
- description: Read access (scope advertised in scopes_supported; descriptions are not published).
  flows: []
  scope: postojo.read
- description: Generation access (scope advertised in scopes_supported; descriptions are not published). The MCP page states paid creation is off unless the member turns it on and sets a credit limit for the connection.
  flows: []
  scope: postojo.generate
slug: postojo-io-scopes
source_filename: postojo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Postojo OAuth scopes\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://postojo.io/.well-known/oauth-authorization-server and https://mcp.postojo.io/.well-known/oauth-protected-resource\napplies_to: Postojo MCP Server (https://mcp.postojo.io/mcp); the Developer API uses API keys, not OAuth scopes\nscopes:\n- name: postojo.read\n  description: Read access (scope advertised in scopes_supported; descriptions are not published).\n- name: postojo.generate\n  description: Generation access (scope advertised in scopes_supported; descriptions are not published). The MCP page states\n    paid creation is off unless the member turns it on and sets a credit limit for the connection.\n"
source_yaml_url: https://artifacts.apis.io/postojo-io/scopes/postojo-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Artificial Intelligence
- Generative AI
- Video Generation
- Image Generation
- Audio
- 3D Models
- MCP
- Media
- Creators
token_bound: false
token_urls: []
---
