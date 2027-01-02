---
api_specs:
- filename: soh-cz-openapi.yml
  format: yaml
  label: SOH Rental API
  slug: soh-rental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/soh-cz/openapi/soh-cz-openapi.yml
authorization_urls:
- https://www.soh.cz/mcp/oauth/authorize
description: ''
docs: ''
flows:
- clientCredentials
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: SOH Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'SOH publishes 6 OAuth 2.0 scopes via the clientCredentials and authorizationCode flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the SOH API on a user''s behalf.


  Tokens are issued from https://www.soh.cz/mcp/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SOH
provider_slug: soh-cz
schemes:
- description: Explicitly provisioned server clients only. HTTP Basic client authentication, X-SOH-Service-Key and exact resource required. Ten-minute tokens; no refresh.
  flows:
  - flow: clientCredentials
    tokenUrl: https://www.soh.cz/mcp/oauth/token
  name: serviceOAuth
  source: openapi/soh-cz-openapi.yml
- description: Verified customer authorization. PKCE S256 and the exact REST resource are required. No client secret for public clients.
  flows:
  - authorizationUrl: https://www.soh.cz/mcp/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://www.soh.cz/mcp/oauth/token
  name: customerOAuth
  source: openapi/soh-cz-openapi.yml
scope_count: 6
scope_names:
- inquiries:read
- inquiries:submit
- inquiries:write
- service:inquiries:read
- service:inquiries:submit
- service:inquiries:write
scopes:
- description: Read your own inquiries
  flows:
  - authorizationCode
  scope: inquiries:read
- description: Submit the exact customer-approved inquiry
  flows:
  - authorizationCode
  scope: inquiries:submit
- description: Create and fully replace your drafts
  flows:
  - authorizationCode
  scope: inquiries:write
- description: Read this service inquiries
  flows:
  - clientCredentials
  scope: service:inquiries:read
- description: Submit an exact caller-approved snapshot
  flows:
  - clientCredentials
  scope: service:inquiries:submit
- description: Prepare and verify this service inquiries
  flows:
  - clientCredentials
  scope: service:inquiries:write
slug: soh-cz-scopes
source_filename: soh-cz-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: derived\nsource: openapi/soh-cz-openapi.yml\nschemes:\n- name: serviceOAuth\n  source: openapi/soh-cz-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://www.soh.cz/mcp/oauth/token\n  description: Explicitly provisioned server clients only. HTTP Basic client authentication,\n    X-SOH-Service-Key and exact resource required. Ten-minute tokens; no refresh.\n- name: customerOAuth\n  source: openapi/soh-cz-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.soh.cz/mcp/oauth/authorize\n    tokenUrl: https://www.soh.cz/mcp/oauth/token\n  description: Verified customer authorization. PKCE S256 and the exact REST resource are required.\n    No client secret for public clients.\nscopes:\n- scope: inquiries:read\n  description: Read your own inquiries\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/soh-cz-openapi.yml\n- scope: inquiries:submit\n  description: Submit the exact customer-approved\
  \ inquiry\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/soh-cz-openapi.yml\n- scope: inquiries:write\n  description: Create and fully replace your drafts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/soh-cz-openapi.yml\n- scope: service:inquiries:read\n  description: Read this service inquiries\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/soh-cz-openapi.yml\n- scope: service:inquiries:submit\n  description: Submit an exact caller-approved snapshot\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/soh-cz-openapi.yml\n- scope: service:inquiries:write\n  description: Prepare and verify this service inquiries\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/soh-cz-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/soh-cz/scopes/soh-cz-scopes.yml
summary_line: 6 scopes · clientCredentials/authorizationCode
tags:
- Company
- Equipment Rental
- Audio
- Lighting
- Event
- MCP
- Czech Republic
token_bound: false
token_urls:
- https://www.soh.cz/mcp/oauth/token
---
