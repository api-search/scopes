---
api_specs:
- filename: tembrica-com-account-api-openapi.yml
  format: yaml
  label: Tembrica Account API
  slug: tembrica-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-account-api-openapi.yml
- filename: tembrica-com-approvals-api-openapi.yml
  format: yaml
  label: Tembrica Approvals API
  slug: tembrica-com-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-approvals-api-openapi.yml
- filename: tembrica-com-billing-api-openapi.yml
  format: yaml
  label: Tembrica Billing API
  slug: tembrica-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-billing-api-openapi.yml
- filename: tembrica-com-discovery-api-openapi.yml
  format: yaml
  label: Tembrica Discovery API
  slug: tembrica-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-discovery-api-openapi.yml
- filename: tembrica-com-feedback-api-openapi.yml
  format: yaml
  label: Tembrica Feedback API
  slug: tembrica-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-feedback-api-openapi.yml
- filename: tembrica-com-files-api-openapi.yml
  format: yaml
  label: Tembrica Files API
  slug: tembrica-com-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-files-api-openapi.yml
- filename: tembrica-com-guide-api-openapi.yml
  format: yaml
  label: Tembrica Guide API
  slug: tembrica-com-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-guide-api-openapi.yml
- filename: tembrica-com-keys-api-openapi.yml
  format: yaml
  label: Tembrica Keys API
  slug: tembrica-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-keys-api-openapi.yml
- filename: tembrica-com-runs-api-openapi.yml
  format: yaml
  label: Tembrica Runs API
  slug: tembrica-com-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-runs-api-openapi.yml
- filename: tembrica-com-start-api-openapi.yml
  format: yaml
  label: Tembrica Start API
  slug: tembrica-com-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-start-api-openapi.yml
- filename: tembrica-com-tools-api-openapi.yml
  format: yaml
  label: Tembrica Tools API
  slug: tembrica-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-tools-api-openapi.yml
- filename: tembrica-com-webhooks-api-openapi.yml
  format: yaml
  label: Tembrica Webhooks API
  slug: tembrica-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-webhooks-api-openapi.yml
- filename: tembrica-com-your-account-api-openapi.yml
  format: yaml
  label: Tembrica Your account API
  slug: tembrica-com-your-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tembrica-com/openapi/tembrica-com-your-account-api-openapi.yml
authorization_urls:
- https://tembrica.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
- x-deviceAuthorization
kind: oauth-scopes
layout: scope
method: derived
name: Tembrica Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Tembrica publishes 26 OAuth 2.0 scopes via the authorizationCode and x-deviceAuthorization flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tembrica API on a user''s behalf.


  Tokens are issued from https://tembrica.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tembrica
provider_slug: tembrica-com
schemes:
- description: 'A connected app, authorized by the account owner (authorization code + PKCE, public clients). Ask for `resource=https://tembrica.com/v1` to call this API (RFC 8707); a token for the MCP address does not open it. Every scope, with what it lets an agent do: /docs/api/permissions. A program without a browser connects with a code its person enters on our site (device authorization, RFC 8628; `x-deviceAuthorization` below — the `deviceAuthorization` flow of OpenAPI 3.2): /docs/api/device.'
  flows:
  - authorizationUrl: https://tembrica.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://tembrica.com/oauth/token
  - flow: x-deviceAuthorization
    tokenUrl: https://tembrica.com/oauth/token
  name: oauth2
  source: openapi/tembrica-com-openapi.yml
scope_count: 26
scope_names:
- account:read
- account:write
- audit:read
- balance:read
- billing:purchase
- billing:read
- bookings:read
- bookings:write
- events
- expert:write
- feedback
- files
- keys:manage
- library:read
- library:write
- preferences:write
- profile:write
- robot_jobs:read
- robot_jobs:write
- runs:read
- support
- tools
- tools:read
- tools:run
- video_widgets:write
- webhooks:manage
scopes:
- description: 'See the account — Read the token balance, usage and the settings of this key, and your account: profile (also while your page is closed), résumé, expert page, facts about you (age group, languages, time zone), preferences and email settings, consents, bookmarks, page views, followers and progress.'
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: account:read
- description: Change API settings — Change the account's API settings, such as the low-balance alert.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: account:write
- description: ''
  flows: []
  scope: audit:read
