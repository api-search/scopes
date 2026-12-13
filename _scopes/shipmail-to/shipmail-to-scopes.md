---
api_specs:
- filename: shipmail-to-audiences-api-openapi.yml
  format: yaml
  label: Shipmail Audiences API
  slug: shipmail-to-audiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-audiences-api-openapi.yml
- filename: shipmail-to-automations-api-openapi.yml
  format: yaml
  label: Shipmail Automations API
  slug: shipmail-to-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-automations-api-openapi.yml
- filename: shipmail-to-booking-links-api-openapi.yml
  format: yaml
  label: Shipmail Booking Links API
  slug: shipmail-to-booking-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-booking-links-api-openapi.yml
- filename: shipmail-to-booking-pages-api-openapi.yml
  format: yaml
  label: Shipmail Booking Pages API
  slug: shipmail-to-booking-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-booking-pages-api-openapi.yml
- filename: shipmail-to-calendar-api-openapi.yml
  format: yaml
  label: Shipmail Calendar API
  slug: shipmail-to-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-calendar-api-openapi.yml
- filename: shipmail-to-capabilities-api-openapi.yml
  format: yaml
  label: Shipmail Capabilities API
  slug: shipmail-to-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-capabilities-api-openapi.yml
- filename: shipmail-to-customers-api-openapi.yml
  format: yaml
  label: Shipmail Customers API
  slug: shipmail-to-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-customers-api-openapi.yml
- filename: shipmail-to-domains-api-openapi.yml
  format: yaml
  label: Shipmail Domains API
  slug: shipmail-to-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-domains-api-openapi.yml
- filename: shipmail-to-event-queues-api-openapi.yml
  format: yaml
  label: Shipmail Event Queues API
  slug: shipmail-to-event-queues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-event-queues-api-openapi.yml
- filename: shipmail-to-mailboxes-api-openapi.yml
  format: yaml
  label: Shipmail Mailboxes API
  slug: shipmail-to-mailboxes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-mailboxes-api-openapi.yml
- filename: shipmail-to-members-api-openapi.yml
  format: yaml
  label: Shipmail Members API
  slug: shipmail-to-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-members-api-openapi.yml
- filename: shipmail-to-messages-api-openapi.yml
  format: yaml
  label: Shipmail Messages API
  slug: shipmail-to-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-messages-api-openapi.yml
- filename: shipmail-to-newsletters-api-openapi.yml
  format: yaml
  label: Shipmail Newsletters API
  slug: shipmail-to-newsletters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-newsletters-api-openapi.yml
- filename: shipmail-to-organization-api-openapi.yml
  format: yaml
  label: Shipmail Organization API
  slug: shipmail-to-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-organization-api-openapi.yml
- filename: shipmail-to-smtp-credentials-api-openapi.yml
  format: yaml
  label: Shipmail SMTP Credentials API
  slug: shipmail-to-smtp-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-smtp-credentials-api-openapi.yml
- filename: shipmail-to-status-api-openapi.yml
  format: yaml
  label: Shipmail Status API
  slug: shipmail-to-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-status-api-openapi.yml
- filename: shipmail-to-suppressions-api-openapi.yml
  format: yaml
  label: Shipmail Suppressions API
  slug: shipmail-to-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-suppressions-api-openapi.yml
- filename: shipmail-to-templates-api-openapi.yml
  format: yaml
  label: Shipmail Templates API
  slug: shipmail-to-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-templates-api-openapi.yml
- filename: shipmail-to-threads-api-openapi.yml
  format: yaml
  label: Shipmail Threads API
  slug: shipmail-to-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-threads-api-openapi.yml
- filename: shipmail-to-transactional-email-api-openapi.yml
  format: yaml
  label: Shipmail Transactional Email API
  slug: shipmail-to-transactional-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-transactional-email-api-openapi.yml
- filename: shipmail-to-webhooks-api-openapi.yml
  format: yaml
  label: Shipmail Webhooks API
  slug: shipmail-to-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shipmail-to/openapi/shipmail-to-webhooks-api-openapi.yml
