---
api_specs:
- filename: athennian-openapi-generated.yml
  format: yaml
  label: Athennian Documents API (REST)
  slug: athennian-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/athennian/openapi/_ae-authored/athennian-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://help.athennian.com/hc/en-us/articles/56962186661403-Connect-Athennian-to-AI-Tools-Using-Read-MCP
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Athennian Scopes
name_suffix: OAuth Scopes
note: Scopes read from the protected-resource and authorization-server metadata served by https://sandbox.athennian.com; the GraphQL and REST APIs use x-api-key with access-group permissions, not OAuth scopes.
oauth_evidence: true
overview: 'Athennian publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Athennian API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Athennian
provider_slug: athennian
schemes: []
scope_count: 2
scope_names:
- athennian:read
- athennian:write
scopes:
- description: Read access to Athennian data through Read MCP (the access the documentation says is granted today).
  flows: []
  scope: athennian:read
- description: Advertised in scopes_supported; the docs state write access through MCP is not currently available.
  flows: []
  scope: athennian:write
slug: athennian-scopes
source_filename: athennian-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Athennian OAuth scopes\ngenerated: '2026-12-09'\nmethod: searched\nsource: https://sandbox.athennian.com/.well-known/oauth-protected-resource\ndocs: https://help.athennian.com/hc/en-us/articles/56962186661403-Connect-Athennian-to-AI-Tools-Using-Read-MCP\nscopes:\n- name: athennian:read\n  description: Read access to Athennian data through Read MCP (the access the documentation says is granted today).\n  surface: Athennian Read MCP\n- name: athennian:write\n  description: Advertised in scopes_supported; the docs state write access through MCP is not currently available.\n  surface: Athennian Read MCP\nnote: Scopes read from the protected-resource and authorization-server metadata served by https://sandbox.athennian.com; the GraphQL and REST APIs use x-api-key with access-group permissions,\n  not OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/athennian/scopes/athennian-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Entity Management
- Corporate Governance
- Legal Tech
- GraphQL
- MCP
- SCIM
- Compliance
- Cap Table
token_bound: false
token_urls: []
---
