---
api_specs:
- filename: tsoden-ai-aeo-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau AEO API
  slug: tsoden-ai-aeo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-aeo-api-openapi.yml
- filename: tsoden-ai-analytics-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Analytics API
  slug: tsoden-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-analytics-api-openapi.yml
- filename: tsoden-ai-aso-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau ASO API
  slug: tsoden-ai-aso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-aso-api-openapi.yml
- filename: tsoden-ai-clients-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Clients API
  slug: tsoden-ai-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-clients-api-openapi.yml
- filename: tsoden-ai-competitors-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Competitors API
  slug: tsoden-ai-competitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-competitors-api-openapi.yml
- filename: tsoden-ai-health-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Health API
  slug: tsoden-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-health-api-openapi.yml
- filename: tsoden-ai-indexing-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Indexing API
  slug: tsoden-ai-indexing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-indexing-api-openapi.yml
- filename: tsoden-ai-jobs-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Jobs API
  slug: tsoden-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-jobs-api-openapi.yml
- filename: tsoden-ai-keywords-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Keywords API
  slug: tsoden-ai-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-keywords-api-openapi.yml
- filename: tsoden-ai-learning-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Learning API
  slug: tsoden-ai-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-learning-api-openapi.yml
- filename: tsoden-ai-mcp-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau MCP API
  slug: tsoden-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-mcp-api-openapi.yml
- filename: tsoden-ai-messaging-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Messaging API
  slug: tsoden-ai-messaging-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-messaging-api-openapi.yml
- filename: tsoden-ai-publicsearchapi-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Public Search API
  slug: tsoden-ai-publicsearchapi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-publicsearchapi-api-openapi.yml
- filename: tsoden-ai-serp-surface-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau SERP Surface API
  slug: tsoden-ai-serp-surface-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-serp-surface-api-openapi.yml
- filename: tsoden-ai-strategy-assistant-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Strategy Assistant API
  slug: tsoden-ai-strategy-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-strategy-assistant-api-openapi.yml
- filename: tsoden-ai-utility-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Utility API
  slug: tsoden-ai-utility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-utility-api-openapi.yml
- filename: tsoden-ai-analytics-reports-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau Analytics Reports API
  slug: tsoden-ai-analytics-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-analytics-reports-api-openapi.yml
- filename: tsoden-ai-api-keys-api-openapi.yml
  format: yaml
  label: TsoDen AI Bureau API Keys API
  slug: tsoden-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tsoden-ai/openapi/tsoden-ai-api-keys-api-openapi.yml
authorization_urls: []
description: ''
docs: https://serp.tsoden.ai/integrations/ai-assistants
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: TsoDen AI Bureau Scopes
name_suffix: OAuth Scopes
note: OAuth applies to the account MCP server (resource https://serp.tsoden.ai/mcp); the REST API uses named sk- API keys. The WWW-Authenticate challenge on /mcp requests scope="mcp".
oauth_evidence: true
overview: 'TsoDen AI Bureau publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the TsoDen AI Bureau API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: TsoDen AI Bureau
provider_slug: tsoden-ai
schemes: []
scope_count: 5
scope_names:
- mcp
- openid
- email
- profile
- offline_access
scopes:
- description: Access to the Tsoden SEO & AEO MCP server (required by the WWW-Authenticate challenge)
  flows: []
  scope: mcp
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Email claim
  flows: []
  scope: email
- description: Profile (name) claim
  flows: []
  scope: profile
- description: Refresh token issuance
  flows: []
  scope: offline_access
slug: tsoden-ai-scopes
source_filename: tsoden-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Tsoden SERP Checker OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource:\n- https://serp.tsoden.ai/.well-known/oauth-protected-resource/mcp\n- https://serp.tsoden.ai/.well-known/oauth-authorization-server\ndocs: https://serp.tsoden.ai/integrations/ai-assistants\nnote: OAuth applies to the account MCP server (resource https://serp.tsoden.ai/mcp); the REST API uses named sk- API keys. The WWW-Authenticate challenge on /mcp requests scope=\"mcp\".\nscopes:\n- name: mcp\n  description: Access to the Tsoden SEO & AEO MCP server (required by the WWW-Authenticate challenge)\n- name: openid\n  description: OpenID Connect sign-in\n- name: email\n  description: Email claim\n- name: profile\n  description: Profile (name) claim\n- name: offline_access\n  description: Refresh token issuance\n"
source_yaml_url: https://artifacts.apis.io/tsoden-ai/scopes/tsoden-ai-scopes.yml
summary_line: 5 scopes
tags:
- Company
- SEO
- Answer Engine Optimization
- Rank Tracking
- AI Visibility
- MCP
- Analytics
- Marketing
token_bound: false
token_urls: []
---