authorization_urls:
- https://shipmail.to/api/auth/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Shipmail Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Shipmail publishes 45 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Shipmail API on a user''s behalf.


  Tokens are issued from https://shipmail.to/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Shipmail
provider_slug: shipmail-to
schemes:
- description: 'OAuth 2.1 for agents and command-line tools. Register a public client with dynamic client registration (https://shipmail.to/api/auth/oauth2/register), then use the authorization code flow with PKCE (S256) and resource=https://shipmail.to/api/v1 on the authorize and token requests. Send the access token as Authorization: Bearer <token>. OAuth scopes use the API key scope names. A token that names API scopes can use only those, and only within the organizations and access approved on the consent page. A token that names no API scope, only openid, profile, email or offline_access, can do everything the consent page approved. A request outside the token''s scopes gets 403 with WWW-Authenticate: Bearer error="insufficient_scope" and the scope it needs. Tokens issued for https://shipmail.to/api/mcp are rejected. Protected resource metadata: https://shipmail.to/.well-known/oauth-protected-resource/api/v1.'
  flows:
  - authorizationUrl: https://shipmail.to/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://shipmail.to/api/auth/oauth2/token
  name: oauth2
  source: openapi/shipmail-to-openapi.json
scope_count: 45
scope_names:
- audiences:read
- audiences:write
- automations:read
- automations:write
- booking_pages:read
- booking_pages:write
- calendar:read
- calendar:write
- customers:read
- customers:write
- domains:read
- domains:write
- drafts:compose
- drafts:send
- drafts:write
- email
- mailbox_credentials:read
- mailbox_credentials:write
- mailbox_forwarding:read
- mailbox_forwarding:write
- mailbox_rules:read
- mailbox_rules:write
- mailboxes:export
- mailboxes:read
- mailboxes:write
- members:read
- members:write
- messages:read
- messages:review
- messages:send
- messages:write
- newsletters:read
- newsletters:write
- offline_access
- openid
- organization:read
- organization:write
- profile
- suppressions:read
- suppressions:write
- templates:read
- templates:write
- threads:read
- webhooks:read
- webhooks:write
scopes:
- description: List and retrieve newsletter audiences and their subscribers.
  flows:
  - authorizationCode
  scope: audiences:read
- description: Create audiences and add, update, or remove their subscribers.
  flows:
  - authorizationCode
  scope: audiences:write
- description: List and retrieve assistant automations.
  flows:
  - authorizationCode
  scope: automations:read
- description: Create, update, and manually run assistant automations.
  flows:
  - authorizationCode
  scope: automations:write
- description: List and retrieve booking pages.
  flows:
  - authorizationCode
  scope: booking_pages:read
- description: Create, update, and delete booking pages.
  flows:
  - authorizationCode
  scope: booking_pages:write
- description: List and retrieve calendar events and open availability.
  flows:
  - authorizationCode
  scope: calendar:read
- description: Create, update, and delete calendar events.
  flows:
  - authorizationCode
  scope: calendar:write
- description: List and retrieve customers, reply times, and customer fields.
  flows:
  - authorizationCode
  scope: customers:read
- description: Create, update, sync, and delete customers.
  flows:
  - authorizationCode
  scope: customers:write
- description: List, retrieve, and verify domains.
  flows:
  - authorizationCode
  scope: domains:read
- description: Create, update, and delete domains.
  flows:
  - authorizationCode
  scope: domains:write
- description: Save new-message drafts to a mailbox's Drafts folder for review. Cannot send.
  flows:
  - authorizationCode
  scope: drafts:compose
- description: Send reply drafts that already exist. Cannot write new email.
  flows:
  - authorizationCode
  scope: drafts:send
- description: Create agent-safe reply drafts with server-derived recipients.
  flows:
  - authorizationCode
  scope: drafts:write
- description: Read your account email address.
  flows:
  - authorizationCode
  scope: email
- description: List revocable app passwords and transactional SMTP credentials for allowed mailboxes.
  flows:
  - authorizationCode
  scope: mailbox_credentials:read
- description: Set primary mailbox passwords, and create and revoke app passwords and transactional SMTP credentials for allowed mailboxes.
  flows:
  - authorizationCode
  scope: mailbox_credentials:write
