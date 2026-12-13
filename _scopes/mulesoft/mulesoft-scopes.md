---
api_specs:
- filename: mulesoft-applications-api-openapi.yml
  format: yaml
  label: MuleSoft Applications API
  slug: mulesoft-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mulesoft/openapi/mulesoft-applications-api-openapi.yml
- filename: mulesoft-environments-api-openapi.yml
  format: yaml
  label: MuleSoft Environments API
  slug: mulesoft-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mulesoft/openapi/mulesoft-environments-api-openapi.yml
- filename: mulesoft-organizations-api-openapi.yml
  format: yaml
  label: MuleSoft Organizations API
  slug: mulesoft-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mulesoft/openapi/mulesoft-organizations-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.mulesoft.com/access-management/connected-apps-overview
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: MuleSoft Scopes
name_suffix: OAuth Scopes
note: Connected-app scopes the docs require for MuleSoft Platform MCP Server tools; the protected-resource document at omni.mulesoft.com advertises scopes_supported full, offline_access.
oauth_evidence: true
overview: 'MuleSoft publishes 14 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the MuleSoft API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: MuleSoft
provider_slug: mulesoft
schemes: []
scope_count: 14
scope_names:
- admin:ang_governance_profiles
- create:generations
- edit:exchange
- manage:api_policies
- manage:apis
- manage:application_data
- read:api_configuration
- read:api_policies
- read:exchange
- read:organization
- view:ang_governance_profiles
- view:monitoring
- full
- offline_access
scopes:
- description: ''
  flows: []
  scope: admin:ang_governance_profiles
- description: ''
  flows: []
  scope: create:generations
- description: ''
  flows: []
  scope: edit:exchange
- description: ''
  flows: []
  scope: manage:api_policies
- description: ''
  flows: []
  scope: manage:apis
- description: ''
  flows: []
  scope: manage:application_data
- description: ''
  flows: []
  scope: read:api_configuration
- description: ''
  flows: []
  scope: read:api_policies
- description: ''
  flows: []
  scope: read:exchange
- description: ''
  flows: []
  scope: read:organization
- description: ''
  flows: []
  scope: view:ang_governance_profiles
- description: ''
  flows: []
  scope: view:monitoring
- description: ''
  flows: []
  scope: full
- description: ''
  flows: []
  scope: offline_access
slug: mulesoft-scopes
source_filename: mulesoft-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://docs.mulesoft.com/mulesoft-mcp-server/getting-started-platform.md\nname: MuleSoft OAuth scopes\ndocs: https://docs.mulesoft.com/access-management/connected-apps-overview\nnote: Connected-app scopes the docs require for MuleSoft Platform MCP Server tools;\n  the protected-resource document at omni.mulesoft.com advertises scopes_supported\n  full, offline_access.\nscopes:\n- name: admin:ang_governance_profiles\n  source: getting-started-platform permissions table\n- name: create:generations\n  source: getting-started-platform permissions table\n- name: edit:exchange\n  source: getting-started-platform permissions table\n- name: manage:api_policies\n  source: getting-started-platform permissions table\n- name: manage:apis\n  source: getting-started-platform permissions table\n- name: manage:application_data\n  source: getting-started-platform permissions table\n- name: read:api_configuration\n  source: getting-started-platform\
  \ permissions table\n- name: read:api_policies\n  source: getting-started-platform permissions table\n- name: read:exchange\n  source: getting-started-platform permissions table\n- name: read:organization\n  source: getting-started-platform permissions table\n- name: view:ang_governance_profiles\n  source: getting-started-platform permissions table\n- name: view:monitoring\n  source: getting-started-platform permissions table\n- name: full\n  source: https://omni.mulesoft.com/.well-known/oauth-protected-resource\n- name: offline_access\n  source: https://omni.mulesoft.com/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/mulesoft/scopes/mulesoft-scopes.yml
summary_line: 14 scopes
tags:
- API Gateway
- API Management
- Enterprise
- Integration
token_bound: false
token_urls: []
---
