---
api_specs:
- filename: alethialabs-io-access-api-openapi.yml
  format: yaml
  label: Alethia Access API
  slug: alethialabs-io-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-access-api-openapi.yml
- filename: alethialabs-io-account-api-openapi.yml
  format: yaml
  label: Alethia Account API
  slug: alethialabs-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-account-api-openapi.yml
- filename: alethialabs-io-alerts-api-openapi.yml
  format: yaml
  label: Alethia Alerts API
  slug: alethialabs-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-alerts-api-openapi.yml
- filename: alethialabs-io-catalog-api-openapi.yml
  format: yaml
  label: Alethia Catalog API
  slug: alethialabs-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-catalog-api-openapi.yml
- filename: alethialabs-io-classification-api-openapi.yml
  format: yaml
  label: Alethia Classification API
  slug: alethialabs-io-classification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-classification-api-openapi.yml
- filename: alethialabs-io-cloud-accounts-api-openapi.yml
  format: yaml
  label: Alethia Cloud accounts API
  slug: alethialabs-io-cloud-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-cloud-accounts-api-openapi.yml
- filename: alethialabs-io-clusters-api-openapi.yml
  format: yaml
  label: Alethia Clusters API
  slug: alethialabs-io-clusters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-clusters-api-openapi.yml
- filename: alethialabs-io-configurations-api-openapi.yml
  format: yaml
  label: Alethia Configurations API
  slug: alethialabs-io-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-configurations-api-openapi.yml
- filename: alethialabs-io-jobs-api-openapi.yml
  format: yaml
  label: Alethia Jobs API
  slug: alethialabs-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-jobs-api-openapi.yml
- filename: alethialabs-io-projects-api-openapi.yml
  format: yaml
  label: Alethia Projects API
  slug: alethialabs-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-projects-api-openapi.yml
- filename: alethialabs-io-repositories-api-openapi.yml
  format: yaml
  label: Alethia Repositories API
  slug: alethialabs-io-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-repositories-api-openapi.yml
- filename: alethialabs-io-runners-api-openapi.yml
  format: yaml
  label: Alethia Runners API
  slug: alethialabs-io-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alethialabs-io/openapi/alethialabs-io-runners-api-openapi.yml
authorization_urls: []
description: ''
docs: https://alethialabs.io/docs/guides/access/grants-and-scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Alethia Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares http bearer, not oauth2, but documents these five scopes per operation in x-alethia-scopes; the MCP OAuth server and service tokens use the same set.
oauth_evidence: true
overview: 'Alethia publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Alethia API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Alethia
provider_slug: alethialabs-io
schemes: []
scope_count: 9
scope_names:
- read
- design
- plan
- apply
- destroy
- openid
- profile
- email
- offline_access
scopes:
- description: Read projects, jobs, plans, clusters, drift, cost and usage.
  flows: []
  scope: read
- description: Change project designs.
  flows: []
  scope: design
- description: Start plans and scans; cancel jobs.
  flows: []
  scope: plan
- description: Request (and, through the CLI, run) an apply.
  flows: []
  scope: apply
- description: Request (and, through the CLI, run) a destroy, release or project delete.
  flows: []
  scope: destroy
- description: OIDC sign-in (authorization server metadata).
  flows: []
  scope: openid
- description: OIDC profile (authorization server metadata).
  flows: []
  scope: profile
- description: OIDC email (authorization server metadata).
  flows: []
  scope: email
- description: Refresh tokens (authorization server metadata).
  flows: []
  scope: offline_access
slug: alethialabs-io-scopes
source_filename: alethialabs-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://alethialabs.io/.well-known/oauth-protected-resource/api/mcp\ndocs: https://alethialabs.io/docs/guides/access/grants-and-scopes\nname: Alethia OAuth scopes\nnote: The OpenAPI declares http bearer, not oauth2, but documents these five scopes per operation in x-alethia-scopes; the MCP OAuth server and service tokens use the same set.\nauthorization_server: https://alethialabs.io/api/auth\nscopes:\n- name: read\n  description: Read projects, jobs, plans, clusters, drift, cost and usage.\n- name: design\n  description: Change project designs.\n- name: plan\n  description: Start plans and scans; cancel jobs.\n- name: apply\n  description: Request (and, through the CLI, run) an apply.\n- name: destroy\n  description: Request (and, through the CLI, run) a destroy, release or project delete.\n- name: openid\n  description: OIDC sign-in (authorization server metadata).\n- name: profile\n  description: OIDC profile (authorization\
  \ server metadata).\n- name: email\n  description: OIDC email (authorization server metadata).\n- name: offline_access\n  description: Refresh tokens (authorization server metadata).\n"
source_yaml_url: https://artifacts.apis.io/alethialabs-io/scopes/alethialabs-io-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Kubernetes
- Infrastructure as Code
- Multi-Cloud
- Cloud Infrastructure
- DevOps
- MCP
- Platform Engineering
- Open Source
- GitOps
token_bound: false
token_urls: []
---
