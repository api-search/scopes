---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: BrandLife Scopes
name_suffix: OAuth Scopes
note: No scopes reference page is published; these are the scopes_supported values served by the provider's own discovery documents. No resource-level permission scopes are advertised.
oauth_evidence: true
overview: 'BrandLife publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BrandLife API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BrandLife
provider_slug: brandlife-io
schemes: []
scope_count: 2
scope_names:
- openid
- email
scopes:
- description: OpenID Connect sign-in (listed in scopes_supported of the protected-resource and authorization-server metadata).
  flows: []
  scope: openid
- description: Email address of the signed-in user (listed in scopes_supported).
  flows: []
  scope: email
slug: brandlife-io-scopes
source_filename: brandlife-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: BrandLife OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://app.brandlife.io/.well-known/oauth-protected-resource\nresource: https://app.brandlife.io/api/mcp\nscopes:\n  - name: openid\n    description: OpenID Connect sign-in (listed in scopes_supported of the protected-resource and authorization-server metadata).\n  - name: email\n    description: Email address of the signed-in user (listed in scopes_supported).\nnote: No scopes reference page is published; these are the scopes_supported values served by the provider's own discovery documents. No resource-level permission scopes are advertised.\n"
source_yaml_url: https://artifacts.apis.io/brandlife-io/scopes/brandlife-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Digital Asset Management
- Brand Management
- Marketing
- Artificial Intelligence
- MCP
token_bound: false
token_urls: []
---
