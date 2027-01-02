---
api_specs:
- filename: behavly-io-charts-api-openapi.yml
  format: yaml
  label: Behavly Charts API
  slug: behavly-io-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-charts-api-openapi.yml
- filename: behavly-io-contacts-patterns-api-openapi.yml
  format: yaml
  label: Behavly Contacts & patterns API
  slug: behavly-io-contacts-patterns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-contacts-patterns-api-openapi.yml
- filename: behavly-io-insights-tracking-api-openapi.yml
  format: yaml
  label: Behavly Insights & tracking API
  slug: behavly-io-insights-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-insights-tracking-api-openapi.yml
- filename: behavly-io-one-time-campaigns-api-openapi.yml
  format: yaml
  label: Behavly One-time campaigns API
  slug: behavly-io-one-time-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-one-time-campaigns-api-openapi.yml
- filename: behavly-io-pattern-trigger-campaigns-triggers-api-openapi.yml
  format: yaml
  label: Behavly Pattern & Trigger Campaigns, triggers API
  slug: behavly-io-pattern-trigger-campaigns-triggers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-pattern-trigger-campaigns-triggers-api-openapi.yml
- filename: behavly-io-senders-api-openapi.yml
  format: yaml
  label: Behavly Senders API
  slug: behavly-io-senders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-senders-api-openapi.yml
- filename: behavly-io-team-settings-api-openapi.yml
  format: yaml
  label: Behavly Team & settings API
  slug: behavly-io-team-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-team-settings-api-openapi.yml
- filename: behavly-io-templates-brand-api-openapi.yml
  format: yaml
  label: Behavly Templates & brand API
  slug: behavly-io-templates-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-templates-brand-api-openapi.yml
- filename: behavly-io-unibox-api-openapi.yml
  format: yaml
  label: Behavly Unibox API
  slug: behavly-io-unibox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-unibox-api-openapi.yml
- filename: behavly-io-workspace-api-openapi.yml
  format: yaml
  label: Behavly Workspace API
  slug: behavly-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/behavly-io/openapi/behavly-io-workspace-api-openapi.yml
authorization_urls: []
description: ''
docs: https://behavly.io/help-center/agent/connect-ai-apps-mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Behavly Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Behavly publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Behavly API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Behavly
provider_slug: behavly-io
schemes: []
scope_count: 1
scope_names:
- mcp
scopes:
- description: Access to the Behavly MCP server for the workspace and access level picked at sign-in (Read & write or Read only).
  flows: []
  scope: mcp
slug: behavly-io-scopes
source_filename: behavly-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://behavly.io/.well-known/oauth-authorization-server ; https://behavly.io/.well-known/oauth-protected-resource\napplies_to: MCP server OAuth (https://behavly.io/api/mcp); the REST API uses API keys whose access is chosen at\n  creation (Read & write, Read only, Send events only).\nscopes:\n- name: mcp\n  description: Access to the Behavly MCP server for the workspace and access level picked at sign-in (Read & write\n    or Read only).\ndocs: https://behavly.io/help-center/agent/connect-ai-apps-mcp\n"
source_yaml_url: https://artifacts.apis.io/behavly-io/scopes/behavly-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Product Analytics
- Email Marketing
- Lifecycle Email
- Heatmaps
- Software-as-a-Service
- MCP
- AI Agents
token_bound: false
token_urls: []
---
