---
api_specs:
- filename: tamarind-bio-agent-api-openapi.yml
  format: yaml
  label: Tamarind Bio Agent API
  slug: tamarind-bio-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-agent-api-openapi.yml
- filename: tamarind-bio-assays-api-openapi.yml
  format: yaml
  label: Tamarind Bio Assays API
  slug: tamarind-bio-assays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-assays-api-openapi.yml
- filename: tamarind-bio-custom-tools-api-openapi.yml
  format: yaml
  label: Tamarind Bio Custom Tools API
  slug: tamarind-bio-custom-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-custom-tools-api-openapi.yml
- filename: tamarind-bio-files-api-openapi.yml
  format: yaml
  label: Tamarind Bio Files API
  slug: tamarind-bio-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-files-api-openapi.yml
- filename: tamarind-bio-jobs-api-openapi.yml
  format: yaml
  label: Tamarind Bio Jobs API
  slug: tamarind-bio-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-jobs-api-openapi.yml
- filename: tamarind-bio-jobs-public-api-openapi.yml
  format: yaml
  label: Tamarind Bio Jobs Public API
  slug: tamarind-bio-jobs-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-jobs-public-api-openapi.yml
- filename: tamarind-bio-models-api-openapi.yml
  format: yaml
  label: Tamarind Bio Models API
  slug: tamarind-bio-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-models-api-openapi.yml
- filename: tamarind-bio-molecules-public-api-openapi.yml
  format: yaml
  label: Tamarind Bio Molecules Public API
  slug: tamarind-bio-molecules-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-molecules-public-api-openapi.yml
- filename: tamarind-bio-pipelines-api-openapi.yml
  format: yaml
  label: Tamarind Bio Pipelines API
  slug: tamarind-bio-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-pipelines-api-openapi.yml
- filename: tamarind-bio-pipelines-public-api-openapi.yml
  format: yaml
  label: Tamarind Bio Pipelines Public API
  slug: tamarind-bio-pipelines-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-pipelines-public-api-openapi.yml
- filename: tamarind-bio-projects-api-openapi.yml
  format: yaml
  label: Tamarind Bio Projects API
  slug: tamarind-bio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-projects-api-openapi.yml
- filename: tamarind-bio-results-api-openapi.yml
  format: yaml
  label: Tamarind Bio Results API
  slug: tamarind-bio-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-results-api-openapi.yml
- filename: tamarind-bio-service-accounts-api-openapi.yml
  format: yaml
  label: Tamarind Bio Service accounts API
  slug: tamarind-bio-service-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-service-accounts-api-openapi.yml
- filename: tamarind-bio-tools-api-openapi.yml
  format: yaml
  label: Tamarind Bio Tools API
  slug: tamarind-bio-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-tools-api-openapi.yml
- filename: tamarind-bio-usage-api-openapi.yml
  format: yaml
  label: Tamarind Bio Usage API
  slug: tamarind-bio-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tamarind-bio/openapi/tamarind-bio-usage-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.tamarind.bio/tamarind/mcp-server.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Tamarind Bio Scopes
name_suffix: OAuth Scopes
note: The REST API uses x-api-key; OAuth scopes apply to the MCP server only and are identity scopes, not resource permissions.
oauth_evidence: true
overview: 'Tamarind Bio publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tamarind Bio API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tamarind Bio
provider_slug: tamarind-bio
schemes: []
scope_count: 4
scope_names:
- openid
- email
- profile
- offline_access
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: User email address
  flows: []
  scope: email
- description: User profile
  flows: []
  scope: profile
- description: Refresh tokens (listed in scopes_supported and the WWW-Authenticate challenge; docs list openid email profile)
  flows: []
  scope: offline_access
slug: tamarind-bio-scopes
source_filename: tamarind-bio-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Tamarind Bio OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://mcp.tamarind.bio/.well-known/oauth-protected-resource\ndocs: https://docs.tamarind.bio/tamarind/mcp-server.md\nsurface: https://mcp.tamarind.bio/mcp\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n- name: email\n  description: User email address\n- name: profile\n  description: User profile\n- name: offline_access\n  description: Refresh tokens (listed in scopes_supported and the WWW-Authenticate challenge; docs list openid email profile)\nnote: The REST API uses x-api-key; OAuth scopes apply to the MCP server only and are identity scopes, not resource permissions.\n"
source_yaml_url: https://artifacts.apis.io/tamarind-bio/scopes/tamarind-bio-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Computational Biology
- Protein Design
- Structure Prediction
- Drug Discovery
- Bioinformatics
- Machine Learning
- MCP
token_bound: false
token_urls: []
---