- description: See the balance and limits — Read the token balance, what this key or app has spent and the spending limits you set.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: balance:read
- description: Open payment pages — Open a page where you can buy tokens. A person pays on it; opening it charges nothing.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: billing:purchase
- description: See payment pages — List the payment pages opened through the API and see whether they were paid.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: billing:read
- description: 'Your bookings with experts — See your bookings with experts, as a client or as the expert: when, with whom, which service and what state it is in. For sessions about health it sees only the time and the state.'
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: bookings:read
- description: Changing bookings — Answer requests, propose another time and cancel your bookings with experts; the other side learns of it at once. Booking a session for you waits for your approval.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: bookings:write
- description: Webhook deliveries — Read the webhooks sent to this key and send one again.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: events
- description: Edit the expert page — Change the text, services, prices and working hours of your expert page; on a published page clients see it at once. Publishing the page waits for your approval.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: expert:write
- description: Send feedback — Send ideas, tool requests and bug reports, and read our answers to them. Your support chat is not included.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: feedback
- description: Upload files — Upload input files for runs, read them back and delete them.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: files
- description: ''
  flows: []
  scope: keys:manage
- description: Read your library — See what My generations keeps and download it by links that work for an hour.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: library:read
- description: Change your library — Delete items from My generations.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: library:write
- description: Change preferences — Change which letters you get, who may message you, your bookmarks and what tools know about you. Withdraw a consent; giving one waits for your approval.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: preferences:write
- description: Edit the profile — Change your name on the site, bio, language, logo subtitle and résumé, remove followers and unfollow pages. Your username, avatar and who sees your page change only with your approval.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: profile:write
- description: 'Robot jobs: read — See your robots, jobs and requests, and the other side’s contact once both of you agree.'
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: robot_jobs:read
- description: 'Robot jobs: act — Publish your robots and jobs, send requests and answer them. It agrees only where you allowed it, and only within your price limit.'
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: robot_jobs:write
- description: Read runs and results — See runs, batches and their result files.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: runs:read
- description: Support and feedback — Read your support chat and write to it (each message is marked with the key or app that sent it); send feedback and bug reports and read the answers.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: support
- description: Run tools (MCP) — Find and run tools of the API catalog — the same ones you can run yourself — stage files for them, read its own runs, see the token balance and the limits you set, open a payment page and send feedback.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: tools
- description: See the tool catalog — Search and describe tools, compare options and estimate what a call would cost.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: tools:read
- description: Run tools — Start runs and batches that spend your tokens, and cancel them.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: tools:run
- description: 'Video widgets — Create and change your video widgets: the clip, the look, the button, the sites and the daily limit; take a widget down or delete it. Showing a widget to visitors waits for your approval. Contacts that visitors left are not visible to it.'
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: video_widgets:write
- description: Manage webhook endpoints — Add, change and remove the addresses the account's events are sent to.
  flows:
  - authorizationCode
  - x-deviceAuthorization
  scope: webhooks:manage
