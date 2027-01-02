---
api_specs:
- filename: callpaymin-io-ai-summaries-api-openapi.yml
  format: yaml
  label: CallPayMin AI Summaries API
  slug: callpaymin-io-ai-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-ai-summaries-api-openapi.yml
- filename: callpaymin-io-calls-api-openapi.yml
  format: yaml
  label: CallPayMin Calls API
  slug: callpaymin-io-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-calls-api-openapi.yml
- filename: callpaymin-io-chats-api-openapi.yml
  format: yaml
  label: CallPayMin Chats API
  slug: callpaymin-io-chats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-chats-api-openapi.yml
- filename: callpaymin-io-experts-api-openapi.yml
  format: yaml
  label: CallPayMin Experts API
  slug: callpaymin-io-experts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-experts-api-openapi.yml
- filename: callpaymin-io-health-api-openapi.yml
  format: yaml
  label: CallPayMin Health API
  slug: callpaymin-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-health-api-openapi.yml
- filename: callpaymin-io-jobs-api-openapi.yml
  format: yaml
  label: CallPayMin Jobs API
  slug: callpaymin-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-jobs-api-openapi.yml
- filename: callpaymin-io-meeting-rooms-api-openapi.yml
  format: yaml
  label: CallPayMin Meeting Rooms API
  slug: callpaymin-io-meeting-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-meeting-rooms-api-openapi.yml
- filename: callpaymin-io-organization-api-openapi.yml
  format: yaml
  label: CallPayMin Organization API
  slug: callpaymin-io-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-organization-api-openapi.yml
- filename: callpaymin-io-recording-api-openapi.yml
  format: yaml
  label: CallPayMin Recording API
  slug: callpaymin-io-recording-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-recording-api-openapi.yml
- filename: callpaymin-io-summaries-api-openapi.yml
  format: yaml
  label: CallPayMin Summaries API
  slug: callpaymin-io-summaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-summaries-api-openapi.yml
- filename: callpaymin-io-users-api-openapi.yml
  format: yaml
  label: CallPayMin Users API
  slug: callpaymin-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-users-api-openapi.yml
- filename: callpaymin-io-webhooks-api-openapi.yml
  format: yaml
  label: CallPayMin Webhooks API
  slug: callpaymin-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-webhooks-api-openapi.yml
- filename: callpaymin-io-work-sessions-api-openapi.yml
  format: yaml
  label: CallPayMin Work Sessions API
  slug: callpaymin-io-work-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/callpaymin-io/openapi/callpaymin-io-work-sessions-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.callpaymin.io/docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: CallPayMin Scopes
name_suffix: OAuth Scopes
note: These are API-key scopes ("Each API key has scopes that control what it can access"), not OAuth2 scopes; the OpenAPI declares only BearerAuth/ApiKeyAuth. Missing scope returns 403 INSUFFICIENT_PERMISSIONS. An older blog post (https://www.callpaymin.io/org/blog/securing-your-api-keys) lists different names (calls:create, users:manage, webhooks:manage) that the current reference does not use; they are recorded under legacy_blog_scopes.
oauth_evidence: true
overview: 'CallPayMin publishes 18 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CallPayMin API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CallPayMin
provider_slug: callpaymin-io
schemes: []
scope_count: 18
scope_names:
- calls:read
- calls:write
- chats:read
- chats:write
- rooms:read
- rooms:write
- billing:read
- billing:write
- experts:read
- experts:write
- jobs:read
- jobs:write
- work_sessions:read
- work_sessions:write
- organization:read
- organization:write
- summaries:read
- summaries:write
scopes:
- description: List & get calls
  flows: []
  scope: calls:read
- description: Create, start, end calls
  flows: []
  scope: calls:write
- description: List & get chats
  flows: []
  scope: chats:read
- description: Create chats, send messages
  flows: []
  scope: chats:write
- description: List & get rooms
  flows: []
  scope: rooms:read
- description: Create, join, close rooms
  flows: []
  scope: rooms:write
- description: View balances & transactions
  flows: []
  scope: billing:read
- description: Add payment method, charge cards
  flows: []
  scope: billing:write
- description: List & get experts
  flows: []
  scope: experts:read
- description: Create, update, payouts, KYC
  flows: []
  scope: experts:write
- description: List jobs & applications
  flows: []
  scope: jobs:read
- description: Create jobs, review applications
  flows: []
  scope: jobs:write
- description: View sessions & files
  flows: []
  scope: work_sessions:read
- description: Create sessions, upload files
  flows: []
  scope: work_sessions:write
- description: View org settings
  flows: []
  scope: organization:read
- description: Update settings, manage team
  flows: []
  scope: organization:write
- description: View summaries
  flows: []
  scope: summaries:read
- description: Generate summaries
  flows: []
  scope: summaries:write
slug: callpaymin-io-scopes
source_filename: callpaymin-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: searched

  source: https://www.callpaymin.io/docs

  docs: https://www.callpaymin.io/docs

  note: These are API-key scopes ("Each API key has scopes that control what it can access"), not OAuth2 scopes; the OpenAPI declares only BearerAuth/ApiKeyAuth. Missing scope returns 403 INSUFFICIENT_PERMISSIONS. An older blog post (https://www.callpaymin.io/org/blog/securing-your-api-keys) lists different names (calls:create, users:manage, webhooks:manage) that the current reference does not use; they are recorded under legacy_blog_scopes.

  scopes:

  - {name: ''calls:read'', description: List & get calls}

  - {name: ''calls:write'', description: ''Create, start, end calls''}

  - {name: ''chats:read'', description: List & get chats}

  - {name: ''chats:write'', description: ''Create chats, send messages''}

  - {name: ''rooms:read'', description: List & get rooms}

  - {name: ''rooms:write'', description: ''Create, join, close rooms''}

  - {name: ''billing:read'', description: View balances & transactions}

  - {name: ''billing:write'', description: ''Add payment method, charge cards''}

  - {name: ''experts:read'', description: List & get experts}

  - {name: ''experts:write'', description: ''Create, update, payouts, KYC''}

  - {name: ''jobs:read'', description: List jobs & applications}

  - {name: ''jobs:write'', description: ''Create jobs, review applications''}

  - {name: ''work_sessions:read'', description: View sessions & files}

  - {name: ''work_sessions:write'', description: ''Create sessions, upload files''}

  - {name: ''organization:read'', description: View org settings}

  - {name: ''organization:write'', description: ''Update settings, manage team''}

  - {name: ''summaries:read'', description: View summaries}

  - {name: ''summaries:write'', description: Generate summaries}

  legacy_blog_scopes: [''calls:create'', ''calls:read'', ''users:manage'', ''billing:read'', ''webhooks:manage'']

  '
source_yaml_url: https://artifacts.apis.io/callpaymin-io/scopes/callpaymin-io-scopes.yml
summary_line: 18 scopes
tags:
- Company
- Expert Marketplace
- Pay-per-minute
- Video Calls
- Voice Calls
- Paid Meetings
- Freelance Work
- Payments
token_bound: false
token_urls: []
---
