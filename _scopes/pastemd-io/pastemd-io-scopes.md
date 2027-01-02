---
api_specs:
- filename: pastemd-io-openapi-generated.yml
  format: yaml
  label: PasteMD REST API
  slug: pastemd-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pastemd-io/openapi/_ae-authored/pastemd-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://pastemd.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: PasteMD Scopes
name_suffix: OAuth Scopes
note: The REST API uses a dashboard API key as a bearer token and documents no scopes.
oauth_evidence: true
overview: 'PasteMD publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PasteMD API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PasteMD
provider_slug: pastemd-io
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: Read scope for the MCP server (name published in protected-resource and authorization-server metadata; the provider publishes no description)
  flows: []
  scope: mcp:read
- description: Write scope for the MCP server (name published in protected-resource and authorization-server metadata; the provider publishes no description)
  flows: []
  scope: mcp:write
slug: pastemd-io-scopes
source_filename: pastemd-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://api.pastemd.io/.well-known/oauth-protected-resource\nname: PasteMD OAuth scopes\ndocs: https://pastemd.io/mcp\napplies_to: https://api.pastemd.io/mcp\nscopes:\n  - name: mcp:read\n    description: Read scope for the MCP server (name published in protected-resource and authorization-server metadata; the provider publishes no description)\n  - name: mcp:write\n    description: Write scope for the MCP server (name published in protected-resource and authorization-server metadata; the provider publishes no description)\nnote: The REST API uses a dashboard API key as a bearer token and documents no scopes.\n"
source_yaml_url: https://artifacts.apis.io/pastemd-io/scopes/pastemd-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Markdown
- Documents
- Document Sharing
- Collaboration
- MCP
- Artificial Intelligence
- Developer Tools
token_bound: false
token_urls: []
---
