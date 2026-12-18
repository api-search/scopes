---
api_specs:
- filename: getcore-me-activity-api-openapi.yml
  format: yaml
  label: CORE Activity API
  slug: getcore-me-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-activity-api-openapi.yml
- filename: getcore-me-add-api-openapi.yml
  format: yaml
  label: CORE Add API
  slug: getcore-me-add-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-add-api-openapi.yml
- filename: getcore-me-conversations-api-openapi.yml
  format: yaml
  label: CORE Conversations API
  slug: getcore-me-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-conversations-api-openapi.yml
- filename: getcore-me-episodes-api-openapi.yml
  format: yaml
  label: CORE Episodes API
  slug: getcore-me-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-episodes-api-openapi.yml
- filename: getcore-me-ingestion-queue-api-openapi.yml
  format: yaml
  label: CORE Ingestion Queue API
  slug: getcore-me-ingestion-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-ingestion-queue-api-openapi.yml
- filename: getcore-me-ingestion-rules-api-openapi.yml
  format: yaml
  label: CORE Ingestion Rules API
  slug: getcore-me-ingestion-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-ingestion-rules-api-openapi.yml
- filename: getcore-me-integration-account-api-openapi.yml
  format: yaml
  label: CORE Integration Account API
  slug: getcore-me-integration-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-integration-account-api-openapi.yml
- filename: getcore-me-integrations-api-openapi.yml
  format: yaml
  label: CORE Integrations API
  slug: getcore-me-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-integrations-api-openapi.yml
- filename: getcore-me-labels-api-openapi.yml
  format: yaml
  label: CORE Labels API
  slug: getcore-me-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-labels-api-openapi.yml
- filename: getcore-me-logs-api-openapi.yml
  format: yaml
  label: CORE Logs API
  slug: getcore-me-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-logs-api-openapi.yml
- filename: getcore-me-oauth-api-openapi.yml
  format: yaml
  label: CORE OAuth API
  slug: getcore-me-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-oauth-api-openapi.yml
- filename: getcore-me-profile-api-openapi.yml
  format: yaml
  label: CORE Profile API
  slug: getcore-me-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-profile-api-openapi.yml
- filename: getcore-me-search-api-openapi.yml
  format: yaml
  label: CORE Search API
  slug: getcore-me-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-search-api-openapi.yml
- filename: getcore-me-webhooks-api-openapi.yml
  format: yaml
  label: CORE Webhooks API
  slug: getcore-me-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getcore-me/openapi/getcore-me-webhooks-api-openapi.yml
authorization_urls:
- /oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: CORE Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'CORE publishes 5 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the CORE API on a user''s behalf.


  Tokens are issued from /oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CORE
provider_slug: getcore-me
schemes:
- description: 'OAuth2 authorization code flow with PKCE support.

    Supports scopes: read, write, mcp, integration, oauth'
  flows:
  - authorizationUrl: /oauth/authorize
    flow: authorizationCode
    tokenUrl: /oauth/token
  name: oauth2
  source: openapi/getcore-me-openapi.yml
scope_count: 5
scope_names:
- integration
- mcp
- oauth
- read
- write
scopes:
- description: Access to integrations
  flows:
  - authorizationCode
  scope: integration
- description: MCP (Model Context Protocol) access
  flows:
  - authorizationCode
  scope: mcp
- description: OAuth client management
  flows:
  - authorizationCode
  scope: oauth
- description: Read access to user data
  flows:
  - authorizationCode
  scope: read
- description: Write access to user data
  flows:
  - authorizationCode
  scope: write
slug: getcore-me-scopes
source_filename: getcore-me-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/getcore-me-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/getcore-me-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /oauth/authorize\n    tokenUrl: /oauth/token\n  description: |-\n    OAuth2 authorization code flow with PKCE support.\n    Supports scopes: read, write, mcp, integration, oauth\nscopes:\n- scope: integration\n  description: Access to integrations\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/getcore-me-openapi.yml\n- scope: mcp\n  description: MCP (Model Context Protocol) access\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/getcore-me-openapi.yml\n- scope: oauth\n  description: OAuth client management\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/getcore-me-openapi.yml\n- scope: read\n  description: Read access to user data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/getcore-me-openapi.yml\n- scope: write\n  description:\
  \ Write access to user data\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/getcore-me-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/getcore-me/scopes/getcore-me-scopes.yml
summary_line: 5 scopes · authorizationCode
tags:
- Company
- Artificial Intelligence
- AI Agents
- Memory
- Knowledge Graph
- Open Source
- Self-Hosted
- Personal Productivity
token_bound: false
token_urls:
- /oauth/token
---
