---
api_specs:
- filename: getrenta-io-api-openapi-generated.yml
  format: yaml
  label: Renta API
  slug: api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrenta-io/openapi/_ae-authored/getrenta-io-api-openapi-generated.yml
- filename: getrenta-io-core-openapi-generated.yml
  format: yaml
  label: Renta core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrenta-io/openapi/_ae-authored/getrenta-io-core-openapi-generated.yml
- filename: getrenta-io-storefront-openapi-generated.yml
  format: yaml
  label: Renta Storefront API
  slug: storefront-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getrenta-io/openapi/_ae-authored/getrenta-io-storefront-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://getrenta.io/docs/guides/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Renta Scopes
name_suffix: OAuth Scopes
note: OAuth scopes are those the MCP authorization server advertises (scopes_supported); API-key scopes come from the kind of key created, per the Authentication guide.
oauth_evidence: true
overview: 'Renta publishes 59 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Renta API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Renta
provider_slug: getrenta-io
schemes: []
scope_count: 59
scope_names:
- bookings:read
- bookings:write
- bookings:price_override
- bookings:email
- availability:read
- fleet:read
- fleet:write
- customers:read
- customers:write
- content:read
- content:write
- coupons:read
- coupons:write
- addons:read
- addons:write
- pricing:read
- pricing:write
- inquiries:read
- inquiries:write
- maintenance:read
- maintenance:write
- waivers:read
- waivers:write
- giftcards:read
- notifications:read
- notifications:write
- payouts:read
- stripe:status:read
- quickbooks:read
- ota:read
- deposits:read
- insights:read
- reports:read
- settings:read
- disputes:read
- inbox:read
- inbox:write
- reviews:read
- reviews:write
- reviews:send
- settings:write
- delivery:read
- delivery:write
- tags:read
- tags:write
- quotes:read
- quotes:write
- kiosk:read
- kiosk:write
- tips:read
- locations:read
- locations:write
- waitlist:read
- waitlist:write
- '*'
- bookings:price_override
- availability:read
- bookings:read
- storefront:read
scopes:
- description: ''
  flows: []
  scope: bookings:read
- description: ''
  flows: []
  scope: bookings:write
- description: ''
  flows: []
  scope: bookings:price_override
- description: ''
  flows: []
  scope: bookings:email
- description: ''
  flows: []
  scope: availability:read
- description: ''
  flows: []
  scope: fleet:read
- description: ''
  flows: []
  scope: fleet:write
- description: ''
  flows: []
  scope: customers:read
- description: ''
  flows: []
  scope: customers:write
- description: ''
  flows: []
  scope: content:read
- description: ''
  flows: []
  scope: content:write
- description: ''
  flows: []
  scope: coupons:read
- description: ''
  flows: []
  scope: coupons:write
- description: ''
  flows: []
  scope: addons:read
- description: ''
  flows: []
  scope: addons:write
- description: ''
  flows: []
  scope: pricing:read
- description: ''
  flows: []
  scope: pricing:write
- description: ''
  flows: []
  scope: inquiries:read
- description: ''
  flows: []
  scope: inquiries:write
- description: ''
  flows: []
  scope: maintenance:read
- description: ''
  flows: []
  scope: maintenance:write
- description: ''
  flows: []
  scope: waivers:read
- description: ''
  flows: []
  scope: waivers:write
- description: ''
  flows: []
  scope: giftcards:read
- description: ''
  flows: []
  scope: notifications:read
- description: ''
  flows: []
  scope: notifications:write
- description: ''
  flows: []
  scope: payouts:read
- description: ''
  flows: []
  scope: stripe:status:read
- description: ''
  flows: []
  scope: quickbooks:read
- description: ''
  flows: []
  scope: ota:read
- description: ''
  flows: []
  scope: deposits:read
- description: ''
  flows: []
  scope: insights:read
- description: ''
  flows: []
  scope: reports:read
- description: ''
  flows: []
  scope: settings:read
- description: ''
  flows: []
  scope: disputes:read
- description: ''
  flows: []
  scope: inbox:read
- description: ''
  flows: []
  scope: inbox:write
- description: ''
  flows: []
  scope: reviews:read
- description: ''
  flows: []
  scope: reviews:write
- description: ''
  flows: []
  scope: reviews:send
- description: ''
  flows: []
  scope: settings:write
- description: ''
  flows: []
  scope: delivery:read
- description: ''
  flows: []
  scope: delivery:write
- description: ''
  flows: []
  scope: tags:read
- description: ''
  flows: []
  scope: tags:write
- description: ''
  flows: []
  scope: quotes:read
- description: ''
  flows: []
  scope: quotes:write
- description: ''
  flows: []
  scope: kiosk:read
- description: ''
  flows: []
  scope: kiosk:write
- description: ''
  flows: []
  scope: tips:read
- description: ''
  flows: []
  scope: locations:read
- description: ''
  flows: []
  scope: locations:write
- description: ''
  flows: []
  scope: waitlist:read
- description: ''
  flows: []
  scope: waitlist:write
