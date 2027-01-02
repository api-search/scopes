---
api_specs:
- filename: liveblocks-comments-api-openapi.yml
  format: yaml
  label: Liveblocks Comments API
  slug: liveblocks-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-comments-api-openapi.yml
- filename: liveblocks-storage-api-openapi.yml
  format: yaml
  label: Liveblocks Storage API
  slug: liveblocks-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-storage-api-openapi.yml
- filename: liveblocks-yjs-api-openapi.yml
  format: yaml
  label: Liveblocks Yjs API
  slug: liveblocks-yjs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-yjs-api-openapi.yml
- filename: liveblocks-ai-api-openapi.yml
  format: yaml
  label: Liveblocks AI API
  slug: liveblocks-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-ai-api-openapi.yml
- filename: liveblocks-auth-api-openapi.yml
  format: yaml
  label: Liveblocks Auth API
  slug: liveblocks-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-auth-api-openapi.yml
- filename: liveblocks-feeds-api-openapi.yml
  format: yaml
  label: Liveblocks Feeds API
  slug: liveblocks-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-feeds-api-openapi.yml
- filename: liveblocks-groups-api-openapi.yml
  format: yaml
  label: Liveblocks Groups API
  slug: liveblocks-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-groups-api-openapi.yml
- filename: liveblocks-management-api-openapi.yml
  format: yaml
  label: Liveblocks Management API
  slug: liveblocks-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-management-api-openapi.yml
- filename: liveblocks-notifications-api-openapi.yml
  format: yaml
  label: Liveblocks Notifications API
  slug: liveblocks-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-notifications-api-openapi.yml
- filename: liveblocks-room-api-openapi.yml
  format: yaml
  label: Liveblocks Room API
  slug: liveblocks-room-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-room-api-openapi.yml
- filename: liveblocks-version-history-api-openapi.yml
  format: yaml
  label: Liveblocks Version History API
  slug: liveblocks-version-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liveblocks/openapi/liveblocks-version-history-api-openapi.yml
authorization_urls: []
description: ''
docs: https://liveblocks.io/docs/api-reference/authentication/permissions
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Liveblocks Scopes
name_suffix: OAuth Scopes
note: Liveblocks publishes two scope vocabularies. OAuth 2.0 scopes `read` and `write` are used by the hosted MCP server. Room permission scopes (strings like *:read, storage:write, comments:none) are used in ID token and access token authentication; they are encoded in `defaultAccesses`, `groupsAccesses`, `usersAccesses` on a room, or granted to an access token via `prepareSession(...).allow(roomPattern, [permissions])`.
oauth_evidence: false
overview: 'No OAuth 2.0 scopes were found for Liveblocks, and nothing on record shows it using OAuth 2.0: no flow, authorization server or token endpoint appears in its published security definitions or documentation.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Liveblocks
provider_slug: liveblocks
schemes: []
scope_count: 0
scope_names: []
scopes: []
slug: liveblocks-scopes
source_filename: liveblocks-scopes.yml
source_heading: OAuth Scopes
source_url: https://liveblocks.io/docs/api-reference/authentication/permissions
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://liveblocks.io/docs/api-reference/authentication/permissions\nsources:\n- https://liveblocks.io/docs/api-reference/authentication/permissions\n- https://liveblocks.io/docs/tools/mcp-server\ndocs: https://liveblocks.io/docs/api-reference/authentication/permissions\nnote: >-\n  Liveblocks publishes two scope vocabularies. OAuth 2.0 scopes `read` and\n  `write` are used by the hosted MCP server. Room permission scopes (strings\n  like *:read, storage:write, comments:none) are used in ID token and access\n  token authentication; they are encoded in `defaultAccesses`,\n  `groupsAccesses`, `usersAccesses` on a room, or granted to an access token\n  via `prepareSession(...).allow(roomPattern, [permissions])`.\nscopes:\n- id: read\n  flow: oauth2\n  surface: mcp.liveblocks.io/mcp\n  description: 'List rooms with `get-rooms` and read their Storage with\n    `get-storage-document`. Tools that change data are unavailable.'\n- id:\
  \ write\n  flow: oauth2\n  surface: mcp.liveblocks.io/mcp\n  description: Allows every tool, including those that create, modify, and delete\n    rooms, threads, comments, and notifications.\nroom_permissions:\n- scope: '*:read'\n  resource: whole room\n  description: Read access to everything.\n- scope: '*:write'\n  resource: whole room\n  description: Write access to everything.\n- scope: storage:read\n  resource: Storage\n  description: Read access to Storage and Yjs documents.\n- scope: storage:write\n  resource: Storage\n  description: Write access to Storage and Yjs documents.\n- scope: storage:none\n  resource: Storage\n  description: No access to Storage or Yjs documents.\n- scope: comments:read\n  resource: Comments\n  description: Read access to public and private threads.\n- scope: comments:write\n  resource: Comments\n  description: Write access to public and private threads.\n- scope: comments:none\n  resource: Comments\n  description: No access to public and private threads.\n\
  - scope: comments:public:read\n  resource: Public threads\n  description: Read access to public threads.\n- scope: comments:public:write\n  resource: Public threads\n  description: Write access to public threads.\n- scope: comments:public:none\n  resource: Public threads\n  description: No access to public threads.\n- scope: comments:private:read\n  resource: Private threads\n  description: Read access to private threads.\n- scope: comments:private:write\n  resource: Private threads\n  description: Write access to private threads.\n- scope: comments:private:none\n  resource: Private threads\n  description: No access to private threads.\n- scope: feeds:read\n  resource: Feeds\n  description: Read access to feeds.\n- scope: feeds:write\n  resource: Feeds\n  description: Write access to feeds.\n- scope: feeds:none\n  resource: Feeds\n  description: No access to feeds.\nlegacy_aliases:\n- 'room:read is a legacy alias for *:read'\n- 'room:write is a legacy alias for *:write'\n"
source_yaml_url: https://artifacts.apis.io/liveblocks/scopes/liveblocks-scopes.yml
summary_line: no OAuth scopes found
tags:
- Real-Time
- Collaboration
- Multiplayer
- Presence
- CRDT
- Yjs
- Comments
- Threads
- Notification
- WebSocket
token_bound: false
token_urls: []
---
