---
api_specs:
- filename: topo-accounts-api-openapi.yml
  format: yaml
  label: Topo Accounts API
  slug: topo-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-accounts-api-openapi.yml
- filename: topo-activities-api-openapi.yml
  format: yaml
  label: Topo Activities API
  slug: topo-activities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-activities-api-openapi.yml
- filename: topo-calls-api-openapi.yml
  format: yaml
  label: Topo Calls API
  slug: topo-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-calls-api-openapi.yml
- filename: topo-contacts-api-openapi.yml
  format: yaml
  label: Topo Contacts API
  slug: topo-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-contacts-api-openapi.yml
- filename: topo-events-api-openapi.yml
  format: yaml
  label: Topo Events API
  slug: topo-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-events-api-openapi.yml
- filename: topo-me-api-openapi.yml
  format: yaml
  label: Topo Me API
  slug: topo-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-me-api-openapi.yml
- filename: topo-messages-api-openapi.yml
  format: yaml
  label: Topo Messages API
  slug: topo-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-messages-api-openapi.yml
- filename: topo-playbooks-api-openapi.yml
  format: yaml
  label: Topo Playbooks API
  slug: topo-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-playbooks-api-openapi.yml
- filename: topo-search-api-openapi.yml
  format: yaml
  label: Topo Search API
  slug: topo-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-search-api-openapi.yml
- filename: topo-sequence-templates-api-openapi.yml
  format: yaml
  label: Topo Sequence Templates API
  slug: topo-sequence-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-sequence-templates-api-openapi.yml
- filename: topo-sequences-api-openapi.yml
  format: yaml
  label: Topo Sequences API
  slug: topo-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-sequences-api-openapi.yml
- filename: topo-signals-api-openapi.yml
  format: yaml
  label: Topo Signals API
  slug: topo-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-signals-api-openapi.yml
- filename: topo-tasks-api-openapi.yml
  format: yaml
  label: Topo Tasks API
  slug: topo-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-tasks-api-openapi.yml
- filename: topo-threads-api-openapi.yml
  format: yaml
  label: Topo Threads API
  slug: topo-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-threads-api-openapi.yml
- filename: topo-users-api-openapi.yml
  format: yaml
  label: Topo Users API
  slug: topo-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-users-api-openapi.yml
- filename: topo-webhooks-api-openapi.yml
  format: yaml
  label: Topo Webhooks API
  slug: topo-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topo/openapi/topo-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.topo.io/api-reference/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Topo Scopes
