---
api_specs:
- filename: jobopportunitiesapi-org-companies-api-openapi.yml
  format: yaml
  label: Job Opportunities API
  slug: jobopportunitiesapi-org-main-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobopportunitiesapi-org/openapi/jobopportunitiesapi-org-companies-api-openapi.yml
- filename: jobopportunitiesapi-org-jobs-api-openapi.yml
  format: yaml
  label: jobopportunitiesapi-org Jobs API
  slug: jobopportunitiesapi-org-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobopportunitiesapi-org/openapi/jobopportunitiesapi-org-jobs-api-openapi.yml
- filename: jobopportunitiesapi-org-meta-api-openapi.yml
  format: yaml
  label: jobopportunitiesapi-org Meta API
  slug: jobopportunitiesapi-org-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobopportunitiesapi-org/openapi/jobopportunitiesapi-org-meta-api-openapi.yml
- filename: jobopportunitiesapi-org-public-api-openapi.yml
  format: yaml
  label: jobopportunitiesapi-org Public API
  slug: jobopportunitiesapi-org-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jobopportunitiesapi-org/openapi/jobopportunitiesapi-org-public-api-openapi.yml
authorization_urls:
- https://jobopportunitiesapi.org/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: Job Opportunities API Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Job Opportunities API publishes 6 OAuth 2.0 scopes via the authorizationCode and clientCredentials flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Job Opportunities API API on a user''s behalf.


  Tokens are issued from https://api.jobopportunitiesapi.org/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Job Opportunities API
provider_slug: jobopportunitiesapi-org
schemes:
- description: 'OAuth 2.1 for apps and agents acting for a JOA user (metadata: https://api.jobopportunitiesapi.org/.well-known/oauth-authorization-server; clients register at https://api.jobopportunitiesapi.org/oauth/register per RFC 7591 or use HTTPS Client ID Metadata Documents). The authorization code grant is for public clients and requires PKCE with S256. The client credentials grant is for a confidential client registered with your API key as the initial access token, and is bound to that key. An access token (`Authorization: Bearer joa_at_...`, valid 1 hour) acts as one existing key of the user and is metered exactly like it; scopes only narrow what that key may do. Each operation needs one scope: jobs:read (jobs, meta, help), companies:read (companies, sponsor lookup), changes:read (change feed, job status; Growth plan and above), export (bulk export and export packs; Signal plan and above), account:read (/v1/me). A token without the scope answers 403 insufficient_scope. Guide: https://jobopportunitiesapi.org/docs/api/authentication#auth-oauth'
  flows:
  - authorizationUrl: https://jobopportunitiesapi.org/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.jobopportunitiesapi.org/oauth/token
  - flow: clientCredentials
    tokenUrl: https://api.jobopportunitiesapi.org/oauth/token
  name: oauth2
  source: openapi/jobopportunitiesapi-org-openapi.json
scope_count: 6
scope_names:
- account:read
- changes:read
- companies:read
- export
- jobs:read
- mcp
scopes:
- description: See the plan, limits and usage of the key.
  flows:
  - authorizationCode
  - clientCredentials
  scope: account:read
- description: Read the change feed and check the status of many jobs at once. Needs a plan with the delta feed.
  flows:
  - authorizationCode
  - clientCredentials
  scope: changes:read
- description: Read employer profiles and look up visa sponsors.
  flows:
  - authorizationCode
  - clientCredentials
  scope: companies:read
- description: Run bulk exports and export packs. Needs a plan with bulk export.
  flows:
  - authorizationCode
  - clientCredentials
  scope: export
- description: Search and read job postings, similar jobs, closed and expired job ids, and the service metadata.
  flows:
  - authorizationCode
  - clientCredentials
  scope: jobs:read
- description: Call the JOA MCP tools. Each tool still needs the scope of the data it reads.
  flows:
  - authorizationCode
  - clientCredentials
  scope: mcp
slug: jobopportunitiesapi-org-scopes
source_filename: jobopportunitiesapi-org-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/jobopportunitiesapi-org-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/jobopportunitiesapi-org-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://jobopportunitiesapi.org/oauth/authorize\n    tokenUrl: https://api.jobopportunitiesapi.org/oauth/token\n  - flow: clientCredentials\n    tokenUrl: https://api.jobopportunitiesapi.org/oauth/token\n  description: 'OAuth 2.1 for apps and agents acting for a JOA user (metadata: https://api.jobopportunitiesapi.org/.well-known/oauth-authorization-server;\n    clients register at https://api.jobopportunitiesapi.org/oauth/register per RFC 7591 or use\n    HTTPS Client ID Metadata Documents). The authorization code grant is for public clients\n    and requires PKCE with S256. The client credentials grant is for a confidential client registered\n    with your API key as the initial access token, and is bound to that key. An access token\n  \
  \  (`Authorization: Bearer joa_at_...`, valid 1 hour) acts as one existing key of the user\n    and is metered exactly like it; scopes only narrow what that key may do. Each operation\n    needs one scope: jobs:read (jobs, meta, help), companies:read (companies, sponsor lookup),\n    changes:read (change feed, job status; Growth plan and above), export (bulk export and export\n    packs; Signal plan and above), account:read (/v1/me). A token without the scope answers\n    403 insufficient_scope. Guide: https://jobopportunitiesapi.org/docs/api/authentication#auth-oauth'\nscopes:\n- scope: account:read\n  description: See the plan, limits and usage of the key.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/jobopportunitiesapi-org-openapi.json\n- scope: changes:read\n  description: Read the change feed and check the status of many jobs at once. Needs a plan\n    with the delta feed.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  -\
  \ openapi/jobopportunitiesapi-org-openapi.json\n- scope: companies:read\n  description: Read employer profiles and look up visa sponsors.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/jobopportunitiesapi-org-openapi.json\n- scope: export\n  description: Run bulk exports and export packs. Needs a plan with bulk export.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/jobopportunitiesapi-org-openapi.json\n- scope: jobs:read\n  description: Search and read job postings, similar jobs, closed and expired job ids, and the\n    service metadata.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/jobopportunitiesapi-org-openapi.json\n- scope: mcp\n  description: Call the JOA MCP tools. Each tool still needs the scope of the data it reads.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/jobopportunitiesapi-org-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/jobopportunitiesapi-org/scopes/jobopportunitiesapi-org-scopes.yml
summary_line: 6 scopes · authorizationCode/clientCredentials
tags:
- Job
- Employment Data
- Data Provenance
- Job Board
- AI Agents
token_bound: false
token_urls:
- https://api.jobopportunitiesapi.org/oauth/token
---