slug: tembrica-com-scopes
source_filename: tembrica-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: derived\nsource: openapi/tembrica-com-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/tembrica-com-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://tembrica.com/oauth/authorize\n    tokenUrl: https://tembrica.com/oauth/token\n  - flow: x-deviceAuthorization\n    tokenUrl: https://tembrica.com/oauth/token\n  description: 'A connected app, authorized by the account owner (authorization code + PKCE,\n    public clients). Ask for `resource=https://tembrica.com/v1` to call this API (RFC 8707);\n    a token for the MCP address does not open it. Every scope, with what it lets an agent do:\n    /docs/api/permissions. A program without a browser connects with a code its person enters\n    on our site (device authorization, RFC 8628; `x-deviceAuthorization` below — the `deviceAuthorization`\n    flow of OpenAPI 3.2): /docs/api/device.'\nscopes:\n- scope: account:read\n  description: 'See the account — Read the\
  \ token balance, usage and the settings of this key,\n    and your account: profile (also while your page is closed), résumé, expert page, facts about\n    you (age group, languages, time zone), preferences and email settings, consents, bookmarks,\n    page views, followers and progress.'\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: account:write\n  description: Change API settings — Change the account's API settings, such as the low-balance\n    alert.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: audit:read\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: balance:read\n  description: See the balance and limits — Read the token balance, what this key or app has\n    spent and the spending limits you set.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: billing:purchase\n\
  \  description: Open payment pages — Open a page where you can buy tokens. A person pays on it;\n    opening it charges nothing.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: billing:read\n  description: See payment pages — List the payment pages opened through the API and see whether\n    they were paid.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: bookings:read\n  description: 'Your bookings with experts — See your bookings with experts, as a client or\n    as the expert: when, with whom, which service and what state it is in. For sessions about\n    health it sees only the time and the state.'\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: bookings:write\n  description: Changing bookings — Answer requests, propose another time and cancel your bookings\n    with experts;\
  \ the other side learns of it at once. Booking a session for you waits for your\n    approval.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: events\n  description: Webhook deliveries — Read the webhooks sent to this key and send one again.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: expert:write\n  description: Edit the expert page — Change the text, services, prices and working hours of\n    your expert page; on a published page clients see it at once. Publishing the page waits\n    for your approval.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: feedback\n  description: Send feedback — Send ideas, tool requests and bug reports, and read our answers\n    to them. Your support chat is not included.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n\
  \  - openapi/tembrica-com-openapi.yml\n- scope: files\n  description: Upload files — Upload input files for runs, read them back and delete them.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: keys:manage\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: library:read\n  description: Read your library — See what My generations keeps and download it by links that\n    work for an hour.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: library:write\n  description: Change your library — Delete items from My generations.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: preferences:write\n  description: Change preferences — Change which letters you get, who may message you, your\n    bookmarks and what tools know about you. Withdraw a consent; giving one waits for your approval.\n\
  \  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: profile:write\n  description: Edit the profile — Change your name on the site, bio, language, logo subtitle\n    and résumé, remove followers and unfollow pages. Your username, avatar and who sees your\n    page change only with your approval.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: robot_jobs:read\n  description: 'Robot jobs: read — See your robots, jobs and requests, and the other side’s\n    contact once both of you agree.'\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: robot_jobs:write\n  description: 'Robot jobs: act — Publish your robots and jobs, send requests and answer them.\n    It agrees only where you allowed it, and only within your price limit.'\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n\
  \  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: runs:read\n  description: Read runs and results — See runs, batches and their result files.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: support\n  description: Support and feedback — Read your support chat and write to it (each message is\n    marked with the key or app that sent it); send feedback and bug reports and read the answers.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: tools\n  description: Run tools (MCP) — Find and run tools of the API catalog — the same ones you can\n    run yourself — stage files for them, read its own runs, see the token balance and the limits\n    you set, open a payment page and send feedback.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: tools:read\n  description: See the\
  \ tool catalog — Search and describe tools, compare options and estimate\n    what a call would cost.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: tools:run\n  description: Run tools — Start runs and batches that spend your tokens, and cancel them.\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: video_widgets:write\n  description: 'Video widgets — Create and change your video widgets: the clip, the look, the\n    button, the sites and the daily limit; take a widget down or delete it. Showing a widget\n    to visitors waits for your approval. Contacts that visitors left are not visible to it.'\n  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n- scope: webhooks:manage\n  description: Manage webhook endpoints — Add, change and remove the addresses the account's\n    events are sent to.\n\
  \  flows:\n  - authorizationCode\n  - x-deviceAuthorization\n  sources:\n  - openapi/tembrica-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/tembrica-com/scopes/tembrica-com-scopes.yml
summary_line: 26 scopes · authorizationCode/x-deviceAuthorization
tags:
- Company
- Tools
- Audio
- Video
- Artificial Intelligence
token_bound: false
token_urls:
- https://tembrica.com/oauth/token
---
