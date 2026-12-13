---
api_specs:
- filename: everactive-config-api-openapi.yml
  format: yaml
  label: Everactive Config API
  slug: everactive-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-config-api-openapi.yml
- filename: everactive-evergateways-api-openapi.yml
  format: yaml
  label: Everactive Evergateways API
  slug: everactive-evergateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-evergateways-api-openapi.yml
- filename: everactive-eversensors-api-openapi.yml
  format: yaml
  label: Everactive Eversensors API
  slug: everactive-eversensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-eversensors-api-openapi.yml
- filename: everactive-fulltime-waveform-api-openapi.yml
  format: yaml
  label: Everactive Fulltime Waveform API
  slug: everactive-fulltime-waveform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-fulltime-waveform-api-openapi.yml
- filename: everactive-gateways-api-openapi.yml
  format: yaml
  label: Everactive Gateways API
  slug: everactive-gateways-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-gateways-api-openapi.yml
- filename: everactive-health-api-openapi.yml
  format: yaml
  label: Everactive Health API
  slug: everactive-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-health-api-openapi.yml
- filename: everactive-management-api-openapi.yml
  format: yaml
  label: Everactive Management API
  slug: everactive-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-management-api-openapi.yml
- filename: everactive-mqtt-api-openapi.yml
  format: yaml
  label: Everactive Mqtt API
  slug: everactive-mqtt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-mqtt-api-openapi.yml
- filename: everactive-network-api-openapi.yml
  format: yaml
  label: Everactive Network API
  slug: everactive-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-network-api-openapi.yml
- filename: everactive-sensors-api-openapi.yml
  format: yaml
  label: Everactive Sensors API
  slug: everactive-sensors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-sensors-api-openapi.yml
- filename: everactive-webhooks-api-openapi.yml
  format: yaml
  label: Everactive Webhooks API
  slug: everactive-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everactive/openapi/everactive-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Everactive Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Everactive publishes 7 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Everactive API on a user''s behalf.


  Tokens are issued from https://api.data.everactive.com/auth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Everactive
provider_slug: everactive
schemes:
- description: "The Everactive internal API uses OAuth2 to authenticate and generate a Bearer token to authorize API endpoints. \nExternal clients must use the client_credentials flow to authenticate. The expectation is the client_secret \nvalue is protected at all times. It must not be used in a mobile application or web application\nas it is not possible to protect the secret in these types of applications.\n\nExample client_credentials grant_type request body:\n```json\n{\n  \"client_id\": \"the_client_id\",\n  \"client_secret\": \"the_client_secret\",\n  \"grant_type\": \"client_credentials\"\n}\n```"
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.data.everactive.com/auth/token
  name: OAuth2
  source: openapi/everactive-data-service-api-openapi.yml
scope_count: 7
scope_names:
- asset-manager
- customer-admin
- developer
- integration-partner
- read-only
- super-admin
- user
scopes:
- description: ''
  flows: []
  scope: asset-manager
- description: full access to API endpoints related to the customer the client belongs to
  flows:
  - clientCredentials
  scope: customer-admin
- description: ''
  flows: []
  scope: developer
- description: access to all public API endpoints
  flows:
  - clientCredentials
  scope: integration-partner
- description: ''
  flows: []
  scope: read-only
- description: full access to all API endpoints
  flows:
  - clientCredentials
  scope: super-admin
- description: limited access to endpoints related to the customer the client belongs to
  flows:
  - clientCredentials
  scope: user
slug: everactive-scopes
source_filename: everactive-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: derived\nsource: openapi/everactive-data-service-api-openapi.yml\nschemes:\n- name: OAuth2\n  source: openapi/everactive-data-service-api-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.data.everactive.com/auth/token\n  description: \"The Everactive internal API uses OAuth2 to authenticate and generate a Bearer\\\n    \\ token to authorize API endpoints. \\nExternal clients must use the client_credentials flow\\\n    \\ to authenticate. The expectation is the client_secret \\nvalue is protected at all times.\\\n    \\ It must not be used in a mobile application or web application\\nas it is not possible\\\n    \\ to protect the secret in these types of applications.\\n\\nExample client_credentials grant_type\\\n    \\ request body:\\n```json\\n{\\n  \\\"client_id\\\": \\\"the_client_id\\\",\\n  \\\"client_secret\\\": \\\"\\\n    the_client_secret\\\",\\n  \\\"grant_type\\\": \\\"client_credentials\\\"\\n}\\n```\"\
  \nscopes:\n- scope: asset-manager\n  sources:\n  - openapi/everactive-data-service-api-openapi.yml\n- scope: customer-admin\n  description: full access to API endpoints related to the customer the client belongs to\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/everactive-data-service-api-openapi.yml\n- scope: developer\n  sources:\n  - openapi/everactive-data-service-api-openapi.yml\n- scope: integration-partner\n  description: access to all public API endpoints\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/everactive-data-service-api-openapi.yml\n- scope: read-only\n  sources:\n  - openapi/everactive-data-service-api-openapi.yml\n- scope: super-admin\n  description: full access to all API endpoints\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/everactive-data-service-api-openapi.yml\n- scope: user\n  description: limited access to endpoints related to the customer the client belongs to\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/everactive-data-service-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/everactive/scopes/everactive-scopes.yml
summary_line: 7 scopes · clientCredentials
tags:
- Company
- IoT
- Sensors
- Energy Harvesting
- Ambient Computing
token_bound: false
token_urls:
- https://api.data.everactive.com/auth/token
---
