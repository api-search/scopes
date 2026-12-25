---
api_specs:
- filename: lightmeter-attention-api-openapi.yml
  format: yaml
  label: Lightmeter Attention API
  slug: lightmeter-attention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-attention-api-openapi.yml
- filename: lightmeter-billing-api-openapi.yml
  format: yaml
  label: Lightmeter Billing API
  slug: lightmeter-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-billing-api-openapi.yml
- filename: lightmeter-blocklists-api-openapi.yml
  format: yaml
  label: Lightmeter Blocklists API
  slug: lightmeter-blocklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-blocklists-api-openapi.yml
- filename: lightmeter-campaign-analytics-api-openapi.yml
  format: yaml
  label: Lightmeter Campaign Analytics API
  slug: lightmeter-campaign-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-campaign-analytics-api-openapi.yml
- filename: lightmeter-campaigns-api-openapi.yml
  format: yaml
  label: Lightmeter Campaigns API
  slug: lightmeter-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-campaigns-api-openapi.yml
- filename: lightmeter-creative-api-openapi.yml
  format: yaml
  label: Lightmeter Creative API
  slug: lightmeter-creative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-creative-api-openapi.yml
- filename: lightmeter-crm-integration-api-openapi.yml
  format: yaml
  label: Lightmeter Crm Integration API
  slug: lightmeter-crm-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-crm-integration-api-openapi.yml
- filename: lightmeter-lead-analytics-api-openapi.yml
  format: yaml
  label: Lightmeter Lead Analytics API
  slug: lightmeter-lead-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-lead-analytics-api-openapi.yml
- filename: lightmeter-leads-api-openapi.yml
  format: yaml
  label: Lightmeter Leads API
  slug: lightmeter-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-leads-api-openapi.yml
- filename: lightmeter-lens-api-openapi.yml
  format: yaml
  label: Lightmeter Lens API
  slug: lightmeter-lens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-lens-api-openapi.yml
- filename: lightmeter-organization-analytics-api-openapi.yml
  format: yaml
  label: Lightmeter Organization Analytics API
  slug: lightmeter-organization-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-organization-analytics-api-openapi.yml
- filename: lightmeter-qualification-api-openapi.yml
  format: yaml
  label: Lightmeter Qualification API
  slug: lightmeter-qualification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-qualification-api-openapi.yml
- filename: lightmeter-reports-api-openapi.yml
  format: yaml
  label: Lightmeter Reports API
  slug: lightmeter-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-reports-api-openapi.yml
- filename: lightmeter-sending-status-api-openapi.yml
  format: yaml
  label: Lightmeter Sending Status API
  slug: lightmeter-sending-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-sending-status-api-openapi.yml
- filename: lightmeter-settings-api-openapi.yml
  format: yaml
  label: Lightmeter Settings API
  slug: lightmeter-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-settings-api-openapi.yml
- filename: lightmeter-slack-integration-api-openapi.yml
  format: yaml
  label: Lightmeter Slack Integration API
  slug: lightmeter-slack-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-slack-integration-api-openapi.yml
- filename: lightmeter-unibox-api-openapi.yml
  format: yaml
  label: Lightmeter Unibox API
  slug: lightmeter-unibox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-unibox-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.lightmeter.io/mcp.html
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Lightmeter Scopes
name_suffix: OAuth Scopes
note: The REST OpenAPI declares only bearer (Organization API key) schemes and no oauth2 scopes. OAuth with read/write grants is documented for the remote MCP server only; the docs name the grants as "read" and "write" without publishing literal scope strings.
oauth_evidence: true
overview: 'Lightmeter publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Lightmeter API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Lightmeter
provider_slug: lightmeter
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: Grant read for discovery and read-only tools.
  flows: []
  scope: read
- description: Grant both read and write for tools that change data or send messages. Workspace role checks still apply. A connection made before 8 November 2026 may have read-only access.
  flows: []
  scope: write
slug: lightmeter-scopes
source_filename: lightmeter-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.lightmeter.io/mcp.html\ndocs: https://docs.lightmeter.io/mcp.html\nnote: The REST OpenAPI declares only bearer (Organization API key) schemes and no oauth2 scopes. OAuth with read/write grants is documented for the remote MCP server only; the docs name the grants as \"read\" and \"write\" without publishing literal scope strings.\nscopes:\n- name: read\n  surface: mcp\n  description: Grant read for discovery and read-only tools.\n- name: write\n  surface: mcp\n  description: Grant both read and write for tools that change data or send messages. Workspace role checks still apply. A connection made before 8 November 2026 may have read-only access.\n"
source_yaml_url: https://artifacts.apis.io/lightmeter/scopes/lightmeter-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Email
- Email Deliverability
- Sales Outreach
- Cold Email
- Sales Engagement
- MCP
token_bound: false
token_urls: []
---
