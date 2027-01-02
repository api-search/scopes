---
api_specs:
- filename: rmfg-agent-auth-api-openapi.yml
  format: yaml
  label: RMFG Agent Auth API
  slug: rmfg-agent-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-agent-auth-api-openapi.yml
- filename: rmfg-agent-projects-api-openapi.yml
  format: yaml
  label: RMFG Agent projects API
  slug: rmfg-agent-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-agent-projects-api-openapi.yml
- filename: rmfg-checkout-api-openapi.yml
  format: yaml
  label: RMFG Checkout API
  slug: rmfg-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-checkout-api-openapi.yml
- filename: rmfg-design-uploads-api-openapi.yml
  format: yaml
  label: RMFG Design uploads API
  slug: rmfg-design-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-design-uploads-api-openapi.yml
- filename: rmfg-designs-api-openapi.yml
  format: yaml
  label: RMFG Designs API
  slug: rmfg-designs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-designs-api-openapi.yml
- filename: rmfg-feedback-api-openapi.yml
  format: yaml
  label: RMFG Feedback API
  slug: rmfg-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-feedback-api-openapi.yml
- filename: rmfg-images-api-openapi.yml
  format: yaml
  label: RMFG Images API
  slug: rmfg-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-images-api-openapi.yml
- filename: rmfg-manufacturing-v1-api-openapi.yml
  format: yaml
  label: RMFG Manufacturing V1 API
  slug: rmfg-manufacturing-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-manufacturing-v1-api-openapi.yml
- filename: rmfg-materials-api-openapi.yml
  format: yaml
  label: RMFG Materials API
  slug: rmfg-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-materials-api-openapi.yml
- filename: rmfg-quotes-api-openapi.yml
  format: yaml
  label: RMFG Quotes API
  slug: rmfg-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rmfg/openapi/rmfg-quotes-api-openapi.yml
authorization_urls: []
description: RMFG OAuth scopes for an agent account connection. The OpenAPI declares only a bearer scheme, so the scope list comes from the provider's authorization-server and protected-resource metadata and the "Implementing an OAuth client" section of the API docs.
docs: https://www.rmfg.com/docs/api
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: RMFG Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'RMFG publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the RMFG API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: RMFG
provider_slug: rmfg
schemes:
- authorizationUrl: https://api.rmfg.com/v1/oauth/authorize
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  name: RMFG OAuth
  protected_resource: https://api.rmfg.com/.well-known/oauth-protected-resource
  tokenUrl: https://api.rmfg.com/v1/oauth/token
  type: oauth2
scope_count: 7
scope_names:
- designs
- dfm
- quotes
- carts
- orders
- webhooks
- payments
scopes:
- description: Designs (granted by default).
  flows: []
  scope: designs
- description: Design-for-manufacturing reports (granted by default).
  flows: []
  scope: dfm
- description: Quotes (granted by default).
  flows: []
  scope: quotes
- description: Carts (granted by default).
  flows: []
  scope: carts
- description: Orders (granted by default).
  flows: []
  scope: orders
- description: Optional; webhook endpoint management.
  flows: []
  scope: webhooks
- description: Optional; also requires carts and a separate, unchecked browser consent. Requested payments may be declined while the connection succeeds.
  flows: []
  scope: payments
slug: rmfg-scopes
source_filename: rmfg-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://api.rmfg.com/.well-known/oauth-authorization-server\ndocs: https://www.rmfg.com/docs/api\ndescription: >-\n  RMFG OAuth scopes for an agent account connection. The OpenAPI declares only a bearer scheme, so the\n  scope list comes from the provider's authorization-server and protected-resource metadata and the\n  \"Implementing an OAuth client\" section of the API docs.\nschemes:\n- name: RMFG OAuth\n  type: oauth2\n  grant_types: [authorization_code, refresh_token, 'urn:ietf:params:oauth:grant-type:device_code']\n  authorizationUrl: https://api.rmfg.com/v1/oauth/authorize\n  tokenUrl: https://api.rmfg.com/v1/oauth/token\n  protected_resource: https://api.rmfg.com/.well-known/oauth-protected-resource\nscopes:\n- scope: designs\n  description: Designs (granted by default).\n  default: true\n- scope: dfm\n  description: Design-for-manufacturing reports (granted by default).\n  default: true\n- scope: quotes\n  description:\
  \ Quotes (granted by default).\n  default: true\n- scope: carts\n  description: Carts (granted by default).\n  default: true\n- scope: orders\n  description: Orders (granted by default).\n  default: true\n- scope: webhooks\n  description: Optional; webhook endpoint management.\n  default: false\n- scope: payments\n  description: Optional; also requires carts and a separate, unchecked browser consent. Requested payments may be declined while the connection succeeds.\n  default: false\nnotes: 'Docs: \"Default permissions: designs dfm quotes carts orders. Catalogs and account summary are readable. Optional webhooks and payments; payments also requires carts and a separate, unchecked browser consent.\"'\n"
source_yaml_url: https://artifacts.apis.io/rmfg/scopes/rmfg-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Manufacturing
- Sheet Metal
- Laser Cutting
- CAD
- Quoting
- MCP
- AI Agents
- Fabrication
token_bound: false
token_urls: []
---
