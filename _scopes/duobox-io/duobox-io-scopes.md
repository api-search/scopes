---
api_specs:
- filename: duobox-io-openapi-generated.yml
  format: yaml
  label: Duobox Tools API
  slug: duobox-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/duobox-io/openapi/_ae-authored/duobox-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://duobox.io/en/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Duobox Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Duobox publishes 11 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Duobox API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Duobox
provider_slug: duobox-io
schemes: []
scope_count: 11
scope_names:
- mail:read
- mail:draft
- mail:send
- calendar:read
- calendar:propose
- calendar:write
- company
- openid
- profile
- email
- offline_access
scopes:
- description: See the emails you receive.
  flows: []
  scope: mail:read
- description: Leave them ready, without sending.
  flows: []
  scope: mail:draft
- description: Send from your addresses.
  flows: []
  scope: mail:send
- description: See your events and your free time.
  flows: []
  scope: calendar:read
- description: The ones that invite someone outside wait for your OK.
  flows: []
  scope: calendar:propose
- description: Only in inboxes with Schedule without your OK turned on.
  flows: []
  scope: calendar:write
- description: The team, the plan and the inboxes.
  flows: []
  scope: company
- description: Standard OpenID Connect scope listed in the authorization server metadata scopes_supported and in the MCP endpoint WWW-Authenticate challenge.
  flows: []
  scope: openid
- description: Standard OpenID Connect scope listed in the authorization server metadata scopes_supported and in the MCP endpoint WWW-Authenticate challenge.
  flows: []
  scope: profile
- description: Standard OpenID Connect scope listed in the authorization server metadata scopes_supported and in the MCP endpoint WWW-Authenticate challenge.
  flows: []
  scope: email
- description: Standard OpenID Connect scope listed in the authorization server metadata scopes_supported and in the MCP endpoint WWW-Authenticate challenge.
  flows: []
  scope: offline_access
slug: duobox-io-scopes
source_filename: duobox-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://duobox.io/en/mcp\n- https://mcp.duobox.io/.well-known/oauth-protected-resource\n- https://api.duobox.io/api/auth/webmail/.well-known/oauth-authorization-server\ndocs: https://duobox.io/en/mcp\nscopes:\n- name: mail:read\n  label: Read your mail\n  description: See the emails you receive.\n- name: mail:draft\n  label: Save drafts\n  description: Leave them ready, without sending.\n- name: mail:send\n  label: Send mail\n  description: Send from your addresses.\n- name: calendar:read\n  label: Read your calendar\n  description: See your events and your free time.\n- name: calendar:propose\n  label: Arrange your schedule and propose meetings\n  description: The ones that invite someone outside wait for your OK.\n- name: calendar:write\n  label: Invite without waiting for your OK\n  description: Only in inboxes with Schedule without your OK turned on.\n- name: company\n  label: Manage the company\n  description: The team,\
  \ the plan and the inboxes.\n- name: openid\n  description: Standard OpenID Connect scope listed in the authorization server metadata scopes_supported and in the MCP endpoint WWW-Authenticate challenge.\n- name: profile\n  description: Standard OpenID Connect scope listed in the authorization server metadata scopes_supported and in the MCP endpoint WWW-Authenticate challenge.\n- name: email\n  description: Standard OpenID Connect scope listed in the authorization server metadata scopes_supported and in the MCP endpoint WWW-Authenticate challenge.\n- name: offline_access\n  description: Standard OpenID Connect scope listed in the authorization server metadata scopes_supported and in the MCP endpoint WWW-Authenticate challenge.\nhierarchy: '\"Sending mail includes saving drafts, and saving drafts includes reading.\" (docs)'\nconsent: All permissions start checked at connection time and the user removes what they do not want; a tool needing a removed permission asks for it again.\n"
source_yaml_url: https://artifacts.apis.io/duobox-io/scopes/duobox-io-scopes.yml
summary_line: 11 scopes
tags:
- Company
- Email
- Business Email
- Shared Inbox
- Calendar
- MCP
- AI Agents
- DNS
- Email Deliverability
- Domains
token_bound: false
token_urls: []
---
