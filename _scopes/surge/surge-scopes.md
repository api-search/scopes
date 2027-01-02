---
api_specs:
- filename: surge-accounts-api-openapi.yml
  format: yaml
  label: Surge Accounts API
  slug: surge-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-accounts-api-openapi.yml
- filename: surge-audiences-api-openapi.yml
  format: yaml
  label: Surge Audiences API
  slug: surge-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-audiences-api-openapi.yml
- filename: surge-blasts-api-openapi.yml
  format: yaml
  label: Surge Blasts API
  slug: surge-blasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-blasts-api-openapi.yml
- filename: surge-blocked-contacts-api-openapi.yml
  format: yaml
  label: Surge Blocked contacts API
  slug: surge-blocked-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-blocked-contacts-api-openapi.yml
- filename: surge-campaigns-api-openapi.yml
  format: yaml
  label: Surge Campaigns API
  slug: surge-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-campaigns-api-openapi.yml
- filename: surge-contacts-api-openapi.yml
  format: yaml
  label: Surge Contacts API
  slug: surge-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-contacts-api-openapi.yml
- filename: surge-messages-api-openapi.yml
  format: yaml
  label: Surge Messages API
  slug: surge-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-messages-api-openapi.yml
- filename: surge-phone-numbers-api-openapi.yml
  format: yaml
  label: Surge Phone numbers API
  slug: surge-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-phone-numbers-api-openapi.yml
- filename: surge-recordings-api-openapi.yml
  format: yaml
  label: Surge Recordings API
  slug: surge-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-recordings-api-openapi.yml
- filename: surge-tokens-api-openapi.yml
  format: yaml
  label: Surge Tokens API
  slug: surge-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-tokens-api-openapi.yml
- filename: surge-toll-free-campaigns-api-openapi.yml
  format: yaml
  label: Surge Toll-Free Campaigns API
  slug: surge-toll-free-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-toll-free-campaigns-api-openapi.yml
- filename: surge-users-api-openapi.yml
  format: yaml
  label: Surge Users API
  slug: surge-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-users-api-openapi.yml
- filename: surge-verifications-api-openapi.yml
  format: yaml
  label: Surge Verifications API
  slug: surge-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surge/openapi/surge-verifications-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.surge.app/mcp-server/index.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Surge Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Surge publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Surge API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Surge
provider_slug: surge
schemes: []
scope_count: 2
scope_names:
- mcp
- offline_access
scopes:
- description: Access to the Surge MCP server resource (advertised in protected-resource and authorization-server metadata)
  flows: []
  scope: mcp
- description: Refresh tokens (advertised by the authorization server)
  flows: []
  scope: offline_access
slug: surge-scopes
source_filename: surge-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.surge.app/.well-known/oauth-protected-resource/mcp\n- https://hq.surge.app/.well-known/oauth-authorization-server\ndocs: https://docs.surge.app/mcp-server/index.md\nsurface: MCP server (https://mcp.surge.app/mcp); the REST API uses project API keys, not OAuth scopes\nscopes:\n- name: mcp\n  description: Access to the Surge MCP server resource (advertised in protected-resource and authorization-server metadata)\n- name: offline_access\n  description: Refresh tokens (advertised by the authorization server)\n"
source_yaml_url: https://artifacts.apis.io/surge/scopes/surge-scopes.yml
summary_line: 2 scopes
tags:
- Company
- SMS
- Messaging
- MMS
- Voice
- Telecommunications
- 10DLC
- Phone Verification
- MCP
token_bound: false
token_urls: []
---
