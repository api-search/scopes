---
api_specs:
- filename: hebbian-robotics-cloud-management-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Cloud management API
  slug: hebbian-robotics-cloud-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-cloud-management-api-openapi.yml
- filename: hebbian-robotics-health-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Health API
  slug: hebbian-robotics-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-health-api-openapi.yml
- filename: hebbian-robotics-trace-archives-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Trace Archives API
  slug: hebbian-robotics-trace-archives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-trace-archives-api-openapi.yml
- filename: hebbian-robotics-version-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Version API
  slug: hebbian-robotics-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-version-api-openapi.yml
- filename: hebbian-robotics-account-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Account API
  slug: hebbian-robotics-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-account-api-openapi.yml
- filename: hebbian-robotics-cameras-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Cameras API
  slug: hebbian-robotics-cameras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-cameras-api-openapi.yml
- filename: hebbian-robotics-client-timings-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Client Timings API
  slug: hebbian-robotics-client-timings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-client-timings-api-openapi.yml
- filename: hebbian-robotics-controllers-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Controllers API
  slug: hebbian-robotics-controllers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-controllers-api-openapi.yml
- filename: hebbian-robotics-fleet-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Fleet API
  slug: hebbian-robotics-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-fleet-api-openapi.yml
- filename: hebbian-robotics-robot-corrections-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Robot Corrections API
  slug: hebbian-robotics-robot-corrections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-robot-corrections-api-openapi.yml
- filename: hebbian-robotics-robot-records-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Robot Records API
  slug: hebbian-robotics-robot-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-robot-records-api-openapi.yml
- filename: hebbian-robotics-robots-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Robots API
  slug: hebbian-robotics-robots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-robots-api-openapi.yml
- filename: hebbian-robotics-workspaces-api-openapi.yml
  format: yaml
  label: Hebbian Robotics Workspaces API
  slug: hebbian-robotics-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hebbian-robotics/openapi/hebbian-robotics-workspaces-api-openapi.yml
authorization_urls: []
description: ''
docs: https://github.com/Hebbian-Robotics/rua/blob/main/docs/cloud-quickstart.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Hebbian Robotics Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares no oauth2 securitySchemes. These are the documented account API token scopes, plus the OIDC scopes the CLI requests from a gateway identity provider.
oauth_evidence: true
overview: 'Hebbian Robotics publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Hebbian Robotics API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Hebbian Robotics
provider_slug: hebbian-robotics
schemes: []
scope_count: 4
scope_names:
- read
- control
- openid
- offline_access
scopes:
- description: Account API token scope for read access (rua auth keys create --scope read).
  flows: []
  scope: read
- description: Use --scope control when the client needs to send control commands (robot commands).
  flows: []
  scope: control
- description: Default scope requested from a gateway's OpenID Connect provider for CLI sign-in.
  flows: []
  scope: openid
- description: Default scope requested so the provider issues a refresh token.
  flows: []
  scope: offline_access
slug: hebbian-robotics-scopes
source_filename: hebbian-robotics-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://github.com/Hebbian-Robotics/rua/blob/main/cli/README.md\ndocs: https://github.com/Hebbian-Robotics/rua/blob/main/docs/cloud-quickstart.md\nnote: The OpenAPI declares no oauth2 securitySchemes. These are the documented account API token scopes, plus the OIDC scopes the CLI requests from a gateway identity provider.\nscopes:\n- name: read\n  kind: account-api-token\n  description: Account API token scope for read access (rua auth keys create --scope read).\n- name: control\n  kind: account-api-token\n  description: Use --scope control when the client needs to send control commands (robot commands).\n- name: openid\n  kind: oidc\n  description: Default scope requested from a gateway's OpenID Connect provider for CLI sign-in.\n- name: offline_access\n  kind: oidc\n  description: Default scope requested so the provider issues a refresh token.\n"
source_yaml_url: https://artifacts.apis.io/hebbian-robotics/scopes/hebbian-robotics-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Robotics
- Artificial Intelligence
- AI Agents
- Physical AI
- Robot Control
- Machine Learning
- Open Source
- Y Combinator
token_bound: false
token_urls: []
---
