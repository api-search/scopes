---
api_specs:
- filename: checkview-io-admin-api-openapi.yml
  format: yaml
  label: CheckView Admin API
  slug: checkview-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-admin-api-openapi.yml
- filename: checkview-io-app-api-openapi.yml
  format: yaml
  label: CheckView App API
  slug: checkview-io-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-app-api-openapi.yml
- filename: checkview-io-health-api-openapi.yml
  format: yaml
  label: CheckView Health API
  slug: checkview-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-health-api-openapi.yml
- filename: checkview-io-notifications-api-openapi.yml
  format: yaml
  label: CheckView Notifications API
  slug: checkview-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-notifications-api-openapi.yml
- filename: checkview-io-organizations-api-openapi.yml
  format: yaml
  label: CheckView Organizations API
  slug: checkview-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-organizations-api-openapi.yml
- filename: checkview-io-personal-access-tokens-api-openapi.yml
  format: yaml
  label: CheckView Personal Access Tokens API
  slug: checkview-io-personal-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-personal-access-tokens-api-openapi.yml
- filename: checkview-io-reference-data-api-openapi.yml
  format: yaml
  label: CheckView Reference Data API
  slug: checkview-io-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-reference-data-api-openapi.yml
- filename: checkview-io-settings-api-openapi.yml
  format: yaml
  label: CheckView Settings API
  slug: checkview-io-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-settings-api-openapi.yml
- filename: checkview-io-team-api-openapi.yml
  format: yaml
  label: CheckView Team API
  slug: checkview-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-team-api-openapi.yml
- filename: checkview-io-test-flow-types-api-openapi.yml
  format: yaml
  label: CheckView Test Flow Types API
  slug: checkview-io-test-flow-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-test-flow-types-api-openapi.yml
- filename: checkview-io-test-flows-api-openapi.yml
  format: yaml
  label: CheckView Test Flows API
  slug: checkview-io-test-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-test-flows-api-openapi.yml
- filename: checkview-io-test-runs-api-openapi.yml
  format: yaml
  label: CheckView Test Runs API
  slug: checkview-io-test-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-test-runs-api-openapi.yml
- filename: checkview-io-users-api-openapi.yml
  format: yaml
  label: CheckView Users API
  slug: checkview-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-users-api-openapi.yml
- filename: checkview-io-ux-audits-api-openapi.yml
  format: yaml
  label: CheckView UX Audits API
  slug: checkview-io-ux-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-ux-audits-api-openapi.yml
- filename: checkview-io-websites-api-openapi.yml
  format: yaml
  label: CheckView Websites API
  slug: checkview-io-websites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkview-io/openapi/checkview-io-websites-api-openapi.yml
authorization_urls: []
description: ''
docs: https://checkview.io/docs/rest-api-getting-started/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: CheckView Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'CheckView publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CheckView API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CheckView
provider_slug: checkview-io
schemes: []
scope_count: 9
scope_names:
- read:profile
- write:profile
- read:organization
- write:organization
- read:tokens
- manage:tokens
- manage:users
- checkview
- offline_access
scopes:
- description: View your user profile
  flows: []
  scope: read:profile
- description: Update your user profile
  flows: []
  scope: write:profile
- description: View organization resources (websites, test flows, test runs, audits)
  flows: []
  scope: read:organization
- description: Manage organization resources (websites, test flows, test runs, audits)
  flows: []
  scope: write:organization
- description: View API tokens
  flows: []
  scope: read:tokens
- description: Manage API tokens
  flows: []
  scope: manage:tokens
- description: Manage team members and invitations (admin role required)
  flows: []
  scope: manage:users
- description: OAuth scope advertised by the remote MCP server protected-resource metadata
  flows: []
  scope: checkview
- description: Refresh-token scope advertised by the remote MCP server
  flows: []
  scope: offline_access
slug: checkview-io-scopes
source_filename: checkview-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://checkview.io/docs/rest-api-getting-started/\n- https://mcp.checkview.io/.well-known/oauth-protected-resource/mcp\ndocs: https://checkview.io/docs/rest-api-getting-started/\nscopes:\n- name: read:profile\n  description: View your user profile\n- name: write:profile\n  description: Update your user profile\n- name: read:organization\n  description: View organization resources (websites, test flows, test runs, audits)\n- name: write:organization\n  description: Manage organization resources (websites, test flows, test runs, audits)\n- name: read:tokens\n  description: View API tokens\n- name: manage:tokens\n  description: Manage API tokens\n- name: manage:users\n  description: Manage team members and invitations (admin role required)\n- name: checkview\n  description: OAuth scope advertised by the remote MCP server protected-resource metadata\n  surface: mcp\n- name: offline_access\n  description: Refresh-token scope\
  \ advertised by the remote MCP server\n  surface: mcp\n"
source_yaml_url: https://artifacts.apis.io/checkview-io/scopes/checkview-io-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Testing
- Browser Testing
- WordPress
- WooCommerce
- Monitoring
- Quality Assurance
- MCP
token_bound: false
token_urls: []
---