- description: List forwarding destinations for allowed mailboxes.
  flows:
  - authorizationCode
  scope: mailbox_forwarding:read
- description: Create and remove forwarding destinations for allowed mailboxes.
  flows:
  - authorizationCode
  scope: mailbox_forwarding:write
- description: List deterministic server-side rules for allowed mailboxes.
  flows:
  - authorizationCode
  scope: mailbox_rules:read
- description: Create, replace, and remove deterministic rules for allowed mailboxes.
  flows:
  - authorizationCode
  scope: mailbox_rules:write
- description: Create and download mailbox content exports.
  flows:
  - authorizationCode
  scope: mailboxes:export
- description: List and retrieve mailboxes.
  flows:
  - authorizationCode
  scope: mailboxes:read
- description: Create, update, suspend, resume, and delete mailboxes. Does not include setting mailbox passwords.
  flows:
  - authorizationCode
  scope: mailboxes:write
- description: List and retrieve organization members.
  flows:
  - authorizationCode
  scope: members:read
- description: Invite people, cancel invitations, and share or unshare mailboxes with members.
  flows:
  - authorizationCode
  scope: members:write
- description: List and retrieve messages.
  flows:
  - authorizationCode
  scope: messages:read
- description: Inspect and release messages held by API-agent security review.
  flows:
  - authorizationCode
  scope: messages:review
- description: Send messages, replies, and approved reply drafts.
  flows:
  - authorizationCode
  scope: messages:send
- description: Update, move, delete, and inject sandbox messages.
  flows:
  - authorizationCode
  scope: messages:write
- description: List and retrieve newsletter drafts and campaigns.
  flows:
  - authorizationCode
  scope: newsletters:read
- description: Create, update, test, schedule, cancel, and resume newsletters.
  flows:
  - authorizationCode
  scope: newsletters:write
- description: Receive a refresh token.
  flows:
  - authorizationCode
  scope: offline_access
- description: Sign in with your Shipmail account.
  flows:
  - authorizationCode
  scope: openid
- description: 'Read organization settings: default timezone and AI settings.'
  flows:
  - authorizationCode
  scope: organization:read
- description: 'Change organization settings: default timezone, and whether AI models are on.'
  flows:
  - authorizationCode
  scope: organization:write
- description: Read your name.
  flows:
  - authorizationCode
  scope: profile
- description: List suppressed recipient addresses.
  flows:
  - authorizationCode
  scope: suppressions:read
- description: Remove addresses from the suppression list.
  flows:
  - authorizationCode
  scope: suppressions:write
- description: List, retrieve, and render email templates and their versions.
  flows:
  - authorizationCode
  scope: templates:read
- description: Create, update, publish, restore, and delete email templates.
  flows:
  - authorizationCode
  scope: templates:write
- description: List threads and retrieve thread messages.
  flows:
  - authorizationCode
  scope: threads:read
- description: List webhooks, retrieve webhooks, and list deliveries.
  flows:
  - authorizationCode
  scope: webhooks:read
- description: Create, update, delete, test, and rotate webhooks.
  flows:
  - authorizationCode
  scope: webhooks:write
