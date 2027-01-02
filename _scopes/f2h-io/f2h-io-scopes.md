---
authorization_urls: []
description: ''
docs: https://f2h.io/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: File2Host Scopes
name_suffix: OAuth Scopes
note: Scope descriptions verbatim from auth.md; the tool-to-scope grouping is inferred from those descriptions, not published per tool.
oauth_evidence: true
overview: 'File2Host publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the File2Host API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: File2Host
provider_slug: f2h-io
schemes: []
scope_count: 3
scope_names:
- files:read
- files:write
- files:delete
scopes:
- description: list and look up files
  flows: []
  scope: files:read
- description: upload, organize, share
  flows: []
  scope: files:write
- description: move items to the trash
  flows: []
  scope: files:delete
slug: f2h-io-scopes
source_filename: f2h-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://f2h.io/auth.md\n- https://api.f2h.io/.well-known/oauth-authorization-server\n- https://api.f2h.io/.well-known/oauth-protected-resource/mcp\ndocs: https://f2h.io/auth.md\nscopes:\n- name: files:read\n  description: list and look up files\n  tools:\n  - list_my_files\n  - check_inbox\n  - get_file\n  - download_file\n  - get_account\n- name: files:write\n  description: upload, organize, share\n  tools:\n  - upload_file\n  - organize_files\n  - set_sharing\n- name: files:delete\n  description: move items to the trash\n  tools:\n  - delete_files\nnote: Scope descriptions verbatim from auth.md; the tool-to-scope grouping is inferred from those descriptions, not published per tool.\n"
source_yaml_url: https://artifacts.apis.io/f2h-io/scopes/f2h-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- File Sharing
- File Hosting
- Cloud Storage
- MCP
- OAuth
- AI Agents
token_bound: false
token_urls: []
---
