---
api_specs:
- filename: qualitymax-io-postman-collection.json
  format: json
  label: QualityMax REST API
  slug: qualitymax-rest-api
  spec_type: Postman
  url: https://artifacts.apis.io/qualitymax-io/openapi/_original/qualitymax-io-postman-collection.json
authorization_urls: []
description: ''
docs: https://docs.qualitymax.io/quickstart-mcp.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: QualityMax Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'QualityMax publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the QualityMax API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: QualityMax
provider_slug: qualitymax-io
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: 'Read access to the hosted MCP server; docs say use `"scopes": "mcp:read"` alone "when you deliberately want reconnaissance-only" access.'
  flows: []
  scope: mcp:read
- description: Write access to the hosted MCP server (state-changing tools); requested together with mcp:read in the default configuration.
  flows: []
  scope: mcp:write
slug: qualitymax-io-scopes
source_filename: qualitymax-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.qualitymax.io/quickstart-mcp.md\ndocs: https://docs.qualitymax.io/quickstart-mcp.md\nscopes:\n- name: mcp:read\n  description: 'Read access to the hosted MCP server; docs say use `\"scopes\": \"mcp:read\"` alone \"when you deliberately want reconnaissance-only\" access.'\n- name: mcp:write\n  description: Write access to the hosted MCP server (state-changing tools); requested together with mcp:read in the default configuration.\n"
source_yaml_url: https://artifacts.apis.io/qualitymax-io/scopes/qualitymax-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Test Automation
- Playwright
- AI
- Quality Assurance
- Code Review
- MCP
- Developer Tools
token_bound: false
token_urls: []
---
