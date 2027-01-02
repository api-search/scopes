---
api_specs:
- filename: arbiter-sa-openapi-generated.yml
  format: yaml
  label: Ahkam Knowledge REST API
  slug: ahkam-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arbiter-sa/openapi/_ae-authored/arbiter-sa-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://ahkam.arbiter.sa/developers
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Arbiter Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Arbiter publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Arbiter API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Arbiter
provider_slug: arbiter-sa
schemes: []
scope_count: 2
scope_names:
- ahkam
- statutes
scopes:
- description: Access to the Ahkam MCP server with an Ahkam account (scopes_supported in the protected resource metadata).
  flows: []
  scope: ahkam
- description: Access to the Saudi Law Portal MCP server with a law.arbiter.sa member account.
  flows: []
  scope: statutes
slug: arbiter-sa-scopes
source_filename: arbiter-sa-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.ahkam.arbiter.sa/.well-known/oauth-protected-resource\n- https://mcp.law.arbiter.sa/.well-known/oauth-protected-resource\nscopes:\n- name: ahkam\n  resource: https://mcp.ahkam.arbiter.sa/mcp\n  description: Access to the Ahkam MCP server with an Ahkam account (scopes_supported in the protected resource metadata).\n- name: statutes\n  resource: https://mcp.law.arbiter.sa/mcp\n  description: Access to the Saudi Law Portal MCP server with a law.arbiter.sa member account.\ndocs: https://ahkam.arbiter.sa/developers\n"
source_yaml_url: https://artifacts.apis.io/arbiter-sa/scopes/arbiter-sa-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Legal
- Legal Research
- Court Rulings
- Saudi Arabia
- MCP
- Artificial Intelligence
- Regulations
token_bound: false
token_urls: []
---
