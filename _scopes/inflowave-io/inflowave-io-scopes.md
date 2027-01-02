---
api_specs:
- filename: inflowave-io-openapi-generated.yml
  format: yaml
  label: Inflowave REST API
  slug: inflowave-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inflowave-io/openapi/_ae-authored/inflowave-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://help.inflowave.io/mcp-documentation
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Inflowave Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Inflowave publishes 26 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Inflowave API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Inflowave
provider_slug: inflowave-io
schemes: []
scope_count: 26
scope_names:
- mcp
- offline_access
- accounts.view
- ai_agents.view
- analytics.view
- calendar.create
- calendar.view
- campaigns.view
- competitor_intel.save
- competitor_intel.view
- employees.view
- foreplay.save_ads
- foreplay.view_library
- forms.create
- forms.view
- leads.view
- links.create
- links.view
- messages.view
- meta_ads.view
- phone_numbers.view
- pipelines.view
- templates.create
- templates.view
- workflows.create
- workflows.view
scopes:
- description: Access to the Inflowave MCP server (advertised in scopes_supported of the protected-resource metadata).
  flows: []
  scope: mcp
- description: Refresh tokens for the MCP connector.
  flows: []
  scope: offline_access
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: accounts.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: ai_agents.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: analytics.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: calendar.create
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: calendar.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: campaigns.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: competitor_intel.save
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: competitor_intel.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: employees.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: foreplay.save_ads
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: foreplay.view_library
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: forms.create
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: forms.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: leads.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: links.create
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: links.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: messages.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: meta_ads.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: phone_numbers.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: pipelines.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: templates.create
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: templates.view
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: workflows.create
- description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).
  flows: []
  scope: workflows.view
slug: inflowave-io-scopes
source_filename: inflowave-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://help.inflowave.io/mcp-documentation\ndocs: https://help.inflowave.io/mcp-documentation\noauth_scopes:\n- mcp\n- offline_access\nscopes:\n- name: mcp\n  description: Access to the Inflowave MCP server (advertised in scopes_supported of the protected-resource metadata).\n  source: https://mcp.inflowave.io/.well-known/oauth-protected-resource/mcp\n- name: offline_access\n  description: Refresh tokens for the MCP connector.\n  source: https://mcp.inflowave.io/.well-known/oauth-protected-resource/mcp\n- name: accounts.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: ai_agents.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name:\
  \ analytics.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: calendar.create\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: calendar.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: campaigns.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: competitor_intel.save\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n\
  \  source: https://help.inflowave.io/mcp-documentation\n- name: competitor_intel.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: employees.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: foreplay.save_ads\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: foreplay.view_library\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: forms.create\n  kind: permission\n  description: Inflowave permission required\
  \ by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: forms.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: leads.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: links.create\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: links.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: messages.view\n  kind: permission\n  description:\
  \ Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: meta_ads.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: phone_numbers.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: pipelines.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: templates.create\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n\
  - name: templates.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: workflows.create\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n- name: workflows.view\n  kind: permission\n  description: Inflowave permission required by documented MCP tools (shown per tool in the module reference).\n  source: https://help.inflowave.io/mcp-documentation\n"
source_yaml_url: https://artifacts.apis.io/inflowave-io/scopes/inflowave-io-scopes.yml
summary_line: 26 scopes
tags:
- Company
- CRM
- Marketing Agencies
- Marketing Automation
- Social Media
- Instagram
- Messaging
- Advertising
- White Label
- MCP
- AI Agents
token_bound: false
token_urls: []
---