- description: 'Normal secret key: every endpoint.'
  flows: []
  scope: '*'
- description: 'Secret key with "Can set negotiated prices and custom charges" ticked: may send negotiated line prices or custom charges.'
  flows: []
  scope: bookings:price_override
- description: 'Partner key: POST /v1/availability/check only.'
  flows: []
  scope: availability:read
- description: 'Partner key: GET /v1/bookings/:id only.'
  flows: []
  scope: bookings:read
- description: 'Publishable key: the Storefront API only.'
  flows: []
  scope: storefront:read
slug: getrenta-io-scopes
source_filename: getrenta-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://getrenta.io/.well-known/oauth-authorization-server\ndocs: https://getrenta.io/docs/guides/authentication\nscopes:\n- name: bookings:read\n  surface: mcp-oauth\n- name: bookings:write\n  surface: mcp-oauth\n- name: bookings:price_override\n  surface: mcp-oauth\n- name: bookings:email\n  surface: mcp-oauth\n- name: availability:read\n  surface: mcp-oauth\n- name: fleet:read\n  surface: mcp-oauth\n- name: fleet:write\n  surface: mcp-oauth\n- name: customers:read\n  surface: mcp-oauth\n- name: customers:write\n  surface: mcp-oauth\n- name: content:read\n  surface: mcp-oauth\n- name: content:write\n  surface: mcp-oauth\n- name: coupons:read\n  surface: mcp-oauth\n- name: coupons:write\n  surface: mcp-oauth\n- name: addons:read\n  surface: mcp-oauth\n- name: addons:write\n  surface: mcp-oauth\n- name: pricing:read\n  surface: mcp-oauth\n- name: pricing:write\n  surface: mcp-oauth\n- name: inquiries:read\n  surface: mcp-oauth\n\
  - name: inquiries:write\n  surface: mcp-oauth\n- name: maintenance:read\n  surface: mcp-oauth\n- name: maintenance:write\n  surface: mcp-oauth\n- name: waivers:read\n  surface: mcp-oauth\n- name: waivers:write\n  surface: mcp-oauth\n- name: giftcards:read\n  surface: mcp-oauth\n- name: notifications:read\n  surface: mcp-oauth\n- name: notifications:write\n  surface: mcp-oauth\n- name: payouts:read\n  surface: mcp-oauth\n- name: stripe:status:read\n  surface: mcp-oauth\n- name: quickbooks:read\n  surface: mcp-oauth\n- name: ota:read\n  surface: mcp-oauth\n- name: deposits:read\n  surface: mcp-oauth\n- name: insights:read\n  surface: mcp-oauth\n- name: reports:read\n  surface: mcp-oauth\n- name: settings:read\n  surface: mcp-oauth\n- name: disputes:read\n  surface: mcp-oauth\n- name: inbox:read\n  surface: mcp-oauth\n- name: inbox:write\n  surface: mcp-oauth\n- name: reviews:read\n  surface: mcp-oauth\n- name: reviews:write\n  surface: mcp-oauth\n- name: reviews:send\n  surface: mcp-oauth\n\
  - name: settings:write\n  surface: mcp-oauth\n- name: delivery:read\n  surface: mcp-oauth\n- name: delivery:write\n  surface: mcp-oauth\n- name: tags:read\n  surface: mcp-oauth\n- name: tags:write\n  surface: mcp-oauth\n- name: quotes:read\n  surface: mcp-oauth\n- name: quotes:write\n  surface: mcp-oauth\n- name: kiosk:read\n  surface: mcp-oauth\n- name: kiosk:write\n  surface: mcp-oauth\n- name: tips:read\n  surface: mcp-oauth\n- name: locations:read\n  surface: mcp-oauth\n- name: locations:write\n  surface: mcp-oauth\n- name: waitlist:read\n  surface: mcp-oauth\n- name: waitlist:write\n  surface: mcp-oauth\n- name: '*'\n  surface: api-key\n  description: 'Normal secret key: every endpoint.'\n- name: bookings:price_override\n  surface: api-key\n  description: 'Secret key with \"Can set negotiated prices and custom charges\" ticked: may send negotiated line prices or\n    custom charges.'\n- name: availability:read\n  surface: api-key\n  description: 'Partner key: POST /v1/availability/check\
  \ only.'\n- name: bookings:read\n  surface: api-key\n  description: 'Partner key: GET /v1/bookings/:id only.'\n- name: storefront:read\n  surface: api-key\n  description: 'Publishable key: the Storefront API only.'\nnote: OAuth scopes are those the MCP authorization server advertises (scopes_supported); API-key scopes come from the kind\n  of key created, per the Authentication guide.\n"
source_yaml_url: https://artifacts.apis.io/getrenta-io/scopes/getrenta-io-scopes.yml
summary_line: 59 scopes
tags:
- Company
- Rentals
- Booking
- Fleet Management
- Payments
- Waivers
- Outdoor Recreation
- MCP
- Webhook
token_bound: false
token_urls: []
---
