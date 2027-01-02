---
authorization_urls: []
description: ''
docs: https://github.com/syntheticfi/plugins/blob/main/syntheticfi/README.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: SyntheticFi Scopes
name_suffix: OAuth Scopes
note: The MCP resource advertises only identity scopes; authorization-server metadata additionally lists public_metadata, private_metadata and offline_access (Clerk defaults). Data access is governed by advisor client permissions, not by scopes.
oauth_evidence: true
overview: 'SyntheticFi publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the SyntheticFi API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SyntheticFi
provider_slug: syntheticfi
schemes: []
scope_count: 3
scope_names:
- openid
- profile
- email
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Basic profile claims
  flows: []
  scope: profile
- description: Email claim
  flows: []
  scope: email
slug: syntheticfi-scopes
source_filename: syntheticfi-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://app.syntheticfi-ria.com/.well-known/oauth-protected-resource/api/mcp\n- https://app.syntheticfi-ria.com/.well-known/oauth-authorization-server\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n  advertised_by: protected-resource metadata\n- name: profile\n  description: Basic profile claims\n  advertised_by: protected-resource metadata\n- name: email\n  description: Email claim\n  advertised_by: protected-resource metadata\nnote: The MCP resource advertises only identity scopes; authorization-server metadata additionally lists public_metadata,\n  private_metadata and offline_access (Clerk defaults). Data access is governed by advisor client permissions, not\n  by scopes.\ndocs: https://github.com/syntheticfi/plugins/blob/main/syntheticfi/README.md\n"
source_yaml_url: https://artifacts.apis.io/syntheticfi/scopes/syntheticfi-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Fintech
- Lending
- Securities-Based Lending
- Box Spreads
- Wealth Management
- RIA
- MCP
token_bound: false
token_urls: []
---
