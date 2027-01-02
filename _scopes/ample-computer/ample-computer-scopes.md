---
api_specs:
- filename: ample-computer-a2a-api-openapi.yml
  format: yaml
  label: Ample Computer A2a API
  slug: ample-computer-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-a2a-api-openapi.yml
- filename: ample-computer-account-api-openapi.yml
  format: yaml
  label: Ample Computer Account API
  slug: ample-computer-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-account-api-openapi.yml
- filename: ample-computer-auth-api-openapi.yml
  format: yaml
  label: Ample Computer Auth API
  slug: ample-computer-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-auth-api-openapi.yml
- filename: ample-computer-buckets-api-openapi.yml
  format: yaml
  label: Ample Computer Buckets API
  slug: ample-computer-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-buckets-api-openapi.yml
- filename: ample-computer-catalog-api-openapi.yml
  format: yaml
  label: Ample Computer Catalog API
  slug: ample-computer-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-catalog-api-openapi.yml
- filename: ample-computer-databases-api-openapi.yml
  format: yaml
  label: Ample Computer Databases API
  slug: ample-computer-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-databases-api-openapi.yml
- filename: ample-computer-deployments-api-openapi.yml
  format: yaml
  label: Ample Computer Deployments API
  slug: ample-computer-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-deployments-api-openapi.yml
- filename: ample-computer-domains-api-openapi.yml
  format: yaml
  label: Ample Computer Domains API
  slug: ample-computer-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-domains-api-openapi.yml
- filename: ample-computer-email-api-openapi.yml
  format: yaml
  label: Ample Computer Email API
  slug: ample-computer-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-email-api-openapi.yml
- filename: ample-computer-jobs-api-openapi.yml
  format: yaml
  label: Ample Computer Jobs API
  slug: ample-computer-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-jobs-api-openapi.yml
- filename: ample-computer-mcp-api-openapi.yml
  format: yaml
  label: Ample Computer MCP API
  slug: ample-computer-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-mcp-api-openapi.yml
- filename: ample-computer-meta-api-openapi.yml
  format: yaml
  label: Ample Computer Meta API
  slug: ample-computer-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-meta-api-openapi.yml
- filename: ample-computer-operations-api-openapi.yml
  format: yaml
  label: Ample Computer Operations API
  slug: ample-computer-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-operations-api-openapi.yml
- filename: ample-computer-servers-api-openapi.yml
  format: yaml
  label: Ample Computer Servers API
  slug: ample-computer-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-servers-api-openapi.yml
- filename: ample-computer-volumes-api-openapi.yml
  format: yaml
  label: Ample Computer Volumes API
  slug: ample-computer-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-volumes-api-openapi.yml
- filename: ample-computer-workspaces-api-openapi.yml
  format: yaml
  label: Ample Computer Workspaces API
  slug: ample-computer-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-workspaces-api-openapi.yml
authorization_urls: []
description: ''
docs: https://ample.computer/auth.md#scopes
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: Ample Computer Scopes
name_suffix: OAuth Scopes
note: 'The nine scopes in auth.md match the OpenAPI clientCredentials scope list exactly. auth.md: "Request the smallest set that covers the job. Operator and admin tokens are rejected by remote MCP."'
oauth_evidence: true
overview: 'Ample Computer publishes 9 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ample Computer API on a user''s behalf.


  Tokens are issued from https://api.ample.computer/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ample Computer
provider_slug: ample-computer
schemes:
- description: Client credentials issued by POST /v1/auth/signup. Include resource=https://api.ample.computer/mcp when the token is for MCP.
  flows:
  - flow: clientCredentials
    tokenUrl: https://api.ample.computer/oauth/token
  name: oauthClientCredentials
  source: openapi/ample-computer-openapi.yml
scope_count: 9
scope_names:
- buckets:*
- budgets:read
- databases:*
- email:*
- servers:exec
- servers:read
- servers:write
- tokens:*
- volumes:*
scopes:
- description: Manage object storage buckets and credentials
  flows:
  - clientCredentials
  scope: buckets:*
- description: Read budget status
  flows:
  - clientCredentials
  scope: budgets:read
- description: Manage managed databases
  flows:
  - clientCredentials
  scope: databases:*
- description: Manage app email, send messages and read delivery records
  flows:
  - clientCredentials
  scope: email:*
- description: Run commands and transfer files on a server
  flows:
  - clientCredentials
  scope: servers:exec
- description: Read servers, apps, deployments, logs and operations
  flows:
  - clientCredentials
  scope: servers:read
- description: Create, deploy, pause, resume and destroy servers and apps
  flows:
  - clientCredentials
  scope: servers:write
- description: Manage API tokens and agent credentials
  flows:
  - clientCredentials
  scope: tokens:*
- description: Manage persistent volumes
  flows:
  - clientCredentials
  scope: volumes:*
slug: ample-computer-scopes
source_filename: ample-computer-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://ample.computer/auth.md\nschemes:\n- name: oauthClientCredentials\n  source: openapi/ample-computer-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.ample.computer/oauth/token\n  description: Client credentials issued by POST /v1/auth/signup. Include resource=https://api.ample.computer/mcp\n    when the token is for MCP.\nscopes:\n- scope: buckets:*\n  description: Manage object storage buckets and credentials\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/ample-computer-openapi.yml\n- scope: budgets:read\n  description: Read budget status\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/ample-computer-openapi.yml\n- scope: databases:*\n  description: Manage managed databases\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/ample-computer-openapi.yml\n- scope: email:*\n  description: Manage app email, send messages and read delivery records\n  flows:\n  - clientCredentials\n\
  \  sources:\n  - openapi/ample-computer-openapi.yml\n- scope: servers:exec\n  description: Run commands and transfer files on a server\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/ample-computer-openapi.yml\n- scope: servers:read\n  description: Read servers, apps, deployments, logs and operations\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/ample-computer-openapi.yml\n- scope: servers:write\n  description: Create, deploy, pause, resume and destroy servers and apps\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/ample-computer-openapi.yml\n- scope: tokens:*\n  description: Manage API tokens and agent credentials\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/ample-computer-openapi.yml\n- scope: volumes:*\n  description: Manage persistent volumes\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/ample-computer-openapi.yml\ndocs: https://ample.computer/auth.md#scopes\nnote: 'The nine scopes in auth.md match the OpenAPI clientCredentials\
  \ scope list exactly. auth.md: \"Request the\n  smallest set that covers the job. Operator and admin tokens are rejected by remote MCP.\"'\n"
source_yaml_url: https://artifacts.apis.io/ample-computer/scopes/ample-computer-scopes.yml
summary_line: 9 scopes · clientCredentials
tags:
- Company
- Cloud Hosting
- Deployment
- AI Agents
- MCP
- Database
- Platform-as-a-Service
- Infrastructure
token_bound: false
token_urls:
- https://api.ample.computer/oauth/token
---
