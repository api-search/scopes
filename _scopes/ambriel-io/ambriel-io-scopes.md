---
api_specs:
- filename: ambriel-io-aml-api-openapi.yml
  format: yaml
  label: Ambriel Aml API
  slug: ambriel-io-aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-aml-api-openapi.yml
- filename: ambriel-io-fraud-api-openapi.yml
  format: yaml
  label: Ambriel Fraud API
  slug: ambriel-io-fraud-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-fraud-api-openapi.yml
- filename: ambriel-io-kyb-api-openapi.yml
  format: yaml
  label: Ambriel Kyb API
  slug: ambriel-io-kyb-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-kyb-api-openapi.yml
- filename: ambriel-io-kyc-api-openapi.yml
  format: yaml
  label: Ambriel Kyc API
  slug: ambriel-io-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-kyc-api-openapi.yml
- filename: ambriel-io-lookup-api-api-openapi.yml
  format: yaml
  label: Ambriel Lookup API
  slug: ambriel-io-lookup-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ambriel-io/openapi/ambriel-io-lookup-api-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.ambriel.io/docs/ui/agents
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Ambriel Scopes
name_suffix: OAuth Scopes
note: The REST API (api.ambriel.io) uses an x-api-key header, not OAuth; OAuth applies to the MCP server only.
oauth_evidence: true
overview: 'Ambriel publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ambriel API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ambriel
provider_slug: ambriel-io
schemes: []
scope_count: 1
scope_names:
- mcp:use
scopes:
- description: 'Only scope advertised in scopes_supported by the MCP protected-resource metadata. Docs: tokens are scoped to the user and org, so agents inherit exactly the user permissions.'
  flows: []
  scope: mcp:use
slug: ambriel-io-scopes
source_filename: ambriel-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.ambriel.io/.well-known/oauth-protected-resource/compliance\n- https://mcp.ambriel.io/.well-known/oauth-authorization-server\ndocs: https://docs.ambriel.io/docs/ui/agents\nscopes:\n- name: mcp:use\n  surface: MCP server https://mcp.ambriel.io/compliance\n  description: 'Only scope advertised in scopes_supported by the MCP protected-resource metadata. Docs: tokens are scoped to the user and org, so agents inherit exactly the user permissions.'\nnote: The REST API (api.ambriel.io) uses an x-api-key header, not OAuth; OAuth applies to the MCP server only.\n"
source_yaml_url: https://artifacts.apis.io/ambriel-io/scopes/ambriel-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Fraud Prevention
- AML
- KYC
- KYB
- Identity Verification
- Compliance
- Sanctions Screening
- MCP
token_bound: false
token_urls: []
---
