---
api_specs:
- filename: streamable-ingests-api-openapi.yml
  format: yaml
  label: Streamable Ingests API
  slug: streamable-ingests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamable/openapi/streamable-ingests-api-openapi.yml
- filename: streamable-servers-api-openapi.yml
  format: yaml
  label: Streamable Servers API
  slug: streamable-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/streamable/openapi/streamable-servers-api-openapi.yml
authorization_urls:
- https://auth.streamable.run/oauth2/auth
description: ''
docs: https://api.streamable.run/docs
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Streamable Scopes
name_suffix: OAuth Scopes
note: Scope table published in the API reference introduction ("## Scopes"); select scopes during application creation and separate multiple scopes with spaces in the scope parameter. Server integrations can request servers:read servers:control without ingest access.
oauth_evidence: true
overview: 'Streamable publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Streamable API on a user''s behalf.


  Tokens are issued from https://auth.streamable.run/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Streamable
provider_slug: streamable
schemes:
- description: Opaque access token issued by Streamable OAuth.
  flows:
  - authorizationUrl: https://auth.streamable.run/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://auth.streamable.run/oauth2/token
  name: oauthAccessToken
  source: openapi/streamable-openapi.yml
scope_count: 3
scope_names:
- ingests:read
- servers:control
- servers:read
scopes:
- description: Read owned ingests, publishing URLs, and stream keys.
  flows:
  - authorizationCode
  scope: ingests:read
- description: Start and stop owned servers.
  flows:
  - authorizationCode
  scope: servers:control
- description: Read owned servers and their status.
  flows:
  - authorizationCode
  scope: servers:read
slug: streamable-scopes
source_filename: streamable-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://api.streamable.run/docs\nschemes:\n- name: oauthAccessToken\n  source: openapi/streamable-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.streamable.run/oauth2/auth\n    tokenUrl: https://auth.streamable.run/oauth2/token\n  description: Opaque access token issued by Streamable OAuth.\nscopes:\n- scope: ingests:read\n  description: Read owned ingests, publishing URLs, and stream keys.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/streamable-openapi.yml\n- scope: servers:control\n  description: Start and stop owned servers.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/streamable-openapi.yml\n- scope: servers:read\n  description: Read owned servers and their status.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/streamable-openapi.yml\ndocs: https://api.streamable.run/docs\nnote: Scope table published in the API reference introduction (\"## Scopes\"\
  ); select scopes during application creation and\n  separate multiple scopes with spaces in the scope parameter. Server integrations can request servers:read servers:control\n  without ingest access.\n"
source_yaml_url: https://artifacts.apis.io/streamable/scopes/streamable-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- Company
- Live Streaming
- Video
- OBS
- Cloud Hosting
- Creator Economy
- OAuth
- Webhook
token_bound: false
token_urls:
- https://auth.streamable.run/oauth2/token
---
