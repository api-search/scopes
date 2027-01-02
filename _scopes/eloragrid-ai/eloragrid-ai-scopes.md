---
api_specs:
- filename: eloragrid-ai-mcp-api-openapi.yml
  format: yaml
  label: Elora MCP
  slug: elora-mcp
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-mcp-api-openapi.yml
- filename: eloragrid-ai-agent-keys-api-openapi.yml
  format: yaml
  label: Elora Grid Agent Keys API
  slug: eloragrid-ai-agent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-agent-keys-api-openapi.yml
- filename: eloragrid-ai-allowance-api-openapi.yml
  format: yaml
  label: Elora Grid Allowance API
  slug: eloragrid-ai-allowance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-allowance-api-openapi.yml
- filename: eloragrid-ai-artifacts-api-openapi.yml
  format: yaml
  label: Elora Grid Artifacts API
  slug: eloragrid-ai-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-artifacts-api-openapi.yml
- filename: eloragrid-ai-cables-api-openapi.yml
  format: yaml
  label: Elora Grid Cables API
  slug: eloragrid-ai-cables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-cables-api-openapi.yml
- filename: eloragrid-ai-capabilities-api-openapi.yml
  format: yaml
  label: Elora Grid Capabilities API
  slug: eloragrid-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-capabilities-api-openapi.yml
- filename: eloragrid-ai-deliveries-api-openapi.yml
  format: yaml
  label: Elora Grid Deliveries API
  slug: eloragrid-ai-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-deliveries-api-openapi.yml
- filename: eloragrid-ai-documents-api-openapi.yml
  format: yaml
  label: Elora Grid Documents API
  slug: eloragrid-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-documents-api-openapi.yml
- filename: eloragrid-ai-items-api-openapi.yml
  format: yaml
  label: Elora Grid Items API
  slug: eloragrid-ai-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-items-api-openapi.yml
- filename: eloragrid-ai-tools-api-openapi.yml
  format: yaml
  label: Elora Grid Tools API
  slug: eloragrid-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-tools-api-openapi.yml
authorization_urls:
- https://app.eloragrid.ai/api/mcp/oauth/authorize/
description: ''
docs: https://mcp.eloragrid.ai/docs/agents.md#login-and-permissions
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Elora Grid Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Elora Grid publishes 6 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Elora Grid API on a user''s behalf.


  Tokens are issued from https://app.eloragrid.ai/api/mcp/oauth/token/.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Elora Grid
provider_slug: eloragrid-ai
schemes:
- description: Elora OAuth with PKCE and resource binding for private tools. Public catalogue calls need no login. Consent groups optional creation/editing and downloads; declined scopes are absent from tokens and cannot be added by refresh. Discover the issuer metadata and request new consent for additional scopes.
  flows:
  - authorizationUrl: https://app.eloragrid.ai/api/mcp/oauth/authorize/
    flow: authorizationCode
    tokenUrl: https://app.eloragrid.ai/api/mcp/oauth/token/
  name: EloraOAuth
  source: openapi/eloragrid-ai-mcp-api-openapi.yml
scope_count: 6
scope_names:
- cad:download
- drawings:edit
- drawings:export
- drawings:generate
- drawings:read
- mcp:connect
scopes:
- description: Explicit consent for cad:download
  flows:
  - authorizationCode
  scope: cad:download
- description: Explicit consent for drawings:edit
  flows:
  - authorizationCode
  scope: drawings:edit
- description: Explicit consent for drawings:export
  flows:
  - authorizationCode
  scope: drawings:export
- description: Explicit consent for drawings:generate
  flows:
  - authorizationCode
  scope: drawings:generate
- description: Explicit consent for drawings:read
  flows:
  - authorizationCode
  scope: drawings:read
- description: Connect the selected Elora workspace
  flows:
  - authorizationCode
  scope: mcp:connect
