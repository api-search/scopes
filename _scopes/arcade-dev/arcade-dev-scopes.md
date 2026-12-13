---
api_specs:
- filename: arcade-dev-authorization-api-openapi.yml
  format: yaml
  label: arcade-dev Authorization API
  slug: arcade-dev-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-authorization-api-openapi.yml
- filename: arcade-dev-gateways-api-openapi.yml
  format: yaml
  label: arcade-dev Gateways API
  slug: arcade-dev-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-gateways-api-openapi.yml
- filename: arcade-dev-hooks-api-openapi.yml
  format: yaml
  label: arcade-dev Hooks API
  slug: arcade-dev-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-hooks-api-openapi.yml
- filename: arcade-dev-llm-api-openapi.yml
  format: yaml
  label: arcade-dev LLM API
  slug: arcade-dev-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-llm-api-openapi.yml
- filename: arcade-dev-operations-api-openapi.yml
  format: yaml
  label: arcade-dev Operations API
  slug: arcade-dev-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-operations-api-openapi.yml
- filename: arcade-dev-plugins-api-openapi.yml
  format: yaml
  label: arcade-dev Plugins API
  slug: arcade-dev-plugins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-plugins-api-openapi.yml
- filename: arcade-dev-admin-api-openapi.yml
  format: yaml
  label: Arcade.dev Admin API
  slug: arcade-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-admin-api-openapi.yml
- filename: arcade-dev-tools-api-openapi.yml
  format: yaml
  label: Arcade.dev Tools API
  slug: arcade-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcade-dev/openapi/arcade-dev-tools-api-openapi.yml
authorization_urls:
- https://auth.arcade.dev/oauth2/auth
description: ''
docs: ''
flows:
- authorizationCode
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Arcade.dev Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Arcade.dev publishes 3 OAuth 2.0 scopes via the authorizationCode and clientCredentials flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Arcade.dev API on a user''s behalf.


  Tokens are issued from https://auth.arcade.dev/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Arcade.dev
provider_slug: arcade-dev
schemes:
- description: 'Arcade''s OAuth 2.0 / OpenID Connect authorization server — the issuer Arcade Cloud advertises in `GET /v1/config`. Its user tokens go in the same `Authorization: Bearer` header as an API key (see the `Bearer` scheme) and carry the user''s identity, which is why `user_id` is documented as required only when calling with an API key. Endpoints, grant types, and scopes below come from the discovery document: https://auth.arcade.dev/.well-known/openid-configuration.'
  flows:
  - authorizationUrl: https://auth.arcade.dev/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://auth.arcade.dev/oauth2/token
  - flow: clientCredentials
    tokenUrl: https://auth.arcade.dev/oauth2/token
  name: ArcadeUserToken
  source: openapi/arcade-dev-openapi.json
scope_count: 3
scope_names:
- offline
- offline_access
- openid
scopes:
- description: Legacy alias of offline_access, accepted by the authorization server.
  flows:
  - authorizationCode
  - clientCredentials
  scope: offline
- description: Issue a refresh token so the agent can renew without the user.
  flows:
  - authorizationCode
  - clientCredentials
  scope: offline_access
- description: Issue an ID token identifying the Arcade user.
  flows:
  - authorizationCode
  - clientCredentials
  scope: openid
slug: arcade-dev-scopes
source_filename: arcade-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/arcade-dev-openapi.json\nschemes:\n- name: ArcadeUserToken\n  source: openapi/arcade-dev-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.arcade.dev/oauth2/auth\n    tokenUrl: https://auth.arcade.dev/oauth2/token\n  - flow: clientCredentials\n    tokenUrl: https://auth.arcade.dev/oauth2/token\n  description: 'Arcade''s OAuth 2.0 / OpenID Connect authorization server — the issuer Arcade\n    Cloud advertises in `GET /v1/config`. Its user tokens go in the same `Authorization: Bearer`\n    header as an API key (see the `Bearer` scheme) and carry the user''s identity, which is\n    why `user_id` is documented as required only when calling with an API key. Endpoints, grant\n    types, and scopes below come from the discovery document: https://auth.arcade.dev/.well-known/openid-configuration.'\nscopes:\n- scope: offline\n  description: Legacy alias of offline_access, accepted by the authorization\
  \ server.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/arcade-dev-openapi.json\n- scope: offline_access\n  description: Issue a refresh token so the agent can renew without the user.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/arcade-dev-openapi.json\n- scope: openid\n  description: Issue an ID token identifying the Arcade user.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/arcade-dev-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/arcade-dev/scopes/arcade-dev-scopes.yml
summary_line: 3 scopes · authorizationCode/clientCredentials
tags:
- Authorization
- LLM
- Plugins
- Agents
- MCP
- AI Agents
- Authentication
- Tool Calling
- Agent Infrastructure
- Integration
token_bound: false
token_urls:
- https://auth.arcade.dev/oauth2/token
---
