---
api_specs:
- filename: docnexus-ai-provider-profile-v2-api-openapi.yml
  format: yaml
  label: DocNexus Provider Profile v2 API
  slug: docnexus-ai-provider-profile-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-profile-v2-api-openapi.yml
- filename: docnexus-ai-provider-profile-v3-api-openapi.yml
  format: yaml
  label: DocNexus Provider Profile v3 API
  slug: docnexus-ai-provider-profile-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-profile-v3-api-openapi.yml
- filename: docnexus-ai-provider-search-v2-api-openapi.yml
  format: yaml
  label: DocNexus Provider Search v2 API
  slug: docnexus-ai-provider-search-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-search-v2-api-openapi.yml
- filename: docnexus-ai-provider-search-v3-api-openapi.yml
  format: yaml
  label: DocNexus Provider Search v3 API
  slug: docnexus-ai-provider-search-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-search-v3-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: DocNexus Scopes
name_suffix: OAuth Scopes
note: The REST OpenAPI declares no oauth2 scheme. These are the scopes_supported advertised by the MCP server's RFC 9728 protected-resource metadata (GET, 200). They are standard OIDC scopes; no product-specific permission scopes are published, and access is whatever the signed-in DocNexus account already has.
oauth_evidence: true
overview: 'DocNexus publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the DocNexus API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: DocNexus
provider_slug: docnexus-ai
schemes: []
scope_count: 4
scope_names:
- openid
- email
- profile
- offline_access
scopes:
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: User email claim.
  flows: []
  scope: email
- description: User profile claims.
  flows: []
  scope: profile
- description: Refresh token issuance.
  flows: []
  scope: offline_access
slug: docnexus-ai-scopes
source_filename: docnexus-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.docnexus.ai/.well-known/oauth-protected-resource\nnote: The REST OpenAPI declares no oauth2 scheme. These are the scopes_supported advertised by the MCP server's RFC 9728 protected-resource metadata (GET, 200). They are standard OIDC scopes; no product-specific permission scopes are published, and access is whatever the signed-in DocNexus account already has.\napplies_to: https://mcp.docnexus.ai/mcp\nscopes:\n- name: openid\n  description: OpenID Connect sign-in.\n- name: email\n  description: User email claim.\n- name: profile\n  description: User profile claims.\n- name: offline_access\n  description: Refresh token issuance.\n"
source_yaml_url: https://artifacts.apis.io/docnexus-ai/scopes/docnexus-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Healthcare
- Life Sciences
- Real-World Data
- Artificial Intelligence
- Healthcare Providers
- Claims Data
- MCP
token_bound: false
token_urls: []
---
