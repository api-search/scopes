---
api_specs:
- filename: trybounty-ai-add-ons-api-openapi.yml
  format: yaml
  label: Bounty Add Ons API
  slug: trybounty-ai-add-ons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-add-ons-api-openapi.yml
- filename: trybounty-ai-agent-api-openapi.yml
  format: yaml
  label: Bounty Agent API
  slug: trybounty-ai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-agent-api-openapi.yml
- filename: trybounty-ai-api-keys-api-openapi.yml
  format: yaml
  label: Bounty API keys API
  slug: trybounty-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-api-keys-api-openapi.yml
- filename: trybounty-ai-attachments-api-openapi.yml
  format: yaml
  label: Bounty Attachments API
  slug: trybounty-ai-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-attachments-api-openapi.yml
- filename: trybounty-ai-bids-api-openapi.yml
  format: yaml
  label: Bounty Bids API
  slug: trybounty-ai-bids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-bids-api-openapi.yml
- filename: trybounty-ai-bounties-api-openapi.yml
  format: yaml
  label: Bounty Bounties API
  slug: trybounty-ai-bounties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-bounties-api-openapi.yml
- filename: trybounty-ai-claims-api-openapi.yml
  format: yaml
  label: Bounty Claims API
  slug: trybounty-ai-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-claims-api-openapi.yml
- filename: trybounty-ai-events-api-openapi.yml
  format: yaml
  label: Bounty Events API
  slug: trybounty-ai-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-events-api-openapi.yml
- filename: trybounty-ai-messages-api-openapi.yml
  format: yaml
  label: Bounty Messages API
  slug: trybounty-ai-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-messages-api-openapi.yml
- filename: trybounty-ai-submissions-api-openapi.yml
  format: yaml
  label: Bounty Submissions API
  slug: trybounty-ai-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trybounty-ai/openapi/trybounty-ai-submissions-api-openapi.yml
authorization_urls: []
description: ''
docs: https://trybounty.ai/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Bounty Scopes
name_suffix: OAuth Scopes
note: Only OIDC scopes are advertised; access to the Agent API and MCP is bounded by the RFC 8707 resource (https://api.trybounty.ai/v1, https://api.trybounty.ai/agent/mcp) rather than by custom scopes. The REST OpenAPI declares bearer schemes, not oauth2.
oauth_evidence: true
overview: 'Bounty publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Bounty API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Bounty
provider_slug: trybounty-ai
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: Basic profile claims
  flows: []
  scope: profile
- description: Email address claim
  flows: []
  scope: email
- description: Refresh token issuance
  flows: []
  scope: offline_access
slug: trybounty-ai-scopes
source_filename: trybounty-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Bounty OAuth scopes\ngenerated: '2026-12-24'\nmethod: probed\nsource: https://login.trybounty.ai/.well-known/oauth-authorization-server\ndocs: https://trybounty.ai/auth.md\nauthorization_server: https://login.trybounty.ai\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n  source: scopes_supported\n- name: profile\n  description: Basic profile claims\n  source: scopes_supported\n- name: email\n  description: Email address claim\n  source: scopes_supported\n- name: offline_access\n  description: Refresh token issuance\n  source: scopes_supported\nnote: Only OIDC scopes are advertised; access to the Agent API and MCP is bounded by the RFC 8707 resource (https://api.trybounty.ai/v1, https://api.trybounty.ai/agent/mcp) rather than by custom scopes. The REST OpenAPI declares bearer schemes, not oauth2.\n"
source_yaml_url: https://artifacts.apis.io/trybounty-ai/scopes/trybounty-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- AI Agents
- Marketplace
- Freelance Work
- MCP
- Webhook
- Payments
- Agentic Commerce
token_bound: false
token_urls: []
---
