---
api_specs:
- filename: fieldlore-io-access-api-openapi.yml
  format: yaml
  label: Fieldlore Access API
  slug: fieldlore-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-access-api-openapi.yml
- filename: fieldlore-io-activity-api-openapi.yml
  format: yaml
  label: Fieldlore Activity API
  slug: fieldlore-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-activity-api-openapi.yml
- filename: fieldlore-io-community-api-openapi.yml
  format: yaml
  label: Fieldlore Community API
  slug: fieldlore-io-community-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-community-api-openapi.yml
- filename: fieldlore-io-corpus-api-openapi.yml
  format: yaml
  label: Fieldlore Corpus API
  slug: fieldlore-io-corpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-corpus-api-openapi.yml
- filename: fieldlore-io-members-api-openapi.yml
  format: yaml
  label: Fieldlore Members API
  slug: fieldlore-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-members-api-openapi.yml
- filename: fieldlore-io-questions-api-openapi.yml
  format: yaml
  label: Fieldlore Questions API
  slug: fieldlore-io-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-questions-api-openapi.yml
- filename: fieldlore-io-subscriptions-api-openapi.yml
  format: yaml
  label: Fieldlore Subscriptions API
  slug: fieldlore-io-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fieldlore-io/openapi/fieldlore-io-subscriptions-api-openapi.yml
authorization_urls: []
description: ''
docs: https://fieldlore.io/mcp.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Fieldlore Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Fieldlore publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Fieldlore API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Fieldlore
provider_slug: fieldlore-io
schemes: []
scope_count: 1
scope_names:
- fieldlore
scopes:
- description: Single scope advertised for the MCP resource; grants the connected app use of the member key on the Fieldlore MCP server.
  flows: []
  scope: fieldlore
slug: fieldlore-io-scopes
source_filename: fieldlore-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Fieldlore OAuth scopes\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://fieldlore.io/.well-known/oauth-authorization-server and https://fieldlore.io/.well-known/oauth-protected-resource (both HTTP 200)\ndocs: https://fieldlore.io/mcp.md\nauthorization_server: https://fieldlore.io\nresource: https://fieldlore.io/api/mcp\nscopes:\n- name: fieldlore\n  description: Single scope advertised for the MCP resource; grants the connected app use of the member key on the Fieldlore MCP server.\n"
source_yaml_url: https://artifacts.apis.io/fieldlore-io/scopes/fieldlore-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Knowledge Base
- AI Agents
- MCP
- Community
- Founders
- Playbooks
token_bound: false
token_urls: []
---
