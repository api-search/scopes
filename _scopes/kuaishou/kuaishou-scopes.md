---
api_specs:
- filename: kuaishou-openapi-generated.yml
  format: yaml
  label: Kuaishou API
  slug: kuaishou-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kuaishou/openapi/_ae-authored/kuaishou-openapi-generated.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Kuaishou Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Kuaishou publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Kuaishou API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Kuaishou
provider_slug: kuaishou
schemes: []
scope_count: 3
scope_names:
- generation.create
- generation.read
- account.credit.read
scopes:
- description: Submit generation tasks (text-to-image, image-to-image, text-to-video, image-to-video) and upload the source files they consume. This is the write/spend scope — generation consumes account credits.
  flows: []
  scope: generation.create
- description: Read the status and result URLs of previously submitted generation tasks (the query_tasks tool).
  flows: []
  scope: generation.read
- description: Read membership tier and remaining credit balance (the query_membership_and_credits tool).
  flows: []
  scope: account.credit.read
slug: kuaishou-scopes
source_filename: kuaishou-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-08-12'\nmethod: probed\nsource: https://kling.ai/.well-known/oauth-protected-resource (HTTP 200, application/json) and https://kling.ai/.well-known/oauth-authorization-server/auth\n  (HTTP 200, application/json), both fetched 2026-08-12\nnotes: These scopes are not derived from any spec and not guessed — they are read verbatim from the scopes_supported\n  array of Kuaishou's own machine-readable OAuth metadata for the Kling AI MCP server. The descriptions below are\n  the pipeline's plain-language reading of each scope name; the provider publishes the identifiers only, with no\n  scope reference page found. The Kuaishou Open Platform (open.kuaishou.com) and Kwai for Business (developers.kwai.com)\n  publish NO scope reference on any public surface, so no scopes are asserted for them.\napis:\n- api: kuaishou:kling-ai\n  authorization_server: https://kling.ai/auth\n  resource: https://kling.ai/mcp\n  flow: authorization_code\n  pkce: S256\n  dynamic_client_registration:\
  \ https://kling.ai/auth/register\n  scope_count: 3\n  scopes:\n  - name: generation.create\n    description: Submit generation tasks (text-to-image, image-to-image, text-to-video, image-to-video) and upload\n      the source files they consume. This is the write/spend scope — generation consumes account credits.\n    verified: true\n    source: scopes_supported\n  - name: generation.read\n    description: Read the status and result URLs of previously submitted generation tasks (the query_tasks tool).\n    verified: true\n    source: scopes_supported\n  - name: account.credit.read\n    description: Read membership tier and remaining credit balance (the query_membership_and_credits tool).\n    verified: true\n    source: scopes_supported\n- api: kuaishou:open-platform\n  scope_count: 0\n  scopes: []\n  note: The Open Platform runs an OAuth 2.0 authorization-code flow at /oauth2/authorize and /oauth2/access_token\n    and a client_credentials flow for standalone mini programs, but its permission/product\
  \ reference sits inside\n    the registered-developer console. No public scope list was retrievable, so none is asserted.\n- api: kuaishou:kwai-for-business\n  scope_count: 0\n  scopes: []\n  note: No authorization or token endpoint could be confirmed on the public surface.\ndocs: null\ndocs_note: No human-readable scope/permission reference page was found for the Kling AI OAuth scopes; the machine-readable\n  metadata document is the only public source.\nscopes:\n- name: generation.create\n  description: Submit generation tasks (text-to-image, image-to-image, text-to-video, image-to-video) and upload\n    the source files they consume. This is the write/spend scope — generation consumes account credits.\n  verified: true\n  source: scopes_supported\n  api: kuaishou:kling-ai\n- name: generation.read\n  description: Read the status and result URLs of previously submitted generation tasks (the query_tasks tool).\n  verified: true\n  source: scopes_supported\n  api: kuaishou:kling-ai\n- name:\
  \ account.credit.read\n  description: Read membership tier and remaining credit balance (the query_membership_and_credits tool).\n  verified: true\n  source: scopes_supported\n  api: kuaishou:kling-ai\n"
source_yaml_url: https://artifacts.apis.io/kuaishou/scopes/kuaishou-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Consumer
- Social
- Video
- Short Video
- Live Streaming
- Advertising
- Marketing
- Social Media
- Content
- China
- Artificial Intelligence
- Generative AI
- Machine Learning
- MCP
token_bound: false
token_urls: []
---