slug: shipmail-to-scopes
source_filename: shipmail-to-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/shipmail-to-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/shipmail-to-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://shipmail.to/api/auth/oauth2/authorize\n    tokenUrl: https://shipmail.to/api/auth/oauth2/token\n  description: 'OAuth 2.1 for agents and command-line tools. Register a public client with dynamic\n    client registration (https://shipmail.to/api/auth/oauth2/register), then use the authorization\n    code flow with PKCE (S256) and resource=https://shipmail.to/api/v1 on the authorize and\n    token requests. Send the access token as Authorization: Bearer <token>. OAuth scopes use\n    the API key scope names. A token that names API scopes can use only those, and only within\n    the organizations and access approved on the consent page. A token that names no API scope,\n    only openid, profile, email or offline_access, can do everything the consent page approved.\n\
  \    A request outside the token''s scopes gets 403 with WWW-Authenticate: Bearer error=\"insufficient_scope\"\n    and the scope it needs. Tokens issued for https://shipmail.to/api/mcp are rejected. Protected\n    resource metadata: https://shipmail.to/.well-known/oauth-protected-resource/api/v1.'\nscopes:\n- scope: audiences:read\n  description: List and retrieve newsletter audiences and their subscribers.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: audiences:write\n  description: Create audiences and add, update, or remove their subscribers.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: automations:read\n  description: List and retrieve assistant automations.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: automations:write\n  description: Create, update, and manually run assistant automations.\n  flows:\n  - authorizationCode\n  sources:\n  -\
  \ openapi/shipmail-to-openapi.json\n- scope: booking_pages:read\n  description: List and retrieve booking pages.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: booking_pages:write\n  description: Create, update, and delete booking pages.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: calendar:read\n  description: List and retrieve calendar events and open availability.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: calendar:write\n  description: Create, update, and delete calendar events.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: customers:read\n  description: List and retrieve customers, reply times, and customer fields.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: customers:write\n  description: Create, update, sync, and delete customers.\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: domains:read\n  description: List, retrieve, and verify domains.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: domains:write\n  description: Create, update, and delete domains.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: drafts:compose\n  description: Save new-message drafts to a mailbox's Drafts folder for review. Cannot send.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: drafts:send\n  description: Send reply drafts that already exist. Cannot write new email.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: drafts:write\n  description: Create agent-safe reply drafts with server-derived recipients.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: email\n  description: Read your\
  \ account email address.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: mailbox_credentials:read\n  description: List revocable app passwords and transactional SMTP credentials for allowed mailboxes.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: mailbox_credentials:write\n  description: Set primary mailbox passwords, and create and revoke app passwords and transactional\n    SMTP credentials for allowed mailboxes.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: mailbox_forwarding:read\n  description: List forwarding destinations for allowed mailboxes.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: mailbox_forwarding:write\n  description: Create and remove forwarding destinations for allowed mailboxes.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: mailbox_rules:read\n\
  \  description: List deterministic server-side rules for allowed mailboxes.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: mailbox_rules:write\n  description: Create, replace, and remove deterministic rules for allowed mailboxes.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: mailboxes:export\n  description: Create and download mailbox content exports.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: mailboxes:read\n  description: List and retrieve mailboxes.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: mailboxes:write\n  description: Create, update, suspend, resume, and delete mailboxes. Does not include setting\n    mailbox passwords.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: members:read\n  description: List and retrieve organization members.\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: members:write\n  description: Invite people, cancel invitations, and share or unshare mailboxes with members.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: messages:read\n  description: List and retrieve messages.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: messages:review\n  description: Inspect and release messages held by API-agent security review.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: messages:send\n  description: Send messages, replies, and approved reply drafts.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: messages:write\n  description: Update, move, delete, and inject sandbox messages.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: newsletters:read\n  description:\
  \ List and retrieve newsletter drafts and campaigns.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: newsletters:write\n  description: Create, update, test, schedule, cancel, and resume newsletters.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: offline_access\n  description: Receive a refresh token.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: openid\n  description: Sign in with your Shipmail account.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: organization:read\n  description: 'Read organization settings: default timezone and AI settings.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: organization:write\n  description: 'Change organization settings: default timezone, and whether AI models are on.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n\
  - scope: profile\n  description: Read your name.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: suppressions:read\n  description: List suppressed recipient addresses.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: suppressions:write\n  description: Remove addresses from the suppression list.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: templates:read\n  description: List, retrieve, and render email templates and their versions.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: templates:write\n  description: Create, update, publish, restore, and delete email templates.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: threads:read\n  description: List threads and retrieve thread messages.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n\
  - scope: webhooks:read\n  description: List webhooks, retrieve webhooks, and list deliveries.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n- scope: webhooks:write\n  description: Create, update, delete, test, and rotate webhooks.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/shipmail-to-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/shipmail-to/scopes/shipmail-to-scopes.yml
summary_line: 45 scopes · authorizationCode
tags:
- Email
- Business
- Artificial Intelligence
- Collaboration
token_bound: false
token_urls:
- https://shipmail.to/api/auth/oauth2/token
---