slug: eloragrid-ai-scopes
source_filename: eloragrid-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mcp.eloragrid.ai/docs/agents.md\nschemes:\n- name: EloraOAuth\n  source: openapi/eloragrid-ai-mcp-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.eloragrid.ai/api/mcp/oauth/authorize/\n    tokenUrl: https://app.eloragrid.ai/api/mcp/oauth/token/\n  description: Elora OAuth with PKCE and resource binding for private tools. Public catalogue calls need no login. Consent groups optional creation/editing and downloads; declined scopes are absent from tokens and cannot be added by refresh. Discover the issuer metadata and request new consent for additional scopes.\nscopes:\n- scope: cad:download\n  description: Explicit consent for cad:download\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/eloragrid-ai-mcp-api-openapi.yml\n  - https://mcp.eloragrid.ai/.well-known/oauth-protected-resource\n  tools:\n  - get_account_cad_download\n  consent_group: optional (downloads)\n- scope:\
  \ drawings:edit\n  description: Explicit consent for drawings:edit\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/eloragrid-ai-mcp-api-openapi.yml\n  - https://mcp.eloragrid.ai/.well-known/oauth-protected-resource\n  tools:\n  - apply_elora_drawing_edits\n  - place_elora_drawing\n  consent_group: optional (creation/editing)\n- scope: drawings:export\n  description: Explicit consent for drawings:export\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/eloragrid-ai-mcp-api-openapi.yml\n  - https://mcp.eloragrid.ai/.well-known/oauth-protected-resource\n  tools:\n  - export_elora_drawing\n  consent_group: optional (creation/editing)\n- scope: drawings:generate\n  description: Explicit consent for drawings:generate\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/eloragrid-ai-mcp-api-openapi.yml\n  - https://mcp.eloragrid.ai/.well-known/oauth-protected-resource\n  tools:\n  - generate_elora_drawing\n  - continue_elora_drawing\n  consent_group: optional (creation/editing)\n\
  - scope: drawings:read\n  description: Explicit consent for drawings:read\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/eloragrid-ai-mcp-api-openapi.yml\n  - https://mcp.eloragrid.ai/.well-known/oauth-protected-resource\n  tools:\n  - list_elora_projects\n  - list_elora_drawings\n  - generate_elora_drawing\n  - continue_elora_drawing\n  - get_elora_drawing_request\n  - claim_elora_completion\n  - open_elora_drawing\n  - get_elora_workflow_events\n  - get_elora_drawing_state\n  - apply_elora_drawing_edits\n  - get_elora_edit_batch\n  - place_elora_drawing\n  - export_elora_drawing\n  - get_elora_credits\n  consent_group: required\n- scope: mcp:connect\n  description: Connect the selected Elora workspace\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/eloragrid-ai-mcp-api-openapi.yml\n  - https://mcp.eloragrid.ai/.well-known/oauth-protected-resource\n  tools:\n  - list_elora_projects\n  - list_elora_drawings\n  - generate_elora_drawing\n  - continue_elora_drawing\n\
  \  - get_elora_drawing_request\n  - claim_elora_completion\n  - open_elora_drawing\n  - get_elora_workflow_events\n  - get_elora_drawing_state\n  - apply_elora_drawing_edits\n  - get_elora_edit_batch\n  - place_elora_drawing\n  - export_elora_drawing\n  - get_elora_credits\n  - get_account_cad_download\n  - check_elora_connection\n  consent_group: required\ndocs: https://mcp.eloragrid.ai/docs/agents.md#login-and-permissions\nauthorization_server_metadata: https://app.eloragrid.ai/.well-known/oauth-authorization-server\nconsent_note: Consent shows requested account/read access as required. Drawing creation/editing and downloads are optional groups. Declined scopes are excluded from the token; refreshing cannot add them.\n"
source_yaml_url: https://artifacts.apis.io/eloragrid-ai/scopes/eloragrid-ai-scopes.yml
summary_line: 6 scopes · authorizationCode
tags:
- Company
- Electrical Engineering
- CAD
- Engineering Drawings
- Energy
- AI Drafting
- Equipment Data
- MCP
- Agent-Native
token_bound: false
token_urls:
- https://app.eloragrid.ai/api/mcp/oauth/token/
---
