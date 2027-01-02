---
api_specs:
- filename: lookuplab-io-postman-collection.json
  format: json
  label: LookupLab API
  slug: lookuplab-api
  spec_type: Postman
  url: https://artifacts.apis.io/lookuplab-io/postman/lookuplab-io-postman-collection.json
authorization_urls: []
description: ''
docs: https://lookuplab.io/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: LookupLab Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'LookupLab publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the LookupLab API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LookupLab
provider_slug: lookuplab-io
schemes: []
scope_count: 1
scope_names:
- lookups:execute
scopes:
- description: Execute phone, email, IP and DNS lookups through the MCP server against the connected account's credits.
  flows: []
  scope: lookups:execute
slug: lookuplab-io-scopes
source_filename: lookuplab-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://lookuplab.io/.well-known/oauth-protected-resource\n- https://lookuplab.io/.well-known/oauth-authorization-server\ndocs: https://lookuplab.io/mcp/\nscopes:\n- name: lookups:execute\n  description: Execute phone, email, IP and DNS lookups through the MCP server against the connected account's credits.\n  applies_to: https://lookuplab.io/api/mcp\n"
source_yaml_url: https://artifacts.apis.io/lookuplab-io/scopes/lookuplab-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Phone Validation
- Carrier Lookup
- Email Verification
- IP Geolocation
- DNS
- MCP
- Lead Data Quality
token_bound: false
token_urls: []
---
