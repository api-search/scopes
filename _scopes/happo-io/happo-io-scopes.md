---
api_specs:
- filename: happo-io-billing-api-openapi.yml
  format: yaml
  label: Happo Billing API
  slug: happo-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-billing-api-openapi.yml
- filename: happo-io-comparisons-api-openapi.yml
  format: yaml
  label: Happo Comparisons API
  slug: happo-io-comparisons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-comparisons-api-openapi.yml
- filename: happo-io-components-api-openapi.yml
  format: yaml
  label: Happo Components API
  slug: happo-io-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-components-api-openapi.yml
- filename: happo-io-diff-counts-api-openapi.yml
  format: yaml
  label: Happo Diff Counts API
  slug: happo-io-diff-counts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-diff-counts-api-openapi.yml
- filename: happo-io-flake-api-openapi.yml
  format: yaml
  label: Happo Flake API
  slug: happo-io-flake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-flake-api-openapi.yml
- filename: happo-io-ignored-diffs-api-openapi.yml
  format: yaml
  label: Happo Ignored Diffs API
  slug: happo-io-ignored-diffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-ignored-diffs-api-openapi.yml
- filename: happo-io-jobs-api-openapi.yml
  format: yaml
  label: Happo Jobs API
  slug: happo-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-jobs-api-openapi.yml
- filename: happo-io-projects-api-openapi.yml
  format: yaml
  label: Happo Projects API
  slug: happo-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-projects-api-openapi.yml
- filename: happo-io-reports-api-openapi.yml
  format: yaml
  label: Happo Reports API
  slug: happo-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-reports-api-openapi.yml
- filename: happo-io-skip-api-openapi.yml
  format: yaml
  label: Happo Skip API
  slug: happo-io-skip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-skip-api-openapi.yml
- filename: happo-io-subscriptions-api-openapi.yml
  format: yaml
  label: Happo Subscriptions API
  slug: happo-io-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/happo-io/openapi/happo-io-subscriptions-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.happo.io/docs/mcp.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Happo Scopes
name_suffix: OAuth Scopes
note: OAuth applies to the MCP server (OAuth 2.1); the REST API uses Basic or JWT bearer from an API key/secret.
oauth_evidence: true
overview: 'Happo publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Happo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Happo
provider_slug: happo-io
schemes: []
scope_count: 1
scope_names:
- happo
scopes:
- description: The single scope advertised in scopes_supported by the MCP protected-resource metadata; connected accounts inherit the user's permissions.
  flows: []
  scope: happo
slug: happo-io-scopes
source_filename: happo-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Happo OAuth scopes\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://happo.io/.well-known/oauth-protected-resource\ndocs: https://docs.happo.io/docs/mcp.md\nnote: OAuth applies to the MCP server (OAuth 2.1); the REST API uses Basic or JWT bearer from an API key/secret.\nscopes:\n- name: happo\n  description: The single scope advertised in scopes_supported by the MCP protected-resource metadata; connected\n    accounts inherit the user's permissions.\n  applies_to: https://happo.io/api/mcp\n"
source_yaml_url: https://artifacts.apis.io/happo-io/scopes/happo-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Visual Regression Testing
- Accessibility Testing
- Testing
- Screenshots
- Continuous Integration
- MCP
- Developer Tools
token_bound: false
token_urls: []
---
