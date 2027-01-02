---
api_specs:
- filename: extraordinaire-ai-files-api-openapi.yml
  format: yaml
  label: Extraordinaire Files API
  slug: extraordinaire-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extraordinaire-ai/openapi/extraordinaire-ai-files-api-openapi.yml
- filename: extraordinaire-ai-requests-api-openapi.yml
  format: yaml
  label: Extraordinaire Requests API
  slug: extraordinaire-ai-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extraordinaire-ai/openapi/extraordinaire-ai-requests-api-openapi.yml
- filename: extraordinaire-ai-sandbox-api-openapi.yml
  format: yaml
  label: Extraordinaire Sandbox API
  slug: extraordinaire-ai-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extraordinaire-ai/openapi/extraordinaire-ai-sandbox-api-openapi.yml
authorization_urls: []
description: ''
docs: https://work.extraordinaire.ai/developers/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Extraordinaire Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Extraordinaire publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Extraordinaire API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Extraordinaire
provider_slug: extraordinaire-ai
schemes: []
scope_count: 6
scope_names:
- requests:write
- requests:read
- results:read
- work:read
- drafts:write
- proposals:write
scopes:
- description: ''
  flows: []
  scope: requests:write
- description: ''
  flows: []
  scope: requests:read
- description: ''
  flows: []
  scope: results:read
- description: ''
  flows: []
  scope: work:read
- description: ''
  flows: []
  scope: drafts:write
- description: ''
  flows: []
  scope: proposals:write
slug: extraordinaire-ai-scopes
source_filename: extraordinaire-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Perla OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://work.extraordinaire.ai/.well-known/oauth-authorization-server\ndocs: https://work.extraordinaire.ai/developers/mcp\napplies_to: MCP server only (tokens are issued for resource https://work.extraordinaire.ai/mcp, RFC 8707, and refused by the REST API)\nscopes:\n- name: requests:write\n  tools:\n  - request_help\n  - attach_context\n  - attach_file\n  - answer_questions\n  - update_brief\n  - propose_scope\n  - draft_reply\n  - send_message\n  - propose_change\n  - propose_times\n- name: requests:read\n  tools:\n  - get_status\n  - prepare_approval\n  - list_requests\n  - list_open\n  - list_waiting\n  - get_progress\n  - get_shared_work\n  - get_messages\n  - get_changes\n  - search_solutions\n- name: results:read\n  tools:\n  - get_result\n- name: work:read\n  tools:\n  - list_waiting\n  - list_my_work\n  - get_work\n  - get_decisions\n  - list_opportunities\n  - get_offer\n  - list_offers\n\
  \  - get_shared_work\n  - get_messages\n  - get_changes\n  - list_open_projects\n  - search_solutions\n  - list_referrals\n- name: drafts:write\n  tools:\n  - workspace_run\n  - draft_update\n  - draft_submission\n  - draft_expert_profile\n  - draft_product_listing\n  - draft_publication\n  - draft_channel_post\n  - share_opportunity\n  - send_message\n  - propose_change\n  - propose_times\n  - draft_application\n- name: proposals:write\n  tools:\n  - attach_file\n  - draft_proposal\n  - draft_offer\n  - get_offer\n  - update_offer\n  - list_offers\n  - refer_client\n  - suggest_partners\n"
source_yaml_url: https://artifacts.apis.io/extraordinaire-ai/scopes/extraordinaire-ai-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- Experts
- Marketplace
- Professional Services
- A2A
token_bound: false
token_urls: []
---
