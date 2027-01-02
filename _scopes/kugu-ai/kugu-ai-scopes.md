---
api_specs:
- filename: kugu-ai-billing-api-openapi.yml
  format: yaml
  label: Kugu Billing API
  slug: kugu-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-billing-api-openapi.yml
- filename: kugu-ai-generations-api-openapi.yml
  format: yaml
  label: Kugu Generations API
  slug: kugu-ai-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-generations-api-openapi.yml
- filename: kugu-ai-health-api-openapi.yml
  format: yaml
  label: Kugu Health API
  slug: kugu-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-health-api-openapi.yml
- filename: kugu-ai-keys-api-openapi.yml
  format: yaml
  label: Kugu Keys API
  slug: kugu-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-keys-api-openapi.yml
- filename: kugu-ai-usage-api-openapi.yml
  format: yaml
  label: Kugu Usage API
  slug: kugu-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-usage-api-openapi.yml
- filename: kugu-ai-well-known-api-openapi.yml
  format: yaml
  label: Kugu .well Known API
  slug: kugu-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-well-known-api-openapi.yml
authorization_urls: []
description: ''
docs: https://kugu.ai/developers/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Kugu Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Kugu publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Kugu API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Kugu
provider_slug: kugu-ai
schemes: []
scope_count: 1
scope_names:
- live
scopes:
- description: Advertised in scopes_supported by the authorization server and the MCP protected-resource document; authorizes live (paid) keys for MCP generation.
  flows: []
  scope: live
slug: kugu-ai-scopes
source_filename: kugu-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Kugu OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://kugu.ai/.well-known/oauth-authorization-server\n- https://kugu.ai/.well-known/oauth-protected-resource\ndocs: https://kugu.ai/developers/mcp/\nauthorization_server: https://kugu.ai\nscopes:\n- name: live\n  description: Advertised in scopes_supported by the authorization server and the MCP protected-resource document; authorizes live (paid) keys for MCP generation.\n"
source_yaml_url: https://artifacts.apis.io/kugu-ai/scopes/kugu-ai-scopes.yml
summary_line: 1 scope
tags:
- Company
- App Store
- Screenshots
- App Store Optimization
- Mobile App
- Image Generation
- Design
- MCP
- Artificial Intelligence
token_bound: false
token_urls: []
---
