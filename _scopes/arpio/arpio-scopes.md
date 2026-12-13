---
api_specs:
- filename: arpio-accounts-api-openapi.yml
  format: yaml
  label: Arpio Accounts API
  slug: arpio-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-accounts-api-openapi.yml
- filename: arpio-auth-api-openapi.yml
  format: yaml
  label: Arpio Auth API
  slug: arpio-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-auth-api-openapi.yml
- filename: arpio-awsmarketplace-api-openapi.yml
  format: yaml
  label: Arpio Aws Marketplace API
  slug: arpio-awsmarketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-awsmarketplace-api-openapi.yml
- filename: arpio-azure-api-openapi.yml
  format: yaml
  label: Arpio Azure API
  slug: arpio-azure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-azure-api-openapi.yml
- filename: arpio-azuremarketplace-api-openapi.yml
  format: yaml
  label: Arpio Azure Marketplace API
  slug: arpio-azuremarketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-azuremarketplace-api-openapi.yml
- filename: arpio-entitlements-api-openapi.yml
  format: yaml
  label: Arpio Entitlements API
  slug: arpio-entitlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-entitlements-api-openapi.yml
- filename: arpio-health-api-openapi.yml
  format: yaml
  label: Arpio Health API
  slug: arpio-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-health-api-openapi.yml
- filename: arpio-identity-providers-api-openapi.yml
  format: yaml
  label: Arpio Identity Providers API
  slug: arpio-identity-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-identity-providers-api-openapi.yml
- filename: arpio-info-api-openapi.yml
  format: yaml
  label: Arpio Info API
  slug: arpio-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-info-api-openapi.yml
- filename: arpio-oauth-api-openapi.yml
  format: yaml
  label: Arpio OAuth API
  slug: arpio-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-oauth-api-openapi.yml
- filename: arpio-openapi-json-api-openapi.yml
  format: yaml
  label: Arpio Openapi.json API
  slug: arpio-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-openapi-json-api-openapi.yml
- filename: arpio-openapi-yml-api-openapi.yml
  format: yaml
  label: Arpio Openapi.yml API
  slug: arpio-openapi-yml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-openapi-yml-api-openapi.yml
- filename: arpio-users-api-openapi.yml
  format: yaml
  label: Arpio Users API
  slug: arpio-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-users-api-openapi.yml
- filename: arpio-well-known-api-openapi.yml
  format: yaml
  label: Arpio .well Known API
  slug: arpio-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpio/openapi/arpio-well-known-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Arpio Scopes
name_suffix: OAuth Scopes
note: Scopes are published in the OAuth authorization server metadata (scopes_supported) used by the MCP endpoint; the OpenAPI declares no oauth2 securityScheme. The metadata names service_documentation https://docs.arpio.io/oauth, which returned 404 on 2026-12-09.
oauth_evidence: true
overview: 'Arpio publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Arpio API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Arpio
provider_slug: arpio
schemes: []
scope_count: 9
scope_names:
- read_account
- read_account_subject
- read_account_subject_group
- read_api_key
- read_app
- read_audit_events
- read_billable_resource_report
- read_diagnostic_data
- read_role
scopes:
- description: ''
  flows: []
  scope: read_account
- description: ''
  flows: []
  scope: read_account_subject
- description: ''
  flows: []
  scope: read_account_subject_group
- description: ''
  flows: []
  scope: read_api_key
- description: ''
  flows: []
  scope: read_app
- description: ''
  flows: []
  scope: read_audit_events
- description: ''
  flows: []
  scope: read_billable_resource_report
- description: ''
  flows: []
  scope: read_diagnostic_data
- description: ''
  flows: []
  scope: read_role
slug: arpio-scopes
source_filename: arpio-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Arpio OAuth scopes\ngenerated: '2026-12-09'\nmethod: probed\nsource: https://api.arpio.io/.well-known/oauth-authorization-server\nnote: Scopes are published in the OAuth authorization server metadata (scopes_supported) used by the MCP endpoint; the OpenAPI declares no oauth2 securityScheme. The metadata names service_documentation https://docs.arpio.io/oauth, which returned 404 on 2026-12-09.\nscopes:\n- name: read_account\n  scheme: MCP OAuth 2.0\n- name: read_account_subject\n  scheme: MCP OAuth 2.0\n- name: read_account_subject_group\n  scheme: MCP OAuth 2.0\n- name: read_api_key\n  scheme: MCP OAuth 2.0\n- name: read_app\n  scheme: MCP OAuth 2.0\n- name: read_audit_events\n  scheme: MCP OAuth 2.0\n- name: read_billable_resource_report\n  scheme: MCP OAuth 2.0\n- name: read_diagnostic_data\n  scheme: MCP OAuth 2.0\n- name: read_role\n  scheme: MCP OAuth 2.0\n"
source_yaml_url: https://artifacts.apis.io/arpio/scopes/arpio-scopes.yml
summary_line: 9 scopes
tags:
- Disaster Recovery
- Cloud
- Amazon Web Services
- Microsoft Azure
- Ransomware Protection
- Hybrid Cloud
- Multi-Region Redundancy
- AI Agents
- Backup
- Business Continuity
token_bound: false
token_urls: []
---
