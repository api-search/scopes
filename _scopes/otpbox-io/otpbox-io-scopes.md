---
authorization_urls: []
description: ''
docs: https://otpbox.io/docs
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: OTPBox Scopes
name_suffix: OAuth Scopes
note: Not OAuth. Organization API keys can be restricted to these scopes at creation; a key with no scopes (including every personal free key) can use everything. A missing scope returns 403 {"error":"insufficient_scope","required":"<scope>"}. GET /api/v1/usage, /metrics, /batches/:id and the /api/v1/identities routes are not gated by a scope.
oauth_evidence: true
overview: 'OTPBox publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the OTPBox API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: OTPBox
provider_slug: otpbox-io
schemes: []
scope_count: 8
scope_names:
- inbox:create
- inbox:read
- inbox:delete
- message:read
- otp:read
- identity:create
- bulk:create
- webhook:manage
scopes:
- description: POST /api/v1/inboxes; MCP create_test_inbox
  flows: []
  scope: inbox:create
- description: GET /api/v1/inboxes, GET /api/v1/inboxes/:id
  flows: []
  scope: inbox:read
- description: DELETE /api/v1/inboxes/:id; MCP delete_inbox, delete_test_identity; also batch and provisioning cancel
  flows: []
  scope: inbox:delete
- description: GET /api/v1/inboxes/:id/messages, /messages/latest, POST /api/v1/inboxes/:id/wait, GET /api/v1/messages/:id; MCP wait_for_email, get_latest_email, search_emails
  flows: []
  scope: message:read
- description: GET /api/v1/inboxes/:id/otp, GET /api/v1/inboxes/:id/links; MCP get_otp, get_verification_link
  flows: []
  scope: otp:read
- description: MCP create_test_identity, create_bulk_test_identities
  flows: []
  scope: identity:create
- description: POST /api/v1/batches; MCP create_batch; provisioning jobs
  flows: []
  scope: bulk:create
- description: GET/POST/DELETE /api/v1/webhooks; MCP register_webhook
  flows: []
  scope: webhook:manage
slug: otpbox-io-scopes
source_filename: otpbox-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-25''

  method: searched

  source: https://otpbox.io/docs

  docs: https://otpbox.io/docs

  type: api-key-scopes

  note: Not OAuth. Organization API keys can be restricted to these scopes at creation; a key with no scopes (including every personal free key) can use everything. A missing scope returns 403 {"error":"insufficient_scope","required":"<scope>"}. GET /api/v1/usage, /metrics, /batches/:id and the /api/v1/identities routes are not gated by a scope.

  scopes:

  - {name: ''inbox:create'', description: ''POST /api/v1/inboxes; MCP create_test_inbox''}

  - {name: ''inbox:read'', description: ''GET /api/v1/inboxes, GET /api/v1/inboxes/:id''}

  - {name: ''inbox:delete'', description: ''DELETE /api/v1/inboxes/:id; MCP delete_inbox, delete_test_identity; also batch and provisioning cancel''}

  - {name: ''message:read'', description: ''GET /api/v1/inboxes/:id/messages, /messages/latest, POST /api/v1/inboxes/:id/wait, GET /api/v1/messages/:id; MCP wait_for_email, get_latest_email, search_emails''}

  - {name: ''otp:read'', description: ''GET /api/v1/inboxes/:id/otp, GET /api/v1/inboxes/:id/links; MCP get_otp, get_verification_link''}

  - {name: ''identity:create'', description: ''MCP create_test_identity, create_bulk_test_identities''}

  - {name: ''bulk:create'', description: ''POST /api/v1/batches; MCP create_batch; provisioning jobs''}

  - {name: ''webhook:manage'', description: ''GET/POST/DELETE /api/v1/webhooks; MCP register_webhook''}

  '
source_yaml_url: https://artifacts.apis.io/otpbox-io/scopes/otpbox-io-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Email
- Temporary Email
- OTP
- Testing
- AI Agents
- MCP
- QA Automation
token_bound: false
token_urls: []
---
