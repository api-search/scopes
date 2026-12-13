---
api_specs:
- filename: reviewflowz-com-account-api-openapi.yml
  format: yaml
  label: ReviewFlowz Account API
  slug: reviewflowz-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-account-api-openapi.yml
- filename: reviewflowz-com-alerts-api-openapi.yml
  format: yaml
  label: ReviewFlowz Alerts API
  slug: reviewflowz-com-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-alerts-api-openapi.yml
- filename: reviewflowz-com-analytics-api-openapi.yml
  format: yaml
  label: ReviewFlowz Analytics API
  slug: reviewflowz-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-analytics-api-openapi.yml
- filename: reviewflowz-com-dimensions-api-openapi.yml
  format: yaml
  label: ReviewFlowz Dimensions API
  slug: reviewflowz-com-dimensions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-dimensions-api-openapi.yml
- filename: reviewflowz-com-organize-api-openapi.yml
  format: yaml
  label: ReviewFlowz Organize API
  slug: reviewflowz-com-organize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-organize-api-openapi.yml
- filename: reviewflowz-com-ratings-api-openapi.yml
  format: yaml
  label: ReviewFlowz Ratings API
  slug: reviewflowz-com-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-ratings-api-openapi.yml
- filename: reviewflowz-com-replies-api-openapi.yml
  format: yaml
  label: ReviewFlowz Replies API
  slug: reviewflowz-com-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-replies-api-openapi.yml
- filename: reviewflowz-com-review-requests-api-openapi.yml
  format: yaml
  label: ReviewFlowz Review requests API
  slug: reviewflowz-com-review-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-review-requests-api-openapi.yml
- filename: reviewflowz-com-reviews-api-openapi.yml
  format: yaml
  label: ReviewFlowz Reviews API
  slug: reviewflowz-com-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-reviews-api-openapi.yml
- filename: reviewflowz-com-sources-api-openapi.yml
  format: yaml
  label: ReviewFlowz Sources API
  slug: reviewflowz-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-sources-api-openapi.yml
- filename: reviewflowz-com-tools-api-openapi.yml
  format: yaml
  label: ReviewFlowz Tools API
  slug: reviewflowz-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-tools-api-openapi.yml
- filename: reviewflowz-com-webhooks-api-openapi.yml
  format: yaml
  label: ReviewFlowz Webhooks API
  slug: reviewflowz-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-webhooks-api-openapi.yml
- filename: reviewflowz-com-widgets-api-openapi.yml
  format: yaml
  label: ReviewFlowz Widgets API
  slug: reviewflowz-com-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reviewflowz-com/openapi/reviewflowz-com-widgets-api-openapi.yml
authorization_urls:
- https://app.reviewflowz.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: ReviewFlowz Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ReviewFlowz publishes 15 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the ReviewFlowz API on a user''s behalf.


  Tokens are issued from https://app.reviewflowz.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ReviewFlowz
provider_slug: reviewflowz-com
schemes:
- flows:
  - authorizationUrl: https://app.reviewflowz.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://app.reviewflowz.com/oauth/token
  name: oauth
  source: openapi/reviewflowz-com-openapi.json
scope_count: 15
scope_names:
- analytics:read
- analytics:write
- organize:read
- organize:write
- replies:read
- replies:write
- requests:read
- requests:write
- reviews:read
- sources:read
- sources:write
- webhooks:read
- webhooks:write
- widgets:read
- widgets:write
scopes:
- description: Read your stats and reports
  flows:
  - authorizationCode
  scope: analytics:read
- description: Create and change your saved reports
  flows:
  - authorizationCode
  scope: analytics:write
- description: See your tags, owners, locations and dimensions
  flows:
  - authorizationCode
  scope: organize:read
- description: Tag reviews and change owners, locations and dimensions
  flows:
  - authorizationCode
  scope: organize:write
- description: Read your replies and reply agents
  flows:
  - authorizationCode
  scope: replies:read
- description: Reply to reviews and change your reply agents
  flows:
  - authorizationCode
  scope: replies:write
- description: See your contacts, campaigns and review requests
  flows:
  - authorizationCode
  scope: requests:read
- description: Change contacts and campaigns, and send review requests
  flows:
  - authorizationCode
  scope: requests:write
- description: Read your reviews and ratings
  flows:
  - authorizationCode
  scope: reviews:read
- description: See the review pages your account monitors
  flows:
  - authorizationCode
  scope: sources:read
- description: Add, refresh and remove the review pages your account monitors
  flows:
  - authorizationCode
  scope: sources:write
- description: See your webhook endpoints and the events sent to them
  flows:
  - authorizationCode
  scope: webhooks:read
- description: Subscribe URLs to your events, and change or resend them
  flows:
  - authorizationCode
  scope: webhooks:write
- description: See your widgets and alerts
  flows:
  - authorizationCode
  scope: widgets:read
- description: Change your widgets and alerts
  flows:
  - authorizationCode
  scope: widgets:write
slug: reviewflowz-com-scopes
source_filename: reviewflowz-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/reviewflowz-com-openapi.json\nschemes:\n- name: oauth\n  source: openapi/reviewflowz-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.reviewflowz.com/oauth/authorize\n    tokenUrl: https://app.reviewflowz.com/oauth/token\nscopes:\n- scope: analytics:read\n  description: Read your stats and reports\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n- scope: analytics:write\n  description: Create and change your saved reports\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n- scope: organize:read\n  description: See your tags, owners, locations and dimensions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n- scope: organize:write\n  description: Tag reviews and change owners, locations and dimensions\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n\
  - scope: replies:read\n  description: Read your replies and reply agents\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n- scope: replies:write\n  description: Reply to reviews and change your reply agents\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n- scope: requests:read\n  description: See your contacts, campaigns and review requests\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n- scope: requests:write\n  description: Change contacts and campaigns, and send review requests\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n- scope: reviews:read\n  description: Read your reviews and ratings\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n- scope: sources:read\n  description: See the review pages your account monitors\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n\
  - scope: sources:write\n  description: Add, refresh and remove the review pages your account monitors\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n- scope: webhooks:read\n  description: See your webhook endpoints and the events sent to them\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n- scope: webhooks:write\n  description: Subscribe URLs to your events, and change or resend them\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n- scope: widgets:read\n  description: See your widgets and alerts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n- scope: widgets:write\n  description: Change your widgets and alerts\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/reviewflowz-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/reviewflowz-com/scopes/reviewflowz-com-scopes.yml
summary_line: 15 scopes · authorizationCode
tags:
- Review Management
- AI Replies
- Integration
- Software-as-a-Service
- Multi‑Industry
token_bound: false
token_urls:
- https://app.reviewflowz.com/oauth/token
---
