---
api_specs:
- filename: fluxmail-ai-cloud-openapi-generated.yml
  format: yaml
  label: Fluxmail Cloud REST API
  slug: fluxmail-cloud-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxmail-ai/openapi/_ae-authored/fluxmail-ai-cloud-openapi-generated.yml
- filename: fluxmail-ai-self-hosted-openapi-generated.yml
  format: yaml
  label: Fluxmail Self-Hosted REST API
  slug: fluxmail-self-hosted-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluxmail-ai/openapi/_ae-authored/fluxmail-ai-self-hosted-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://fluxmail.ai/docs/cloud/permissions
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Fluxmail Scopes
name_suffix: OAuth Scopes
note: Cloud protected-resource metadata advertises scopes_supported mail.read, mail.drafts, mail.organize, mail.trash, mail.send, offline_access; mail.delete is documented as an opt-in permission.
oauth_evidence: true
overview: 'Fluxmail publishes 12 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Fluxmail API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Fluxmail
provider_slug: fluxmail-ai
schemes: []
scope_count: 12
scope_names:
- mail.read
- mail.drafts
- mail.organize
- mail.trash
- mail.send
- mail.delete
- offline_access
- admin.accounts
- admin.api_keys
- admin.audit
- admin.license
- admin.members
scopes:
- description: Search and read emails, threads, and attachments.
  flows: []
  scope: mail.read
- description: Read, create, edit, and delete drafts.
  flows: []
  scope: mail.drafts
- description: Change flags and labels, and create and delete labels. Archive and move emails, create, rename and move folders, and delete empty ones.
  flows: []
  scope: mail.organize
- description: Move emails to Trash and restore them.
  flows: []
  scope: mail.trash
- description: Send email, forward email and schedule sends.
  flows: []
  scope: mail.send
- description: Permanently delete emails (off by default; not available for Gmail in Cloud).
  flows: []
  scope: mail.delete
- description: Refresh tokens for OAuth MCP connections (Cloud).
  flows: []
  scope: offline_access
- description: Administrative capability for self-hosted API keys (requires an administrator owner).
  flows: []
  scope: admin.accounts
- description: Administrative capability for self-hosted API keys (requires an administrator owner).
  flows: []
  scope: admin.api_keys
- description: Administrative capability for self-hosted API keys (requires an administrator owner).
  flows: []
  scope: admin.audit
- description: Administrative capability for self-hosted API keys (requires an administrator owner).
  flows: []
  scope: admin.license
- description: Administrative capability for self-hosted API keys (requires an administrator owner).
  flows: []
  scope: admin.members
slug: fluxmail-ai-scopes
source_filename: fluxmail-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://fluxmail.ai/docs/cloud/permissions\n- https://fluxmail.ai/docs/cloud/mcp\n- https://fluxmail.ai/docs/permissions\n- https://cloud.fluxmail.ai/.well-known/oauth-protected-resource\ndocs: https://fluxmail.ai/docs/cloud/permissions\nscopes:\n- name: mail.read\n  description: Search and read emails, threads, and attachments.\n  surface: cloud+self-hosted\n- name: mail.drafts\n  description: Read, create, edit, and delete drafts.\n  surface: cloud+self-hosted\n- name: mail.organize\n  description: Change flags and labels, and create and delete labels. Archive and move emails, create, rename and move folders, and delete empty ones.\n  surface: cloud+self-hosted\n- name: mail.trash\n  description: Move emails to Trash and restore them.\n  surface: cloud+self-hosted\n- name: mail.send\n  description: Send email, forward email and schedule sends.\n  surface: cloud+self-hosted\n- name: mail.delete\n  description: Permanently\
  \ delete emails (off by default; not available for Gmail in Cloud).\n  surface: cloud+self-hosted\n- name: offline_access\n  description: Refresh tokens for OAuth MCP connections (Cloud).\n  surface: cloud\n- name: admin.accounts\n  description: Administrative capability for self-hosted API keys (requires an administrator owner).\n  surface: self-hosted\n- name: admin.api_keys\n  description: Administrative capability for self-hosted API keys (requires an administrator owner).\n  surface: self-hosted\n- name: admin.audit\n  description: Administrative capability for self-hosted API keys (requires an administrator owner).\n  surface: self-hosted\n- name: admin.license\n  description: Administrative capability for self-hosted API keys (requires an administrator owner).\n  surface: self-hosted\n- name: admin.members\n  description: Administrative capability for self-hosted API keys (requires an administrator owner).\n  surface: self-hosted\nnote: Cloud protected-resource metadata advertises\
  \ scopes_supported mail.read, mail.drafts, mail.organize, mail.trash, mail.send, offline_access; mail.delete is documented as an opt-in permission.\n"
source_yaml_url: https://artifacts.apis.io/fluxmail-ai/scopes/fluxmail-ai-scopes.yml
summary_line: 12 scopes
tags:
- Company
- Email
- MCP
- AI Agents
- Gmail
- Outlook
- IMAP
- Self-Hosted
- Productivity
token_bound: false
token_urls: []
---
