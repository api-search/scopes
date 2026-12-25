---
authorization_urls: []
description: ''
docs: https://docs.opsera.io/api-platform-and-integration/opsera-api-platform
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Opsera Scopes
name_suffix: OAuth Scopes
note: Opsera tokens are not OAuth 2.0; scopes are personal-access-token scopes chosen at creation. Docs name them both by portal label (API Access, Security Logs (Read Only)) and by identifier (api, api-readonly). A scope mismatch returns 403 Forbidden.
oauth_evidence: true
overview: 'Opsera publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Opsera API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Opsera
provider_slug: opsera-io
schemes: []
scope_count: 3
scope_names:
- api
- api-readonly
- Security Logs (Read Only)
scopes:
- description: Full API access; required for write operations such as creating groups and for starting pipelines and the MCP server.
  flows: []
  scope: api
- description: Read-only API access; accepted alongside api on read operations of the Group Management API.
  flows: []
  scope: api-readonly
- description: Accepted (alternatively to API Access) for the Audit Logging API V2.
  flows: []
  scope: Security Logs (Read Only)
slug: opsera-io-scopes
source_filename: opsera-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.opsera.io/api-platform-and-integration/opsera-api-platform\ndocs: https://docs.opsera.io/api-platform-and-integration/opsera-api-platform\nnote: Opsera tokens are not OAuth 2.0; scopes are personal-access-token scopes chosen at creation. Docs name them both by portal label (API Access, Security Logs (Read Only)) and by identifier (api, api-readonly). A scope mismatch returns 403 Forbidden.\nscopes:\n- name: api\n  label: API Access\n  description: Full API access; required for write operations such as creating groups and for starting pipelines and the MCP server.\n  docs: https://docs.opsera.io/api-platform-and-integration/group-management-api\n- name: api-readonly\n  description: Read-only API access; accepted alongside api on read operations of the Group Management API.\n  docs: https://docs.opsera.io/api-platform-and-integration/group-management-api\n- name: Security Logs (Read Only)\n  description: Accepted\
  \ (alternatively to API Access) for the Audit Logging API V2.\n  docs: https://docs.opsera.io/api-platform-and-integration/opsera-api-platform/audit-logging-api-v2\n"
source_yaml_url: https://artifacts.apis.io/opsera-io/scopes/opsera-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- DevOps
- CI/CD
- Software Delivery
- DevSecOps
- Engineering Intelligence
- AI Agents
- MCP
token_bound: false
token_urls: []
---
