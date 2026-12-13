---
api_specs:
- filename: endpointblank-agent-oauth-api-openapi.yml
  format: yaml
  label: Bengal Technologies Agent Oauth API
  slug: endpointblank-agent-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endpointblank/openapi/endpointblank-agent-oauth-api-openapi.yml
- filename: endpointblank-api-packages-api-openapi.yml
  format: yaml
  label: Bengal Technologies Api Packages API
  slug: endpointblank-api-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endpointblank/openapi/endpointblank-api-packages-api-openapi.yml
- filename: endpointblank-applications-api-openapi.yml
  format: yaml
  label: Bengal Technologies Applications API
  slug: endpointblank-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endpointblank/openapi/endpointblank-applications-api-openapi.yml
- filename: endpointblank-authorize-api-openapi.yml
  format: yaml
  label: Bengal Technologies Authorize API
  slug: endpointblank-authorize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endpointblank/openapi/endpointblank-authorize-api-openapi.yml
- filename: endpointblank-callback-api-openapi.yml
  format: yaml
  label: Bengal Technologies Callback API
  slug: endpointblank-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endpointblank/openapi/endpointblank-callback-api-openapi.yml
- filename: endpointblank-clients-api-openapi.yml
  format: yaml
  label: Bengal Technologies Clients API
  slug: endpointblank-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endpointblank/openapi/endpointblank-clients-api-openapi.yml
- filename: endpointblank-credentials-api-openapi.yml
  format: yaml
  label: Bengal Technologies Credentials API
  slug: endpointblank-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endpointblank/openapi/endpointblank-credentials-api-openapi.yml
- filename: endpointblank-endpoints-api-openapi.yml
  format: yaml
  label: Bengal Technologies Endpoints API
  slug: endpointblank-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endpointblank/openapi/endpointblank-endpoints-api-openapi.yml
- filename: endpointblank-environments-api-openapi.yml
  format: yaml
  label: Bengal Technologies Environments API
  slug: endpointblank-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endpointblank/openapi/endpointblank-environments-api-openapi.yml
- filename: endpointblank-organization-api-openapi.yml
  format: yaml
  label: Bengal Technologies Organization API
  slug: endpointblank-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endpointblank/openapi/endpointblank-organization-api-openapi.yml
- filename: endpointblank-well-known-api-openapi.yml
  format: yaml
  label: Bengal Technologies .well Known API
  slug: endpointblank-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/endpointblank/openapi/endpointblank-well-known-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Bengal Technologies Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Bengal Technologies publishes 1 OAuth 2.0 scope via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Bengal Technologies API on a user''s behalf.


  Tokens are issued from https://app.endpointblank.com/agent-oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Bengal Technologies
provider_slug: endpointblank
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: https://app.endpointblank.com/agent-oauth/token
  name: Token_endpoint
  source: openapi/endpointblank-openapi-generated.yml
scope_count: 1
scope_names:
- default
scopes:
- description: ''
  flows: []
  scope: default
slug: endpointblank-scopes
source_filename: endpointblank-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-10-16'\nmethod: derived\nsource: openapi/endpointblank-openapi-generated.yml\nschemes:\n- name: Token_endpoint\n  source: openapi/endpointblank-openapi-generated.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://app.endpointblank.com/agent-oauth/token\nscopes:\n  - default\n"
source_yaml_url: https://artifacts.apis.io/endpointblank/scopes/endpointblank-scopes.yml
summary_line: 1 scope · clientCredentials
tags:
- Company
- API Management
- Versioning
- Authentication
- Monitoring
token_bound: false
token_urls:
- https://app.endpointblank.com/agent-oauth/token
---
