---
api_specs:
- filename: bugsmash-io-comments-openapi-generated.yml
  format: yaml
  label: BugSmash comments API
  slug: comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-comments-openapi-generated.yml
- filename: bugsmash-io-folders-openapi-generated.yml
  format: yaml
  label: BugSmash folders API
  slug: folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-folders-openapi-generated.yml
- filename: bugsmash-io-projects-openapi-generated.yml
  format: yaml
  label: BugSmash projects API
  slug: projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-projects-openapi-generated.yml
- filename: bugsmash-io-versions-openapi-generated.yml
  format: yaml
  label: BugSmash versions API
  slug: versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-versions-openapi-generated.yml
- filename: bugsmash-io-webhooks-openapi-generated.yml
  format: yaml
  label: BugSmash webhooks API
  slug: webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bugsmash-io/openapi/_ae-authored/bugsmash-io-webhooks-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://bugsmash.io/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: BugSmash Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'BugSmash publishes 13 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BugSmash API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BugSmash
provider_slug: bugsmash-io
schemes: []
scope_count: 13
scope_names:
- mcp:use
- projects:read
- projects:write
- versions:read
- versions:write
- folders:read
- folders:write
- comments:read
- comments:write
- webhooks:read
- webhooks:write
- ai:read
- ai:write
scopes:
- description: Use the BugSmash MCP server (also required by prepare_file_upload).
  flows: []
  scope: mcp:use
- description: ''
  flows: []
  scope: projects:read
- description: ''
  flows: []
  scope: projects:write
- description: ''
  flows: []
  scope: versions:read
- description: ''
  flows: []
  scope: versions:write
- description: ''
  flows: []
  scope: folders:read
- description: ''
  flows: []
  scope: folders:write
- description: ''
  flows: []
  scope: comments:read
- description: ''
  flows: []
  scope: comments:write
- description: ''
  flows: []
  scope: webhooks:read
- description: ''
  flows: []
  scope: webhooks:write
- description: ''
  flows: []
  scope: ai:read
- description: ''
  flows: []
  scope: ai:write
slug: bugsmash-io-scopes
source_filename: bugsmash-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://api.bugsmash.io/.well-known/oauth-authorization-server\n- https://bugsmash.io/mcp/\ndocs: https://bugsmash.io/mcp/\nscopes:\n- scope: mcp:use\n  source: https://api.bugsmash.io/.well-known/oauth-authorization-server\n  tools:\n  - prepare_file_upload\n  docs: https://bugsmash.io/mcp/\n  description: Use the BugSmash MCP server (also required by prepare_file_upload).\n- scope: projects:read\n  source: https://api.bugsmash.io/.well-known/oauth-authorization-server\n  tools:\n  - list_projects\n  - get_project\n  docs: https://bugsmash.io/mcp/\n- scope: projects:write\n  source: https://api.bugsmash.io/.well-known/oauth-authorization-server\n  tools:\n  - create_project\n  - update_project\n  - delete_project\n  docs: https://bugsmash.io/mcp/\n- scope: versions:read\n  source: https://api.bugsmash.io/.well-known/oauth-authorization-server\n  tools:\n  - list_versions\n  - get_version\n  docs: https://bugsmash.io/mcp/\n\
  - scope: versions:write\n  source: https://api.bugsmash.io/.well-known/oauth-authorization-server\n  tools:\n  - create_version\n  - delete_version\n  docs: https://bugsmash.io/mcp/\n- scope: folders:read\n  source: https://api.bugsmash.io/.well-known/oauth-authorization-server\n  tools:\n  - list_folders\n  - get_folder\n  docs: https://bugsmash.io/mcp/\n- scope: folders:write\n  source: https://api.bugsmash.io/.well-known/oauth-authorization-server\n  tools:\n  - create_folder\n  - update_folder\n  - delete_folder\n  docs: https://bugsmash.io/mcp/\n- scope: comments:read\n  source: https://api.bugsmash.io/.well-known/oauth-authorization-server\n  tools:\n  - list_comments\n  - get_comment\n  - list_replies\n  docs: https://bugsmash.io/mcp/\n- scope: comments:write\n  source: https://api.bugsmash.io/.well-known/oauth-authorization-server\n  tools:\n  - create_comment\n  - create_reply\n  - update_comment\n  - delete_comment\n  - delete_reply\n  docs: https://bugsmash.io/mcp/\n- scope:\
  \ webhooks:read\n  source: https://api.bugsmash.io/.well-known/oauth-authorization-server\n  tools:\n  - list_webhooks\n  docs: https://bugsmash.io/mcp/\n- scope: webhooks:write\n  source: https://api.bugsmash.io/.well-known/oauth-authorization-server\n  tools:\n  - update_webhook\n  - test_webhook\n  - delete_webhook\n  docs: https://bugsmash.io/mcp/\n- scope: ai:read\n  source: https://api.bugsmash.io/.well-known/oauth-authorization-server\n  note: Advertised in scopes_supported; no published tool in the MCP page table requires it.\n- scope: ai:write\n  source: https://api.bugsmash.io/.well-known/oauth-authorization-server\n  note: Advertised in scopes_supported; no published tool in the MCP page table requires it.\n"
source_yaml_url: https://artifacts.apis.io/bugsmash-io/scopes/bugsmash-io-scopes.yml
summary_line: 13 scopes
tags:
- Company
- Visual Feedback
- Design Review
- Annotation
- Collaboration
- Bug Tracking
- Webhook
- MCP
- Proofing
token_bound: false
token_urls: []
---
