---
api_specs:
- filename: delivrie-io-ai-writing-api-openapi.yml
  format: yaml
  label: Delivrie AI writing API
  slug: delivrie-io-ai-writing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-ai-writing-api-openapi.yml
- filename: delivrie-io-api-keys-api-openapi.yml
  format: yaml
  label: Delivrie API keys API
  slug: delivrie-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-api-keys-api-openapi.yml
- filename: delivrie-io-automations-api-openapi.yml
  format: yaml
  label: Delivrie Automations API
  slug: delivrie-io-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-automations-api-openapi.yml
- filename: delivrie-io-broadcasts-api-openapi.yml
  format: yaml
  label: Delivrie Broadcasts API
  slug: delivrie-io-broadcasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-broadcasts-api-openapi.yml
- filename: delivrie-io-contacts-api-openapi.yml
  format: yaml
  label: Delivrie Contacts API
  slug: delivrie-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-contacts-api-openapi.yml
- filename: delivrie-io-domains-api-openapi.yml
  format: yaml
  label: Delivrie Domains API
  slug: delivrie-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-domains-api-openapi.yml
- filename: delivrie-io-emails-api-openapi.yml
  format: yaml
  label: Delivrie Emails API
  slug: delivrie-io-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-emails-api-openapi.yml
- filename: delivrie-io-events-api-openapi.yml
  format: yaml
  label: Delivrie Events API
  slug: delivrie-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-events-api-openapi.yml
- filename: delivrie-io-inbox-api-openapi.yml
  format: yaml
  label: Delivrie Inbox API
  slug: delivrie-io-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-inbox-api-openapi.yml
- filename: delivrie-io-metrics-logs-api-openapi.yml
  format: yaml
  label: Delivrie Metrics & logs API
  slug: delivrie-io-metrics-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-metrics-logs-api-openapi.yml
- filename: delivrie-io-pods-api-openapi.yml
  format: yaml
  label: Delivrie Pods API
  slug: delivrie-io-pods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-pods-api-openapi.yml
- filename: delivrie-io-suppressions-api-openapi.yml
  format: yaml
  label: Delivrie Suppressions API
  slug: delivrie-io-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-suppressions-api-openapi.yml
- filename: delivrie-io-templates-api-openapi.yml
  format: yaml
  label: Delivrie Templates API
  slug: delivrie-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-templates-api-openapi.yml
- filename: delivrie-io-webhooks-api-openapi.yml
  format: yaml
  label: Delivrie Webhooks API
  slug: delivrie-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-webhooks-api-openapi.yml
- filename: delivrie-io-subaccounts-api-openapi.yml
  format: yaml
  label: Delivrie Subaccounts API
  slug: delivrie-io-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/delivrie-io/openapi/delivrie-io-subaccounts-api-openapi.yml
authorization_urls: []
description: ''
docs: https://delivrie.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Delivrie Scopes
name_suffix: OAuth Scopes
note: Scopes apply to OAuth connections to the MCP server (resource https://delivrie.io/api/mcp, authorization server https://delivrie.io). Each documented MCP tool carries one of these scopes on the docs tool table. The REST API itself uses bearer API keys with full_access / sending_access permissions, not OAuth scopes.
oauth_evidence: true
overview: 'Delivrie publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Delivrie API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Delivrie
provider_slug: delivrie-io
schemes: []
scope_count: 3
scope_names:
- send
- read
- manage
scopes:
- description: Sending and conversation actions
  flows: []
  scope: send
- description: Read-only listing and retrieval
  flows: []
  scope: read
- description: Create, update and delete account resources
  flows: []
  scope: manage
slug: delivrie-io-scopes
source_filename: delivrie-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Delivrie OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://delivrie.io/.well-known/oauth-protected-resource\ndocs: https://delivrie.io/docs/mcp\nnote: Scopes apply to OAuth connections to the MCP server (resource https://delivrie.io/api/mcp, authorization server https://delivrie.io). Each documented MCP tool carries one of these scopes on the docs\n  tool table. The REST API itself uses bearer API keys with full_access / sending_access permissions, not OAuth scopes.\nscopes:\n- name: send\n  description: Sending and conversation actions\n  tools:\n  - send_email\n  - send_batch\n  - reschedule_email\n  - cancel_email\n  - forward_email\n  - reply_to_thread\n  - update_thread\n  - add_thread_note\n  - create_draft\n  - update_draft\n  - send_draft\n  - discard_draft\n  - run_inbox_agent\n  - send_event\n- name: read\n  description: Read-only listing and retrieval\n  tools:\n  - list_emails\n  - get_email\n  - list_received_emails\n  - list_inboxes\n\
  \  - list_inbox_threads\n  - get_inbox_thread\n  - list_inbox_labels\n  - list_drafts\n  - list_domains\n  - get_domain\n  - verify_domain\n  - list_contacts\n  - get_contact\n  - list_contact_properties\n  - list_segments\n  - list_topics\n  - list_broadcasts\n  - get_broadcast\n  - list_templates\n  - get_template\n  - list_automations\n  - get_automation\n  - list_automation_runs\n  - list_events\n  - list_webhooks\n  - list_webhook_events\n  - list_broadcast_recipients\n  - list_broadcast_links\n  - list_segment_contacts\n  - get_contact_import\n  - list_attachments\n  - get_email_content\n  - list_suppressions\n  - get_metrics\n  - list_logs\n  - get_log\n  - get_usage\n  - list_api_keys\n  - get_sending_status\n  - list_held_emails\n- name: manage\n  description: Create, update and delete account resources\n  tools:\n  - create_inbox\n  - update_inbox\n  - create_domain\n  - update_domain\n  - delete_domain\n  - claim_domain\n  - verify_domain_claim\n  - create_contact\n  - update_contact\n\
  \  - delete_contact\n  - create_segment\n  - add_contacts_to_segment\n  - delete_segment\n  - create_broadcast\n  - send_broadcast\n  - cancel_broadcast\n  - create_template\n  - publish_template\n  - create_automation\n  - publish_automation\n  - pause_automation\n  - resume_automation\n  - create_webhook\n  - update_webhook\n  - delete_webhook\n  - test_webhook\n  - replay_webhook_delivery\n  - update_broadcast\n  - duplicate_broadcast\n  - duplicate_automation\n  - update_template\n  - duplicate_template\n  - update_segment\n  - remove_contacts_from_segment\n  - import_contacts\n  - share_email\n  - update_api_key\n  - edit_email_content\n  - ai_draft_email\n  - add_suppression\n  - remove_suppression\n  - pause_sending\n"
source_yaml_url: https://artifacts.apis.io/delivrie-io/scopes/delivrie-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Email
- Transactional Email
- Email Marketing
- AI Agents
- MCP
- Inbox
- Webhook
- Developer Tools
- SMTP
token_bound: false
token_urls: []
---
