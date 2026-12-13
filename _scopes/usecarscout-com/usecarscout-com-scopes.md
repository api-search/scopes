---
api_specs:
- filename: usecarscout-com-market-api-openapi.yml
  format: yaml
  label: CarScout Market API
  slug: usecarscout-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecarscout-com/openapi/usecarscout-com-market-api-openapi.yml
- filename: usecarscout-com-mcp-api-openapi.yml
  format: yaml
  label: CarScout MCP API
  slug: usecarscout-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecarscout-com/openapi/usecarscout-com-mcp-api-openapi.yml
- filename: usecarscout-com-vin-api-openapi.yml
  format: yaml
  label: CarScout VIN API
  slug: usecarscout-com-vin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usecarscout-com/openapi/usecarscout-com-vin-api-openapi.yml
authorization_urls:
- https://clerk.usecarscout.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: CarScout Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'CarScout publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the CarScout API on a user''s behalf.


  Tokens are issued from https://clerk.usecarscout.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CarScout
provider_slug: usecarscout-com
schemes:
- description: OAuth 2.0 authorization code flow with PKCE, for the MCP account tools.
  flows:
  - authorizationUrl: https://clerk.usecarscout.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://clerk.usecarscout.com/oauth/token
  name: carscoutOAuth
  source: openapi/usecarscout-com-openapi.json
scope_count: 2
scope_names:
- carscout:read
- carscout:write
scopes:
- description: Read your scouts, alerts, and limits.
  flows:
  - authorizationCode
  scope: carscout:read
- description: Create, change, and delete scouts, dismiss alerts, and send feedback.
  flows:
  - authorizationCode
  scope: carscout:write
slug: usecarscout-com-scopes
source_filename: usecarscout-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/usecarscout-com-openapi.json\nschemes:\n- name: carscoutOAuth\n  source: openapi/usecarscout-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://clerk.usecarscout.com/oauth/authorize\n    tokenUrl: https://clerk.usecarscout.com/oauth/token\n  description: OAuth 2.0 authorization code flow with PKCE, for the MCP account tools.\nscopes:\n- scope: carscout:read\n  description: Read your scouts, alerts, and limits.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/usecarscout-com-openapi.json\n- scope: carscout:write\n  description: Create, change, and delete scouts, dismiss alerts, and send feedback.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/usecarscout-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/usecarscout-com/scopes/usecarscout-com-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Car Scout
- Used Cars
- Market Data
- Alerts
- Automotive
token_bound: false
token_urls:
- https://clerk.usecarscout.com/oauth/token
---
