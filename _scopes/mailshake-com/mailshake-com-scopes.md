---
api_specs:
- filename: mailshake-com-activity-api-openapi.yml
  format: yaml
  label: Mailshake Activity API
  slug: mailshake-com-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-activity-api-openapi.yml
- filename: mailshake-com-auth-api-openapi.yml
  format: yaml
  label: Mailshake Auth API
  slug: mailshake-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-auth-api-openapi.yml
- filename: mailshake-com-campaigns-api-openapi.yml
  format: yaml
  label: Mailshake Campaigns API
  slug: mailshake-com-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-campaigns-api-openapi.yml
- filename: mailshake-com-leads-api-openapi.yml
  format: yaml
  label: Mailshake Leads API
  slug: mailshake-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-leads-api-openapi.yml
- filename: mailshake-com-push-api-openapi.yml
  format: yaml
  label: Mailshake Push API
  slug: mailshake-com-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-push-api-openapi.yml
- filename: mailshake-com-recipients-api-openapi.yml
  format: yaml
  label: Mailshake Recipients API
  slug: mailshake-com-recipients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-recipients-api-openapi.yml
- filename: mailshake-com-replies-api-openapi.yml
  format: yaml
  label: Mailshake Replies API
  slug: mailshake-com-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-replies-api-openapi.yml
- filename: mailshake-com-senders-api-openapi.yml
  format: yaml
  label: Mailshake Senders API
  slug: mailshake-com-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-senders-api-openapi.yml
- filename: mailshake-com-tasks-api-openapi.yml
  format: yaml
  label: Mailshake Tasks API
  slug: mailshake-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-tasks-api-openapi.yml
- filename: mailshake-com-team-api-openapi.yml
  format: yaml
  label: Mailshake Team API
  slug: mailshake-com-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-team-api-openapi.yml
- filename: mailshake-com-unsubscribes-api-openapi.yml
  format: yaml
  label: Mailshake Unsubscribes API
  slug: mailshake-com-unsubscribes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailshake-com/openapi/mailshake-com-unsubscribes-api-openapi.yml
authorization_urls:
- https://app.mailshake.com/oauth/
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Mailshake Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Mailshake publishes 16 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Mailshake API on a user''s behalf.


  Tokens are issued from https://api.mailshake.com/2017-04-01/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Mailshake
provider_slug: mailshake-com
schemes:
- flows:
  - authorizationUrl: https://app.mailshake.com/oauth/
    flow: authorizationCode
    tokenUrl: https://api.mailshake.com/2017-04-01/token
  name: oauth2
  source: openapi/mailshake-com-openapi.json
scope_count: 16
scope_names:
- campaign-read
- campaign-write
- campaigns:read
- campaigns:write
- datafinder:spend
- leads:read
- leads:write
- recipients:read
- recipients:write
- replies:read
- replies:send
- senders:read
- senders:write
- stats:read
- team:read
- webhooks:manage
scopes:
- description: Legacy. Grants every `:read` scope.
  flows:
  - authorizationCode
  scope: campaign-read
- description: Legacy. Grants every `:write` scope and webhooks:manage, but not replies:send or datafinder:spend.
  flows:
  - authorizationCode
  scope: campaign-write
- description: Read campaigns, their activity (sent, opens, clicks) and exports.
  flows:
  - authorizationCode
  scope: campaigns:read
- description: Create, pause and resume campaigns.
  flows:
  - authorizationCode
  scope: campaigns:write
- description: Spend Data Finder credits. Never implied by campaign-write.
  flows:
  - authorizationCode
  scope: datafinder:spend
- description: Read leads and lead activity.
  flows:
  - authorizationCode
  scope: leads:read
- description: Create, close, ignore and reopen leads.
  flows:
  - authorizationCode
  scope: leads:write
- description: Read recipients.
  flows:
  - authorizationCode
  scope: recipients:read
- description: Add, pause, resume and unsubscribe recipients.
  flows:
  - authorizationCode
  scope: recipients:write
- description: Read replies.
  flows:
  - authorizationCode
  scope: replies:read
- description: Send email replies on your behalf. Never implied by campaign-write.
  flows:
  - authorizationCode
  scope: replies:send
- description: Read sending mailboxes.
  flows:
  - authorizationCode
  scope: senders:read
- description: Add, update and remove sending mailboxes.
  flows:
  - authorizationCode
  scope: senders:write
- description: Read campaign and mailbox statistics.
  flows:
  - authorizationCode
  scope: stats:read
- description: Read team members and team info.
  flows:
  - authorizationCode
  scope: team:read
- description: Create and delete webhook (push) subscriptions.
  flows:
  - authorizationCode
  scope: webhooks:manage
slug: mailshake-com-scopes
source_filename: mailshake-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/mailshake-com-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/mailshake-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.mailshake.com/oauth/\n    tokenUrl: https://api.mailshake.com/2017-04-01/token\nscopes:\n- scope: campaign-read\n  description: Legacy. Grants every `:read` scope.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: campaign-write\n  description: Legacy. Grants every `:write` scope and webhooks:manage, but not replies:send\n    or datafinder:spend.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: campaigns:read\n  description: Read campaigns, their activity (sent, opens, clicks) and exports.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: campaigns:write\n  description: Create, pause and resume campaigns.\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: datafinder:spend\n  description: Spend Data Finder credits. Never implied by campaign-write.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: leads:read\n  description: Read leads and lead activity.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: leads:write\n  description: Create, close, ignore and reopen leads.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: recipients:read\n  description: Read recipients.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: recipients:write\n  description: Add, pause, resume and unsubscribe recipients.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: replies:read\n  description: Read replies.\n  flows:\n  - authorizationCode\n  sources:\n  -\
  \ openapi/mailshake-com-openapi.json\n- scope: replies:send\n  description: Send email replies on your behalf. Never implied by campaign-write.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: senders:read\n  description: Read sending mailboxes.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: senders:write\n  description: Add, update and remove sending mailboxes.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: stats:read\n  description: Read campaign and mailbox statistics.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: team:read\n  description: Read team members and team info.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n- scope: webhooks:manage\n  description: Create and delete webhook (push) subscriptions.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/mailshake-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/mailshake-com/scopes/mailshake-com-scopes.yml
summary_line: 16 scopes · authorizationCode
tags:
- Company
- Sales
- Outreach
- Automation
- Email
token_bound: false
token_urls:
- https://api.mailshake.com/2017-04-01/token
---
