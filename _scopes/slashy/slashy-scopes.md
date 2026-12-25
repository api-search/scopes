---
api_specs:
- filename: slashy-account-api-openapi.yml
  format: yaml
  label: Slashy Account API
  slug: slashy-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-account-api-openapi.yml
- filename: slashy-analytics-api-openapi.yml
  format: yaml
  label: Slashy Analytics API
  slug: slashy-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-analytics-api-openapi.yml
- filename: slashy-calendar-api-openapi.yml
  format: yaml
  label: Slashy Calendar API
  slug: slashy-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-calendar-api-openapi.yml
- filename: slashy-directory-api-openapi.yml
  format: yaml
  label: Slashy Directory API
  slug: slashy-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-directory-api-openapi.yml
- filename: slashy-exports-api-openapi.yml
  format: yaml
  label: Slashy Exports API
  slug: slashy-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-exports-api-openapi.yml
- filename: slashy-mail-api-openapi.yml
  format: yaml
  label: Slashy Mail API
  slug: slashy-mail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slashy/openapi/slashy-mail-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: derived
name: Slashy Scopes
name_suffix: OAuth Scopes
note: 'These are Enterprise API key scopes declared per operation in the provider-hosted OpenAPI descriptions (**Scope:** lines). They are not OAuth2 scopes: the spec declares only an http bearer scheme. The Slashy MCP server (https://mcp.slashy.com/mcp) uses OAuth sign-in per the docs, but no MCP scope list is published.'
oauth_evidence: true
overview: 'Slashy publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Slashy API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Slashy
provider_slug: slashy
schemes: []
scope_count: 6
scope_names:
- directory.read
- directory.write
- mail.metadata.read
- mail.content.read
- calendar.read
- analytics.read
scopes:
- description: List members and inboxes the key can read.
  flows: []
  scope: directory.read
- description: Read the org chart and change who reads whose mail (the one thing a key can change).
  flows: []
  scope: directory.write
- description: Read thread/message metadata, search, and create/read Parquet exports.
  flows: []
  scope: mail.metadata.read
- description: Adds subjects, snippets, bodies, attachment names, free-text search and attachment downloads.
  flows: []
  scope: mail.content.read
- description: Read events on the member's own primary calendar.
  flows: []
  scope: calendar.read
- description: Read team response-time and volume analytics.
  flows: []
  scope: analytics.read
slug: slashy-scopes
source_filename: slashy-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: https://api.slashy.com/v1/openapi.json\nnote: 'These are Enterprise API key scopes declared per operation in the provider-hosted OpenAPI descriptions (**Scope:** lines). They are not OAuth2 scopes: the spec declares only an http bearer scheme. The Slashy MCP server (https://mcp.slashy.com/mcp) uses OAuth sign-in per the docs, but no MCP scope list is published.'\nscopes:\n- name: directory.read\n  description: List members and inboxes the key can read.\n  operations:\n  - listMembers\n  - listInboxes\n- name: directory.write\n  description: Read the org chart and change who reads whose mail (the one thing a key can change).\n  operations:\n  - getOrgChart\n  - updateMemberReporting\n- name: mail.metadata.read\n  description: Read thread/message metadata, search, and create/read Parquet exports.\n  operations:\n  - listThreads\n  - getThread\n  - searchMessages\n  - createExport\n  - listExports\n  - getExport\n- name: mail.content.read\n\
  \  description: Adds subjects, snippets, bodies, attachment names, free-text search and attachment downloads.\n  operations:\n  - getAttachment\n- name: calendar.read\n  description: Read events on the member's own primary calendar.\n  operations:\n  - listCalendarEvents\n- name: analytics.read\n  description: Read team response-time and volume analytics.\n  operations:\n  - getTeamAnalytics\n"
source_yaml_url: https://artifacts.apis.io/slashy/scopes/slashy-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Email
- Artificial Intelligence
- Productivity
- Calendar
- Scheduling
- Model Context Protocol
- Y Combinator
token_bound: false
token_urls: []
---
