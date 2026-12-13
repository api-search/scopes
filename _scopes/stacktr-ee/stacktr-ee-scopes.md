---
api_specs:
- filename: stacktr-ee-agent-feedback-api-openapi.yml
  format: yaml
  label: Stacktree Agent feedback API
  slug: stacktr-ee-agent-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-agent-feedback-api-openapi.yml
- filename: stacktr-ee-api-keys-api-openapi.yml
  format: yaml
  label: Stacktree API keys API
  slug: stacktr-ee-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-api-keys-api-openapi.yml
- filename: stacktr-ee-client-spaces-api-openapi.yml
  format: yaml
  label: Stacktree Client spaces API
  slug: stacktr-ee-client-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-client-spaces-api-openapi.yml
- filename: stacktr-ee-custom-domains-api-openapi.yml
  format: yaml
  label: Stacktree Custom domains API
  slug: stacktr-ee-custom-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-custom-domains-api-openapi.yml
- filename: stacktr-ee-feedback-api-openapi.yml
  format: yaml
  label: Stacktree Feedback API
  slug: stacktr-ee-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-feedback-api-openapi.yml
- filename: stacktr-ee-mcp-api-openapi.yml
  format: yaml
  label: Stacktree MCP API
  slug: stacktr-ee-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-mcp-api-openapi.yml
- filename: stacktr-ee-oauth-api-openapi.yml
  format: yaml
  label: Stacktree OAuth API
  slug: stacktr-ee-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-oauth-api-openapi.yml
- filename: stacktr-ee-provision-api-openapi.yml
  format: yaml
  label: Stacktree Provision API
  slug: stacktr-ee-provision-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-provision-api-openapi.yml
- filename: stacktr-ee-share-tokens-api-openapi.yml
  format: yaml
  label: Stacktree Share tokens API
  slug: stacktr-ee-share-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-share-tokens-api-openapi.yml
- filename: stacktr-ee-sign-off-api-openapi.yml
  format: yaml
  label: Stacktree Sign Off API
  slug: stacktr-ee-sign-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-sign-off-api-openapi.yml
- filename: stacktr-ee-sites-api-openapi.yml
  format: yaml
  label: Stacktree Sites API
  slug: stacktr-ee-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-sites-api-openapi.yml
- filename: stacktr-ee-webhooks-api-openapi.yml
  format: yaml
  label: Stacktree Webhooks API
  slug: stacktr-ee-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stacktr-ee/openapi/stacktr-ee-webhooks-api-openapi.yml
authorization_urls:
- https://api.stacktr.ee/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Stacktree Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Stacktree publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Stacktree API on a user''s behalf.


  Tokens are issued from https://api.stacktr.ee/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Stacktree
provider_slug: stacktr-ee
schemes:
- description: OAuth 2.1 with PKCE + Dynamic Client Registration (RFC 7591). Used by claude.ai connectors and other agent runtimes.
  flows:
  - authorizationUrl: https://api.stacktr.ee/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.stacktr.ee/oauth/token
  name: oauth2
  source: openapi/stacktr-ee-openapi.yml
scope_count: 2
scope_names:
- sites:read
- sites:write
scopes:
- description: List and read site metadata.
  flows:
  - authorizationCode
  scope: sites:read
- description: Create, update, and delete sites.
  flows:
  - authorizationCode
  scope: sites:write
slug: stacktr-ee-scopes
source_filename: stacktr-ee-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/stacktr-ee-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/stacktr-ee-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.stacktr.ee/oauth/authorize\n    tokenUrl: https://api.stacktr.ee/oauth/token\n  description: OAuth 2.1 with PKCE + Dynamic Client Registration (RFC 7591). Used by claude.ai\n    connectors and other agent runtimes.\nscopes:\n- scope: sites:read\n  description: List and read site metadata.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/stacktr-ee-openapi.yml\n- scope: sites:write\n  description: Create, update, and delete sites.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/stacktr-ee-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/stacktr-ee/scopes/stacktr-ee-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Company
- Artificial Intelligence
- Publishing
- HTML
- Automation
- Cloud
token_bound: false
token_urls:
- https://api.stacktr.ee/oauth/token
---