name_suffix: OAuth Scopes
note: REST API keys carry resource:action scopes chosen at key creation; the MCP connector OAuth server (auth.topo.io, advertised by https://mcp.topo.io/.well-known/oauth-protected-resource) grants mcp:read / mcp:write. GET /v1/me needs a valid key but no scope. The ApiKeyScope enum also declares crm:read, tools:execute, exclusions:read and exclusions:write, which gate no /v1 REST endpoint today.
oauth_evidence: true
overview: 'Topo publishes 29 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Topo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Topo
provider_slug: topo
schemes: []
scope_count: 29
scope_names:
- contacts:read
- contacts:write
- accounts:read
- accounts:write
- contact_lists:read
- contact_lists:write
- account_lists:read
- account_lists:write
- sequences:read
- sequences:write
- tasks:read
- tasks:write
- calls:write
- contact_exclusions:read
- contact_exclusions:write
- account_exclusions:read
- account_exclusions:write
- activities:read
- messages:read
- events:read
- events:write
- signals:read
- signals:write
- webhooks:read
- webhooks:write
- users:read
- crm:write
- mcp:read
- mcp:write
scopes:
- description: Read contacts and their custom variables
  flows: []
  scope: contacts:read
- description: Upsert contacts, reassign owners, and set or delete contact and account variables
  flows: []
  scope: contacts:write
- description: Read accounts and their custom variables
  flows: []
  scope: accounts:read
- description: Reassign an account's owner and set or delete account variables
  flows: []
  scope: accounts:write
- description: Read contact lists and their entries
  flows: []
  scope: contact_lists:read
- description: Create, update, and delete contact lists; add and remove entries
  flows: []
  scope: contact_lists:write
- description: Read account lists and their entries
  flows: []
  scope: account_lists:read
- description: Create, update, and delete account lists; add and remove entries
  flows: []
  scope: account_lists:write
- description: Read sequences and sequence templates
  flows: []
  scope: sequences:read
- description: Enroll contacts, update variables, pause, resume, and stop sequences
  flows: []
  scope: sequences:write
- description: Read tasks and their message threads
  flows: []
  scope: tasks:read
- description: Create and update to-dos; execute, skip, reopen, reassign, and complete tasks
  flows: []
  scope: tasks:write
- description: Log calls made outside Topo
  flows: []
  scope: calls:write
- description: Read contact exclusion rules
  flows: []
  scope: contact_exclusions:read
- description: Create, update, and delete contact exclusion rules
  flows: []
  scope: contact_exclusions:write
- description: Read account exclusion rules
  flows: []
  scope: account_exclusions:read
- description: Create, update, and delete account exclusion rules
  flows: []
  scope: account_exclusions:write
- description: Read the outreach activity stream
  flows: []
  scope: activities:read
- description: Read message content
  flows: []
  scope: messages:read
- description: Read ingested first-party events
  flows: []
  scope: events:read
- description: Ingest first-party events
  flows: []
  scope: events:write
- description: Read the signal catalog, your signals, and the imports feed
  flows: []
  scope: signals:read
- description: Create, rename, pause, resume, and archive signals
  flows: []
  scope: signals:write
- description: Read webhook subscriptions
  flows: []
  scope: webhooks:read
- description: Create, update, delete, and test webhook subscriptions
  flows: []
  scope: webhooks:write
- description: Read the users in your organization
  flows: []
  scope: users:read
- description: Write properties to the connected CRM record of a contact or an account
  flows: []
  scope: crm:write
- description: Read contacts, accounts, lists, sequences, tasks, inbox threads, activities, exclusions, signals, playbooks and their runs, events, webhooks, CRM deals, workspace members, and your own notifications.
  flows: []
  scope: mcp:read
- description: 'Everything in mcp:read, plus writes on the same records: replies, task outcomes, enrollments, lists, exclusions, sequence templates, signals, playbooks, CRM fields, webhooks, lead search runs, and the read state of your notifications.'
  flows: []
  scope: mcp:write
slug: topo-scopes
source_filename: topo-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Topo scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.topo.io/api-reference/authentication\ndocs: https://docs.topo.io/api-reference/authentication\nconvention: resource:action\nnote: REST API keys carry resource:action scopes chosen at key creation; the MCP connector OAuth server (auth.topo.io, advertised by https://mcp.topo.io/.well-known/oauth-protected-resource) grants mcp:read / mcp:write. GET /v1/me needs a valid key but no scope. The ApiKeyScope enum also declares crm:read, tools:execute, exclusions:read and exclusions:write, which gate no /v1 REST endpoint today.\nscopes:\n- name: contacts:read\n  description: Read contacts and their custom variables\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: contacts:write\n  description: Upsert contacts, reassign owners, and set or delete contact and account variables\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name:\
  \ accounts:read\n  description: Read accounts and their custom variables\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: accounts:write\n  description: Reassign an account's owner and set or delete account variables\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: contact_lists:read\n  description: Read contact lists and their entries\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: contact_lists:write\n  description: Create, update, and delete contact lists; add and remove entries\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: account_lists:read\n  description: Read account lists and their entries\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: account_lists:write\n  description: Create, update, and delete account lists; add and remove entries\n  kind: api-key-scope\n  docs:\
  \ https://docs.topo.io/api-reference/authentication\n- name: sequences:read\n  description: Read sequences and sequence templates\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: sequences:write\n  description: Enroll contacts, update variables, pause, resume, and stop sequences\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: tasks:read\n  description: Read tasks and their message threads\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: tasks:write\n  description: Create and update to-dos; execute, skip, reopen, reassign, and complete tasks\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: calls:write\n  description: Log calls made outside Topo\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: contact_exclusions:read\n  description: Read contact exclusion rules\n  kind: api-key-scope\n\
  \  docs: https://docs.topo.io/api-reference/authentication\n- name: contact_exclusions:write\n  description: Create, update, and delete contact exclusion rules\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: account_exclusions:read\n  description: Read account exclusion rules\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: account_exclusions:write\n  description: Create, update, and delete account exclusion rules\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: activities:read\n  description: Read the outreach activity stream\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: messages:read\n  description: Read message content\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: events:read\n  description: Read ingested first-party events\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n\
  - name: events:write\n  description: Ingest first-party events\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: signals:read\n  description: Read the signal catalog, your signals, and the imports feed\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: signals:write\n  description: Create, rename, pause, resume, and archive signals\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: webhooks:read\n  description: Read webhook subscriptions\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: webhooks:write\n  description: Create, update, delete, and test webhook subscriptions\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: users:read\n  description: Read the users in your organization\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: crm:write\n  description:\
  \ Write properties to the connected CRM record of a contact or an account\n  kind: api-key-scope\n  docs: https://docs.topo.io/api-reference/authentication\n- name: mcp:read\n  description: Read contacts, accounts, lists, sequences, tasks, inbox threads, activities, exclusions, signals, playbooks and their runs, events, webhooks, CRM deals, workspace members, and your own notifications.\n  kind: oauth2-scope\n  docs: https://docs.topo.io/mcp-connector\n- name: mcp:write\n  description: 'Everything in mcp:read, plus writes on the same records: replies, task outcomes, enrollments, lists, exclusions, sequence templates, signals, playbooks, CRM fields, webhooks, lead search runs, and the read state of your notifications.'\n  kind: oauth2-scope\n  docs: https://docs.topo.io/mcp-connector\n"
source_yaml_url: https://artifacts.apis.io/topo/scopes/topo-scopes.yml
summary_line: 29 scopes
tags:
- Company
- Sales
- Sales Automation
- Outbound
- Prospecting
- Lead Generation
- Sales Engagement
- AI Agents
- MCP
- Webhook
token_bound: false
token_urls: []
---
