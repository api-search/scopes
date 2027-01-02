---
api_specs:
- filename: usetell-dev-openapi-generated.yml
  format: yaml
  label: Tell REST API
  slug: tell-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usetell-dev/openapi/_ae-authored/usetell-dev-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://usetell.dev/docs
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Tell Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Tell publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tell API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tell
provider_slug: usetell-dev
schemes: []
scope_count: 1
scope_names:
- tell
scopes:
- description: Single scope advertised in scopes_supported by both the protected-resource and authorization-server metadata; grants the MCP client access to the signed-in Tell workspace.
  flows: []
  scope: tell
slug: usetell-dev-scopes
source_filename: usetell-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://usetell.dev/.well-known/oauth-protected-resource\n- https://usetell.dev/.well-known/oauth-authorization-server\ndocs: https://usetell.dev/docs\nscopes:\n- name: tell\n  description: Single scope advertised in scopes_supported by both the protected-resource and authorization-server metadata; grants the MCP client access to the signed-in Tell workspace.\n  resource: https://usetell.dev/mcp\n"
source_yaml_url: https://artifacts.apis.io/usetell-dev/scopes/usetell-dev-scopes.yml
summary_line: 1 scope
tags:
- Company
- Lead Enrichment
- Email Verification
- Sales
- Cold Email
- Buying Signals
- MCP
- Outreach
token_bound: false
token_urls: []
---
