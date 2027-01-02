---
api_specs:
- filename: bugsniffer-io-openapi-generated.yml
  format: yaml
  label: Bugsniffer Sniff Score API
  slug: bugsniffer-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsniffer-io/openapi/_ae-authored/bugsniffer-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://bugsniffer.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Bugsniffer Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Bugsniffer publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Bugsniffer API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Bugsniffer
provider_slug: bugsniffer-io
schemes: []
scope_count: 1
scope_names:
- watchdog:read
scopes:
- description: Read-only access to Watchdog data through the remote MCP server
  flows: []
  scope: watchdog:read
slug: bugsniffer-io-scopes
source_filename: bugsniffer-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Bugsniffer OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://bugsniffer.io/.well-known/oauth-protected-resource\ndocs: https://bugsniffer.io/mcp\nscopes:\n- name: watchdog:read\n  description: Read-only access to Watchdog data through the remote MCP server\n  resource: https://bugsniffer.io/api/mcp\n"
source_yaml_url: https://artifacts.apis.io/bugsniffer-io/scopes/bugsniffer-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Website Monitoring
- Uptime Monitoring
- QA Testing
- Web Testing
- MCP
- Developer Tools
token_bound: false
token_urls: []
---
