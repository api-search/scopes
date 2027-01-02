---
api_specs:
- filename: files-fm-app-api-openapi.yml
  format: yaml
  label: Files.fm App API
  slug: files-fm-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-app-api-openapi.yml
- filename: files-fm-auth-session-api-openapi.yml
  format: yaml
  label: Files.fm Auth & Session API
  slug: files-fm-auth-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-auth-session-api-openapi.yml
- filename: files-fm-calendar-api-openapi.yml
  format: yaml
  label: Files.fm Calendar API
  slug: files-fm-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-calendar-api-openapi.yml
- filename: files-fm-dms-api-openapi.yml
  format: yaml
  label: Files.fm DMS API
  slug: files-fm-dms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-dms-api-openapi.yml
- filename: files-fm-e-signature-api-openapi.yml
  format: yaml
  label: Files.fm E Signature API
  slug: files-fm-e-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-e-signature-api-openapi.yml
- filename: files-fm-encryption-e2e-api-openapi.yml
  format: yaml
  label: Files.fm Encryption (E2E) API
  slug: files-fm-encryption-e2e-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-encryption-e2e-api-openapi.yml
- filename: files-fm-files-api-openapi.yml
  format: yaml
  label: Files.fm Files API
  slug: files-fm-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-files-api-openapi.yml
- filename: files-fm-folders-api-openapi.yml
  format: yaml
  label: Files.fm Folders API
  slug: files-fm-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-folders-api-openapi.yml
- filename: files-fm-mcp-api-openapi.yml
  format: yaml
  label: Files.fm MCP API
  slug: files-fm-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-mcp-api-openapi.yml
- filename: files-fm-recycle-bin-api-openapi.yml
  format: yaml
  label: Files.fm Recycle Bin API
  slug: files-fm-recycle-bin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-recycle-bin-api-openapi.yml
- filename: files-fm-search-api-openapi.yml
  format: yaml
  label: Files.fm Search API
  slug: files-fm-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-search-api-openapi.yml
- filename: files-fm-sharing-previews-api-openapi.yml
  format: yaml
  label: Files.fm Sharing & Previews API
  slug: files-fm-sharing-previews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/files-fm/openapi/files-fm-sharing-previews-api-openapi.yml
authorization_urls: []
description: ''
docs: https://api.files.fm/api/docs/filesfm_mcp.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Files.fm Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Files.fm publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Files.fm API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Files.fm
provider_slug: files-fm
schemes: []
scope_count: 10
scope_names:
- files:read
- files:write
- files:delete
- dvs:read
- dvs:write
- dvs:manage_access
- dvs:email_send
- calendar:read
- calendar:write
- calendar:manage_access
scopes:
- description: Read files and folders; also needed for recycle bin and version listing.
  flows: []
  scope: files:read
- description: 'Storage changes: create folders, add files, rename, move and copy files; DVS file attachments.'
  flows: []
  scope: files:write
- description: Delete and replace (move to recycle bin or replace content); restore deleted items and file versions.
  flows: []
  scope: files:delete
- description: Read DVS/DMS registers; OAuth reads need files:read dvs:read.
  flows: []
  scope: dvs:read
- description: Create and change DVS records and add comments.
  flows: []
  scope: dvs:write
- description: Set project members; must be requested explicitly.
  flows: []
  scope: dvs:manage_access
- description: Send DVS email mailings.
  flows: []
  scope: dvs:email_send
- description: Read calendars and events.
  flows: []
  scope: calendar:read
- description: Create
  flows: []
  scope: calendar:write
- description: Change calendar sharing.
  flows: []
  scope: calendar:manage_access
slug: files-fm-scopes
source_filename: files-fm-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-24''

  method: searched

  source: https://api.files.fm/api/docs/filesfm_mcp.md

  docs: https://api.files.fm/api/docs/filesfm_mcp.md

  applies_to: Files.fm MCP server OAuth grants (https://files.fm/mcp); the REST API uses user access tokens without scopes.

  scopes:

  - {name: ''files:read'', description: Read files and folders; also needed for recycle bin and version listing.}

  - {name: ''files:write'', description: ''Storage changes: create folders, add files, rename, move and copy files; DVS file attachments.''}

  - {name: ''files:delete'', description: Delete and replace (move to recycle bin or replace content); restore deleted items and file versions.}

  - {name: ''dvs:read'', description: Read DVS/DMS registers; OAuth reads need files:read dvs:read.}

  - {name: ''dvs:write'', description: Create and change DVS records and add comments.}

  - {name: ''dvs:manage_access'', description: Set project members; must be requested explicitly.}

  - {name: ''dvs:email_send'', description: Send DVS email mailings.}

  - {name: ''calendar:read'', description: Read calendars and events.}

  - {name: ''calendar:write'', description: Create, update and delete calendar events.}

  - {name: ''calendar:manage_access'', description: Change calendar sharing.}

  insufficient_scope: ''A missing scope returns HTTP 403 with WWW-Authenticate: Bearer error="insufficient_scope", scope="files:read dvs:read" (or ... dvs:write for writes).''

  '
source_yaml_url: https://artifacts.apis.io/files-fm/scopes/files-fm-scopes.yml
summary_line: 10 scopes
tags:
- Cloud Storage
- File Sharing
- Document Management
- WebDAV
- MCP
- Latvia
- Company
token_bound: false
token_urls: []
---
