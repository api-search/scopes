---
api_specs:
- filename: tiltify-auction-house-api-openapi.yml
  format: yaml
  label: Tiltify Auction House API
  slug: tiltify-auction-house-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-auction-house-api-openapi.yml
- filename: tiltify-donation-api-openapi.yml
  format: yaml
  label: Tiltify Donation API
  slug: tiltify-donation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-donation-api-openapi.yml
- filename: tiltify-legacy-relay-api-openapi.yml
  format: yaml
  label: Tiltify Legacy Relay API
  slug: tiltify-legacy-relay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-legacy-relay-api-openapi.yml
- filename: tiltify-personal-campaign-api-openapi.yml
  format: yaml
  label: Tiltify Personal Campaign API
  slug: tiltify-personal-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-personal-campaign-api-openapi.yml
- filename: tiltify-webhook-api-openapi.yml
  format: yaml
  label: Tiltify Webhook API
  slug: tiltify-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-webhook-api-openapi.yml
- filename: tiltify-campaign-api-openapi.yml
  format: yaml
  label: Tiltify Campaign API
  slug: tiltify-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-campaign-api-openapi.yml
- filename: tiltify-cause-api-openapi.yml
  format: yaml
  label: Tiltify Cause API
  slug: tiltify-cause-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-cause-api-openapi.yml
- filename: tiltify-fact-api-openapi.yml
  format: yaml
  label: Tiltify Fact API
  slug: tiltify-fact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-fact-api-openapi.yml
- filename: tiltify-fundraising-event-api-openapi.yml
  format: yaml
  label: Tiltify Fundraising Event API
  slug: tiltify-fundraising-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-fundraising-event-api-openapi.yml
- filename: tiltify-oauth-api-openapi.yml
  format: yaml
  label: Tiltify OAuth API
  slug: tiltify-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-oauth-api-openapi.yml
- filename: tiltify-team-api-openapi.yml
  format: yaml
  label: Tiltify Team API
  slug: tiltify-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-team-api-openapi.yml
- filename: tiltify-team-campaign-api-openapi.yml
  format: yaml
  label: Tiltify Team Campaign API
  slug: tiltify-team-campaign-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-team-campaign-api-openapi.yml
- filename: tiltify-user-api-openapi.yml
  format: yaml
  label: Tiltify User API
  slug: tiltify-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tiltify/openapi/tiltify-user-api-openapi.yml
authorization_urls: []
description: ''
docs: https://developers.tiltify.com/docs/api/authorization/scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Tiltify Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares only an http bearer scheme; scopes come from the docs. Multiple scopes are space-delimited in the scope parameter.
oauth_evidence: true
overview: 'Tiltify publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tiltify API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tiltify
provider_slug: tiltify
schemes: []
scope_count: 2
scope_names:
- public
- webhooks:write
scopes:
- description: This is the default scope and grants access to all public data in the API. You will want to request this scope if you plan on using any endpoint prefixed with /api/public.
  flows: []
  scope: public
- description: This scope will grant access to the webhook related resources.
  flows: []
  scope: webhooks:write
slug: tiltify-scopes
source_filename: tiltify-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.tiltify.com/docs/api/authorization/scopes\ndocs: https://developers.tiltify.com/docs/api/authorization/scopes\nnote: The OpenAPI declares only an http bearer scheme; scopes come from the docs. Multiple scopes are space-delimited in the scope parameter.\nscopes:\n- name: public\n  description: This is the default scope and grants access to all public data in the API. You will want to request this scope if you plan on using\n    any endpoint prefixed with /api/public.\n  kind: general\n- name: webhooks:write\n  description: This scope will grant access to the webhook related resources.\n  kind: granular\n  endpoints:\n  - POST /api/private/webhook_endpoints/:webhook_endpoint_id/activate\n  - DELETE /api/private/webhook_endpoints/:webhook_endpoint_id/webhook_subscriptions/:event_id\n  - PUT /api/private/webhook_endpoints/:webhook_endpoint_id/webhook_subscriptions/:event_id\n  - POST /api/private/webhook_relays/:webhook_relay_id/webhook_relay_keys\n\
  \  operations:\n  - activateWebhookEndpoint\n  - deleteWebhookSubscription\n  - putWebhookSubscription\n  - createWebhookRelayKey\n"
source_yaml_url: https://artifacts.apis.io/tiltify/scopes/tiltify-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Fundraising
- Charity
- Non-Profit
- Live Streaming
- Donations
- Webhook
- OAuth
token_bound: false
token_urls: []
---
