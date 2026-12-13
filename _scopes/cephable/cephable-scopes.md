---
api_specs:
- filename: cephable-agent-api-openapi.yml
  format: yaml
  label: Cephable Agent API
  slug: cephable-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-agent-api-openapi.yml
- filename: cephable-authentication-api-openapi.yml
  format: yaml
  label: Cephable Authentication API
  slug: cephable-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-authentication-api-openapi.yml
- filename: cephable-clientapplication-api-openapi.yml
  format: yaml
  label: Cephable Client Application API
  slug: cephable-clientapplication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-clientapplication-api-openapi.yml
- filename: cephable-clientonboarding-api-openapi.yml
  format: yaml
  label: Cephable Client Onboarding API
  slug: cephable-clientonboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-clientonboarding-api-openapi.yml
- filename: cephable-config-api-openapi.yml
  format: yaml
  label: Cephable Config API
  slug: cephable-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-config-api-openapi.yml
- filename: cephable-device-api-openapi.yml
  format: yaml
  label: Cephable Device API
  slug: cephable-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-device-api-openapi.yml
- filename: cephable-devicecommand-api-openapi.yml
  format: yaml
  label: Cephable Device Command API
  slug: cephable-devicecommand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-devicecommand-api-openapi.yml
- filename: cephable-deviceprofile-api-openapi.yml
  format: yaml
  label: Cephable Device Profile API
  slug: cephable-deviceprofile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-deviceprofile-api-openapi.yml
- filename: cephable-license-api-openapi.yml
  format: yaml
  label: Cephable License API
  slug: cephable-license-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-license-api-openapi.yml
- filename: cephable-mcpserver-api-openapi.yml
  format: yaml
  label: Cephable MCP Server API
  slug: cephable-mcpserver-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-mcpserver-api-openapi.yml
- filename: cephable-modelreference-api-openapi.yml
  format: yaml
  label: Cephable Model Reference API
  slug: cephable-modelreference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-modelreference-api-openapi.yml
- filename: cephable-organization-api-openapi.yml
  format: yaml
  label: Cephable Organization API
  slug: cephable-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-organization-api-openapi.yml
- filename: cephable-organizationscim-api-openapi.yml
  format: yaml
  label: Cephable Organization SCIM API
  slug: cephable-organizationscim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-organizationscim-api-openapi.yml
- filename: cephable-scim-api-openapi.yml
  format: yaml
  label: Cephable SCIM API
  slug: cephable-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-scim-api-openapi.yml
- filename: cephable-scope-api-openapi.yml
  format: yaml
  label: Cephable Scope API
  slug: cephable-scope-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-scope-api-openapi.yml
- filename: cephable-skill-api-openapi.yml
  format: yaml
  label: Cephable Skill API
  slug: cephable-skill-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-skill-api-openapi.yml
- filename: cephable-systemnotifications-api-openapi.yml
  format: yaml
  label: Cephable System Notifications API
  slug: cephable-systemnotifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-systemnotifications-api-openapi.yml
- filename: cephable-user-api-openapi.yml
  format: yaml
  label: Cephable User API
  slug: cephable-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-user-api-openapi.yml
- filename: cephable-health-check-api-openapi.yml
  format: yaml
  label: Cephable Health Check API
  slug: cephable-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cephable/openapi/cephable-health-check-api-openapi.yml
authorization_urls:
- https://services.cephable.com/signin
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: Cephable Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Cephable uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://services.cephable.com/signin/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Cephable
provider_slug: cephable
schemes:
- description: Password based login
  flows:
  - authorizationUrl: https://services.cephable.com/signin
    flow: authorizationCode
    tokenUrl: https://services.cephable.com/signin/token
  name: OAuth2
  source: openapi/cephable-openapi.yml
scope_count: 0
scope_names: []
scopes: []
slug: cephable-scopes
source_filename: cephable-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: none\nsource: openapi/cephable-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/cephable-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://services.cephable.com/signin\n    tokenUrl: https://services.cephable.com/signin/token\n  description: Password based login\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/cephable/scopes/cephable-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Company
- Artificial Intelligence
- Productivity
- On-Device
- Automation
token_bound: false
token_urls:
- https://services.cephable.com/signin/token
---
