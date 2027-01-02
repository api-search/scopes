---
api_specs:
- filename: oversia-ai-approvals-api-openapi.yml
  format: yaml
  label: Oversia Approvals API
  slug: oversia-ai-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-approvals-api-openapi.yml
- filename: oversia-ai-decisions-api-openapi.yml
  format: yaml
  label: Oversia Decisions API
  slug: oversia-ai-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-decisions-api-openapi.yml
- filename: oversia-ai-evidence-api-openapi.yml
  format: yaml
  label: Oversia Evidence API
  slug: oversia-ai-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-evidence-api-openapi.yml
- filename: oversia-ai-gate-api-openapi.yml
  format: yaml
  label: Oversia Gate API
  slug: oversia-ai-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-gate-api-openapi.yml
- filename: oversia-ai-reports-api-openapi.yml
  format: yaml
  label: Oversia Reports API
  slug: oversia-ai-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-reports-api-openapi.yml
- filename: oversia-ai-systems-api-openapi.yml
  format: yaml
  label: Oversia Systems API
  slug: oversia-ai-systems-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-systems-api-openapi.yml
- filename: oversia-ai-usage-api-openapi.yml
  format: yaml
  label: Oversia Usage API
  slug: oversia-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-usage-api-openapi.yml
- filename: oversia-ai-verify-api-openapi.yml
  format: yaml
  label: Oversia Verify API
  slug: oversia-ai-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-verify-api-openapi.yml
- filename: oversia-ai-webhooks-api-openapi.yml
  format: yaml
  label: Oversia Webhooks API
  slug: oversia-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oversia-ai/openapi/oversia-ai-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://oversia.ai/docs
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Oversia Scopes
name_suffix: OAuth Scopes
note: The published OpenAPI declares only an http bearer scheme. The OAuth 2.1 surface (account MCP server and the Zapier-style OAuth 2 PKCE sign-in documented at https://oversia.ai/docs) advertises one scope in both its protected-resource and authorization-server metadata (https://oversia.ai/.well-known/oauth-authorization-server). The CIBA endpoint advertises scope openid.
oauth_evidence: true
overview: 'Oversia publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Oversia API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Oversia
provider_slug: oversia-ai
schemes: []
scope_count: 2
scope_names:
- decisions
- openid
scopes:
- description: Access to the account's decision tools (log_decision, get_decision, list_held) via OAuth.
  flows: []
  scope: decisions
- description: Scope for the OpenID CIBA poll-mode endpoint (business accounts).
  flows: []
  scope: openid
slug: oversia-ai-scopes
source_filename: oversia-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://oversia.ai/.well-known/oauth-protected-resource\ndocs: https://oversia.ai/docs\nnote: The published OpenAPI declares only an http bearer scheme. The OAuth 2.1 surface (account MCP server and the Zapier-style\n  OAuth 2 PKCE sign-in documented at https://oversia.ai/docs) advertises one scope in both its protected-resource and\n  authorization-server metadata (https://oversia.ai/.well-known/oauth-authorization-server). The CIBA endpoint advertises scope openid.\nscopes:\n- name: decisions\n  description: Access to the account's decision tools (log_decision, get_decision, list_held) via OAuth.\n  source: https://oversia.ai/.well-known/oauth-protected-resource\n- name: openid\n  description: Scope for the OpenID CIBA poll-mode endpoint (business accounts).\n  source: https://oversia.ai/v1/ciba/.well-known/openid-configuration\n"
source_yaml_url: https://artifacts.apis.io/oversia-ai/scopes/oversia-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Artificial Intelligence
- AI Governance
- Compliance
- EU AI Act
- Human-in-the-loop
- MCP
- Agents
- Audit Trail
- Approvals
token_bound: false
token_urls: []
---
