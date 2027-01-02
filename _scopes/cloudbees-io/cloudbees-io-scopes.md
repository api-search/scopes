---
api_specs:
- filename: cloudbees-io-component-security-issues-api-openapi.yml
  format: yaml
  label: CloudBees Unify Component Security Issues API
  slug: cloudbees-io-component-security-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-component-security-issues-api-openapi.yml
- filename: cloudbees-io-components-api-openapi.yml
  format: yaml
  label: CloudBees Unify Components API
  slug: cloudbees-io-components-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-components-api-openapi.yml
- filename: cloudbees-io-edge-runners-api-openapi.yml
  format: yaml
  label: CloudBees Unify Edge runners API
  slug: cloudbees-io-edge-runners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-edge-runners-api-openapi.yml
- filename: cloudbees-io-environments-api-openapi.yml
  format: yaml
  label: CloudBees Unify Environments API
  slug: cloudbees-io-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-environments-api-openapi.yml
- filename: cloudbees-io-flag-configurations-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flag configurations API
  slug: cloudbees-io-flag-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flag-configurations-api-openapi.yml
- filename: cloudbees-io-flag-custom-properties-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flag custom properties API
  slug: cloudbees-io-flag-custom-properties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flag-custom-properties-api-openapi.yml
- filename: cloudbees-io-flag-lifecycle-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flag lifecycle API
  slug: cloudbees-io-flag-lifecycle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flag-lifecycle-api-openapi.yml
- filename: cloudbees-io-flags-api-openapi.yml
  format: yaml
  label: CloudBees Unify Flags API
  slug: cloudbees-io-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-flags-api-openapi.yml
- filename: cloudbees-io-organizations-api-openapi.yml
  format: yaml
  label: CloudBees Unify Organizations API
  slug: cloudbees-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-organizations-api-openapi.yml
- filename: cloudbees-io-runs-api-openapi.yml
  format: yaml
  label: CloudBees Unify Runs API
  slug: cloudbees-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-runs-api-openapi.yml
- filename: cloudbees-io-security-hub-api-openapi.yml
  format: yaml
  label: CloudBees Unify Security Hub API
  slug: cloudbees-io-security-hub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-security-hub-api-openapi.yml
- filename: cloudbees-io-target-groups-api-openapi.yml
  format: yaml
  label: CloudBees Unify Target groups API
  slug: cloudbees-io-target-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-target-groups-api-openapi.yml
- filename: cloudbees-io-team-memberships-api-openapi.yml
  format: yaml
  label: CloudBees Unify Team Memberships API
  slug: cloudbees-io-team-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-team-memberships-api-openapi.yml
- filename: cloudbees-io-teams-api-openapi.yml
  format: yaml
  label: CloudBees Unify Teams API
  slug: cloudbees-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-teams-api-openapi.yml
- filename: cloudbees-io-users-api-openapi.yml
  format: yaml
  label: CloudBees Unify Users API
  slug: cloudbees-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cloudbees-io/openapi/cloudbees-io-users-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.cloudbees.com/docs/cloudbees-unify/latest/unify-ai/explanation/understanding-the-mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: CloudBees Unify Scopes
name_suffix: OAuth Scopes
note: OAuth applies to the MCP server; the REST API uses bearer access tokens / personal access tokens that carry the full permissions of the issuing account (no per-token scopes documented).
oauth_evidence: true
overview: 'CloudBees Unify publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CloudBees Unify API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CloudBees Unify
provider_slug: cloudbees-io
schemes: []
scope_count: 4
scope_names:
- mcp:unify:connect
- openid
- profile
- email
scopes:
- description: Required to connect to the Cloudbees Unify MCP Server (named in the WWW-Authenticate challenge).
  flows: []
  scope: mcp:unify:connect
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: OpenID Connect profile claims.
  flows: []
  scope: profile
- description: OpenID Connect email claim.
  flows: []
  scope: email
slug: cloudbees-io-scopes
source_filename: cloudbees-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.cloudbees.io/.well-known/oauth-protected-resource\nnote: OAuth applies to the MCP server; the REST API uses bearer access tokens / personal access tokens that carry the full permissions of the issuing account (no per-token scopes documented).\ndocs: https://docs.cloudbees.com/docs/cloudbees-unify/latest/unify-ai/explanation/understanding-the-mcp-server\nauthorization_servers:\n- https://id.cloudbees.io/realms/cloudbees\nscopes:\n- name: mcp:unify:connect\n  description: Required to connect to the Cloudbees Unify MCP Server (named in the WWW-Authenticate challenge).\n- name: openid\n  description: OpenID Connect sign-in.\n- name: profile\n  description: OpenID Connect profile claims.\n- name: email\n  description: OpenID Connect email claim.\n"
source_yaml_url: https://artifacts.apis.io/cloudbees-io/scopes/cloudbees-io-scopes.yml
summary_line: 4 scopes
tags:
- CI/CD
- DevOps
- Feature Flags
- Application Security
- MCP
- Software Delivery
- Release Orchestration
token_bound: false
token_urls: []
---
