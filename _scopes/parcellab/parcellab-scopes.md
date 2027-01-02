---
api_specs:
- filename: parcellab-events-api-openapi.yml
  format: yaml
  label: parcelLab Events API
  slug: parcellab-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-events-api-openapi.yml
- filename: parcellab-place-info-api-openapi.yml
  format: yaml
  label: parcelLab Place Info API
  slug: parcellab-place-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-place-info-api-openapi.yml
- filename: parcellab-promise-api-openapi.yml
  format: yaml
  label: parcelLab Promise API
  slug: parcellab-promise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-promise-api-openapi.yml
- filename: parcellab-agents-api-openapi.yml
  format: yaml
  label: parcelLab Agents API
  slug: parcellab-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-agents-api-openapi.yml
- filename: parcellab-apps-api-openapi.yml
  format: yaml
  label: parcelLab Apps API
  slug: parcellab-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-apps-api-openapi.yml
- filename: parcellab-campaign-api-openapi.yml
  format: yaml
  label: parcelLab Campaign API
  slug: parcellab-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-campaign-api-openapi.yml
- filename: parcellab-customer-portals-api-openapi.yml
  format: yaml
  label: parcelLab Customer Portals API
  slug: parcellab-customer-portals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-customer-portals-api-openapi.yml
- filename: parcellab-order-api-openapi.yml
  format: yaml
  label: parcelLab Order API
  slug: parcellab-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-order-api-openapi.yml
- filename: parcellab-order-status-page-theme-api-openapi.yml
  format: yaml
  label: parcelLab Order Status Page Theme API
  slug: parcellab-order-status-page-theme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-order-status-page-theme-api-openapi.yml
- filename: parcellab-return-configuration-set-api-openapi.yml
  format: yaml
  label: parcelLab Return Configuration Set API
  slug: parcellab-return-configuration-set-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-return-configuration-set-api-openapi.yml
- filename: parcellab-return-registration-api-openapi.yml
  format: yaml
  label: parcelLab Return Registration API
  slug: parcellab-return-registration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-return-registration-api-openapi.yml
- filename: parcellab-size-recommender-api-openapi.yml
  format: yaml
  label: parcelLab Size Recommender API
  slug: parcellab-size-recommender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-size-recommender-api-openapi.yml
- filename: parcellab-survey-api-openapi.yml
  format: yaml
  label: parcelLab Survey API
  slug: parcellab-survey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-survey-api-openapi.yml
- filename: parcellab-theme-api-openapi.yml
  format: yaml
  label: parcelLab Theme API
  slug: parcellab-theme-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-theme-api-openapi.yml
- filename: parcellab-translation-api-openapi.yml
  format: yaml
  label: parcelLab Translation API
  slug: parcellab-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-translation-api-openapi.yml
- filename: parcellab-voucher-api-openapi.yml
  format: yaml
  label: parcelLab Voucher API
  slug: parcellab-voucher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcellab/openapi/parcellab-voucher-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.parcellab.com/docs/developers/getting-started/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: parcelLab Scopes
name_suffix: OAuth Scopes
note: REST scopes are carried by API tokens. MCP scopes are the scopes_supported list in the protected-resource metadata; a description appears only where the tool reference gives one.
oauth_evidence: true
overview: 'parcelLab publishes 16 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the parcelLab API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: parcelLab
provider_slug: parcellab
schemes: []
scope_count: 16
scope_names:
- read
- write
- track:read
- track:write
- returns:read
- returns:write
- openid
- profile
- email
- offline_access
- mcp
- mcp:preview
- mcp:full
- returns:registration
- track:orderinfo
- reporting
scopes:
- description: Read access to authenticated v4 endpoints, such as listing orders and return registrations.
  flows: []
  scope: read
- description: Write access to authenticated v4 endpoints. Does not grant read access.
  flows: []
  scope: write
- description: Accepted in place of read for order list and detail.
  flows: []
  scope: track:read
- description: Accepted in place of write for creating and updating orders.
  flows: []
  scope: track:write
- description: Accepted in place of read for return registration reads.
  flows: []
  scope: returns:read
- description: Accepted in place of write for return registration writes.
  flows: []
  scope: returns:write
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
- description: Read order status through the public_order_info MCP tool.
  flows: []
  scope: mcp
- description: ''
  flows: []
  scope: mcp:preview
- description: Return registration and shipment claim MCP tools.
  flows: []
  scope: mcp:full
- description: Return registration MCP tools.
  flows: []
  scope: returns:registration
- description: Read order status through the public_order_info MCP tool.
  flows: []
  scope: track:orderinfo
- description: ''
  flows: []
  scope: reporting
slug: parcellab-scopes
source_filename: parcellab-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://docs.parcellab.com/docs/developers/getting-started/authentication\n- https://docs.parcellab.com/docs/developers/agents/mcp-server/tool-reference\n- https://agents.parcellab.com/.well-known/oauth-protected-resource\ndocs: https://docs.parcellab.com/docs/developers/getting-started/authentication\nscopes:\n- scope: read\n  description: Read access to authenticated v4 endpoints, such as listing orders and return registrations.\n  surface: REST API token\n- scope: write\n  description: Write access to authenticated v4 endpoints. Does not grant read access.\n  surface: REST API token\n- scope: track:read\n  description: Accepted in place of read for order list and detail.\n  surface: REST API token\n- scope: track:write\n  description: Accepted in place of write for creating and updating orders.\n  surface: REST API token\n- scope: returns:read\n  description: Accepted in place of read for return registration reads.\n\
  \  surface: REST API token\n- scope: returns:write\n  description: Accepted in place of write for return registration writes.\n  surface: REST API token\n- scope: openid\n  surface: MCP OAuth\n- scope: profile\n  surface: MCP OAuth\n- scope: email\n  surface: MCP OAuth\n- scope: offline_access\n  surface: MCP OAuth\n- scope: mcp\n  description: Read order status through the public_order_info MCP tool.\n  surface: MCP OAuth\n- scope: mcp:preview\n  surface: MCP OAuth\n- scope: mcp:full\n  description: Return registration and shipment claim MCP tools.\n  surface: MCP OAuth\n- scope: returns:registration\n  description: Return registration MCP tools.\n  surface: MCP OAuth\n- scope: track:orderinfo\n  description: Read order status through the public_order_info MCP tool.\n  surface: MCP OAuth\n- scope: reporting\n  surface: MCP OAuth\nnote: REST scopes are carried by API tokens. MCP scopes are the scopes_supported list in the protected-resource metadata; a description appears\n  only where\
  \ the tool reference gives one.\n"
source_yaml_url: https://artifacts.apis.io/parcellab/scopes/parcellab-scopes.yml
summary_line: 16 scopes
tags:
- Post-Purchase
- E-Commerce
- Tracking
- Returns
- Shipping
- Delivery
- Customer Experience
- Logistics
- Communications
- Germany
token_bound: false
token_urls: []
---
