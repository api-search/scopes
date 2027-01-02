---
api_specs:
- filename: mailwarm-account-api-openapi.yml
  format: yaml
  label: Mailwarm Account API
  slug: mailwarm-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-account-api-openapi.yml
- filename: mailwarm-campaigns-api-openapi.yml
  format: yaml
  label: Mailwarm Campaigns API
  slug: mailwarm-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-campaigns-api-openapi.yml
- filename: mailwarm-connection-api-openapi.yml
  format: yaml
  label: Mailwarm Connection API
  slug: mailwarm-connection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-connection-api-openapi.yml
- filename: mailwarm-content-api-openapi.yml
  format: yaml
  label: Mailwarm Content API
  slug: mailwarm-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-content-api-openapi.yml
- filename: mailwarm-deliverability-api-openapi.yml
  format: yaml
  label: Mailwarm Deliverability API
  slug: mailwarm-deliverability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-deliverability-api-openapi.yml
- filename: mailwarm-inbox-providers-api-openapi.yml
  format: yaml
  label: Mailwarm Inbox providers API
  slug: mailwarm-inbox-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-inbox-providers-api-openapi.yml
- filename: mailwarm-meta-api-openapi.yml
  format: yaml
  label: Mailwarm Meta API
  slug: mailwarm-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-meta-api-openapi.yml
- filename: mailwarm-schedule-api-openapi.yml
  format: yaml
  label: Mailwarm Schedule API
  slug: mailwarm-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mailwarm/openapi/mailwarm-schedule-api-openapi.yml
authorization_urls: []
description: ''
docs: https://app.mailwarm.com/developers
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Mailwarm Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares an http bearer scheme, not oauth2; these permissions apply to both API keys (chosen at key creation) and MCP OAuth connections (chosen on the consent screen).
oauth_evidence: true
overview: 'Mailwarm publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Mailwarm API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Mailwarm
provider_slug: mailwarm
schemes: []
scope_count: 3
scope_names:
- platform:read
- platform:write
- platform:credentials
scopes:
- description: View campaigns, schedules, inbox provider weights, custom content, spam scores, domain reports, connection options and account details; also covers previewing a warm-up ramp and requesting a fresh domain report check. Always included.
  flows: []
  scope: platform:read
- description: Create campaigns, change name, daily volume and reply rate, turn them on and off, change schedules, inbox provider weights and custom content, save DKIM selectors. Includes Read. Turning a campaign on sends a test email through its mailbox.
  flows: []
  scope: platform:write
- description: Submit SMTP passwords and email API keys to connect a campaign's mailbox. Requires Make changes. Off unless turned on; Mailwarm never returns the credentials.
  flows: []
  scope: platform:credentials
slug: mailwarm-scopes
source_filename: mailwarm-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://app.mailwarm.com/developers\ndocs: https://app.mailwarm.com/developers\nnote: The OpenAPI declares an http bearer scheme, not oauth2; these permissions apply to both API keys\n  (chosen at key creation) and MCP OAuth connections (chosen on the consent screen).\nscopes:\n- name: platform:read\n  description: View campaigns, schedules, inbox provider weights, custom content, spam scores, domain\n    reports, connection options and account details; also covers previewing a warm-up ramp and requesting\n    a fresh domain report check. Always included.\n  consent_text: View your campaigns, mailboxes, schedules, custom content and warm-up stats\n  operations: [getAccount, listCampaigns, getCampaign, listConnectionOptions, getSchedule, planSchedule,\n    getProviderWeights, listContents, getContent, getContentStrategy, getSpamScore, getDomainReport,\n    refreshDomainReport]\n- name: platform:write\n  description: Create campaigns,\
  \ change name, daily volume and reply rate, turn them on and off, change\n    schedules, inbox provider weights and custom content, save DKIM selectors. Includes Read. Turning\n    a campaign on sends a test email through its mailbox.\n  consent_text: 'Make changes: create and edit campaigns, schedules, provider weights, custom content\n    and DKIM selectors'\n  operations: [createCampaign, updateCampaign, activateCampaign, pauseCampaign, applySchedule, resetSchedule,\n    setProviderWeights, createContent, updateContent, deleteContent, setContentStrategy, setDkimSelectors]\n- name: platform:credentials\n  description: Submit SMTP passwords and email API keys to connect a campaign's mailbox. Requires Make\n    changes. Off unless turned on; Mailwarm never returns the credentials.\n  consent_text: Submit mailbox credentials (SMTP passwords, API keys) on your behalf\n  operations: [connectCampaign]\n"
source_yaml_url: https://artifacts.apis.io/mailwarm/scopes/mailwarm-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Email
- Email Deliverability
- Email Warm-up
- Sender Reputation
- Spam Prevention
- Y Combinator
token_bound: false
token_urls: []
---
