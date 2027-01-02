---
api_specs:
- filename: and-open-campaigns-api-openapi.yml
  format: yaml
  label: '&Open Campaigns API'
  slug: and-open-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-campaigns-api-openapi.yml
- filename: and-open-cost-centres-api-openapi.yml
  format: yaml
  label: '&Open Cost centres API'
  slug: and-open-cost-centres-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-cost-centres-api-openapi.yml
- filename: and-open-discovery-api-openapi.yml
  format: yaml
  label: '&Open Discovery API'
  slug: and-open-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-discovery-api-openapi.yml
- filename: and-open-gift-requests-api-openapi.yml
  format: yaml
  label: '&Open Gift Requests API'
  slug: and-open-gift-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-gift-requests-api-openapi.yml
- filename: and-open-purchase-orders-api-openapi.yml
  format: yaml
  label: '&Open Purchase orders API'
  slug: and-open-purchase-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-purchase-orders-api-openapi.yml
- filename: and-open-themes-api-openapi.yml
  format: yaml
  label: '&Open Themes API'
  slug: and-open-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-themes-api-openapi.yml
- filename: and-open-users-api-openapi.yml
  format: yaml
  label: '&Open Users API'
  slug: and-open-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/and-open/openapi/and-open-users-api-openapi.yml
authorization_urls: []
description: ''
docs: https://developers.andopen.co/docs/oauth
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: '&Open Scopes'
name_suffix: OAuth Scopes
note: The OpenAPI declares no oauth2 securityScheme (derive-oauth-scopes.py found none); the scope is documented on the OAuth page and in the protected-resource metadata (scopes_supported). The token-response example on the OAuth page shows "gifting:read gifting:write", but the docs state the only scope you request is gifting:write.
oauth_evidence: true
overview: '&Open publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the &Open API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: '&Open'
provider_slug: and-open
schemes: []
scope_count: 1
scope_names:
- gifting:write
scopes:
- description: The only scope a partner app requests. Covers gift_requests (list, read, create, cancel), campaigns (list, read) and users/me for a user-level grant. Listing users returns 403 forbidden; reading a user returns 404 for anyone but the connected person.
  flows: []
  scope: gifting:write
slug: and-open-scopes
source_filename: and-open-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://developers.andopen.co/docs/oauth\ndocs: https://developers.andopen.co/docs/oauth\nnote: The OpenAPI declares no oauth2 securityScheme (derive-oauth-scopes.py found none); the scope is documented on the OAuth\n  page and in the protected-resource metadata (scopes_supported). The token-response example on the OAuth page shows\n  \"gifting:read gifting:write\", but the docs state the only scope you request is gifting:write.\nscopes:\n- name: gifting:write\n  description: The only scope a partner app requests. Covers gift_requests (list, read, create, cancel), campaigns (list,\n    read) and users/me for a user-level grant. Listing users returns 403 forbidden; reading a user returns 404 for anyone\n    but the connected person.\n  operations:\n  - listGiftRequests\n  - getGiftRequest\n  - createGiftRequest\n  - cancelGiftRequest\n  - listCampaigns\n  - getCampaign\n  - getCurrentUser\nstability: Scope names stay stable\
  \ once issued. If you need more access later, we add a new scope beside `gifting:write`\n  and never reduce what it already covers.\n"
source_yaml_url: https://artifacts.apis.io/and-open/scopes/and-open-scopes.yml
summary_line: 1 scope
tags:
- Company
- Gifting
- Corporate Gifting
- Employee Engagement
- Customer Engagement
- Rewards
- REST API
- Webhook
token_bound: false
token_urls: []
---
