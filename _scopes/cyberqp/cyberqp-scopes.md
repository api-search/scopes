---
api_specs:
- filename: cyberqp-account-api-openapi.yml
  format: yaml
  label: CyberQP Account API
  slug: cyberqp-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-account-api-openapi.yml
- filename: cyberqp-auth-api-openapi.yml
  format: yaml
  label: CyberQP Auth API
  slug: cyberqp-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-auth-api-openapi.yml
- filename: cyberqp-customer-api-openapi.yml
  format: yaml
  label: CyberQP Customer API
  slug: cyberqp-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-customer-api-openapi.yml
- filename: cyberqp-events-api-openapi.yml
  format: yaml
  label: CyberQP Events API
  slug: cyberqp-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-events-api-openapi.yml
- filename: cyberqp-identityverification-api-openapi.yml
  format: yaml
  label: CyberQP Identity Verification API
  slug: cyberqp-identityverification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-identityverification-api-openapi.yml
- filename: cyberqp-jit-api-openapi.yml
  format: yaml
  label: CyberQP Jit API
  slug: cyberqp-jit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-jit-api-openapi.yml
- filename: cyberqp-jit-policies-api-openapi.yml
  format: yaml
  label: CyberQP Jit Policies API
  slug: cyberqp-jit-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-jit-policies-api-openapi.yml
- filename: cyberqp-tenant-api-openapi.yml
  format: yaml
  label: CyberQP Tenant API
  slug: cyberqp-tenant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberqp/openapi/cyberqp-tenant-api-openapi.yml
authorization_urls:
- https://ca.cyberqp.com/oauth2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: CyberQP Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'CyberQP publishes 4 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the CyberQP API on a user''s behalf.


  Tokens are issued from https://ca.cyberqp.com/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CyberQP
provider_slug: cyberqp
schemes:
- flows:
  - authorizationUrl: https://ca.cyberqp.com/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://ca.cyberqp.com/oauth2/token
  name: oauth2
  source: openapi/cyberqp-openapi.yml
scope_count: 4
scope_names:
- customer
- offline_access
- password_rotation_write
- profile
scopes:
- description: customer
  flows:
  - authorizationCode
  scope: customer
- description: offline_access
  flows:
  - authorizationCode
  scope: offline_access
- description: password_rotation_write
  flows:
  - authorizationCode
  scope: password_rotation_write
- description: profile
  flows:
  - authorizationCode
  scope: profile
slug: cyberqp-scopes
source_filename: cyberqp-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: derived\nsource: openapi/cyberqp-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/cyberqp-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://ca.cyberqp.com/oauth2/auth\n    tokenUrl: https://ca.cyberqp.com/oauth2/token\nscopes:\n- scope: customer\n  description: customer\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/cyberqp-openapi.yml\n- scope: offline_access\n  description: offline_access\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/cyberqp-openapi.yml\n- scope: password_rotation_write\n  description: password_rotation_write\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/cyberqp-openapi.yml\n- scope: profile\n  description: profile\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/cyberqp-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/cyberqp/scopes/cyberqp-scopes.yml
summary_line: 4 scopes · authorizationCode
tags:
- Company
- Cybersecurity
- Privileged Access Management
- Identity And Access Management
- Managed Service Providers
- Just-In-Time Access
- Password Management
token_bound: false
token_urls:
- https://ca.cyberqp.com/oauth2/token
---
