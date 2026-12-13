---
api_specs:
- filename: wavelengthflow-com-account-api-openapi.yml
  format: yaml
  label: Wavelength Account API
  slug: wavelengthflow-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-account-api-openapi.yml
- filename: wavelengthflow-com-ai-api-openapi.yml
  format: yaml
  label: Wavelength AI API
  slug: wavelengthflow-com-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-ai-api-openapi.yml
- filename: wavelengthflow-com-flows-api-openapi.yml
  format: yaml
  label: Wavelength Flows API
  slug: wavelengthflow-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-flows-api-openapi.yml
- filename: wavelengthflow-com-mpp-api-openapi.yml
  format: yaml
  label: Wavelength Mpp API
  slug: wavelengthflow-com-mpp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-mpp-api-openapi.yml
- filename: wavelengthflow-com-organization-api-openapi.yml
  format: yaml
  label: Wavelength Organization API
  slug: wavelengthflow-com-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-organization-api-openapi.yml
- filename: wavelengthflow-com-sharing-api-openapi.yml
  format: yaml
  label: Wavelength Sharing API
  slug: wavelengthflow-com-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wavelengthflow-com/openapi/wavelengthflow-com-sharing-api-openapi.yml
authorization_urls:
- https://mcp.wavelengthflow.com/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Wavelength Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Wavelength publishes 1 OAuth 2.0 scope via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Wavelength API on a user''s behalf.


  Tokens are issued from https://mcp.wavelengthflow.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Wavelength
provider_slug: wavelengthflow-com
schemes:
- description: Wavelength account sign-in for agents (OAuth or auth.md registration).
  flows:
  - authorizationUrl: https://mcp.wavelengthflow.com/authorize
    flow: authorizationCode
    tokenUrl: https://mcp.wavelengthflow.com/token
  name: agentOAuth
  source: openapi/wavelengthflow-com-openapi.json
scope_count: 1
scope_names:
- flows
scopes:
- description: Use the Wavelength account
  flows:
  - authorizationCode
  scope: flows
slug: wavelengthflow-com-scopes
source_filename: wavelengthflow-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: derived\nsource: openapi/wavelengthflow-com-openapi.json\nschemes:\n- name: agentOAuth\n  source: openapi/wavelengthflow-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.wavelengthflow.com/authorize\n    tokenUrl: https://mcp.wavelengthflow.com/token\n  description: Wavelength account sign-in for agents (OAuth or auth.md registration).\nscopes:\n- scope: flows\n  description: Use the Wavelength account\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/wavelengthflow-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/wavelengthflow-com/scopes/wavelengthflow-com-scopes.yml
summary_line: 1 scope · authorizationCode
tags:
- Voice to Diagram
- Process Mapping
- Sales Engineering
- solution architecture
- Integration
- Workflow Automation
token_bound: false
token_urls:
- https://mcp.wavelengthflow.com/token
---
