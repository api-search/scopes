---
api_specs:
- filename: restivity-ai-comments-api-openapi.yml
  format: yaml
  label: Restivity Comments API
  slug: restivity-ai-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-comments-api-openapi.yml
- filename: restivity-ai-focus-api-openapi.yml
  format: yaml
  label: Restivity Focus API
  slug: restivity-ai-focus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-focus-api-openapi.yml
- filename: restivity-ai-pomodoro-api-openapi.yml
  format: yaml
  label: Restivity Pomodoro API
  slug: restivity-ai-pomodoro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-pomodoro-api-openapi.yml
- filename: restivity-ai-profile-api-openapi.yml
  format: yaml
  label: Restivity Profile API
  slug: restivity-ai-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-profile-api-openapi.yml
- filename: restivity-ai-projects-api-openapi.yml
  format: yaml
  label: Restivity Projects API
  slug: restivity-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-projects-api-openapi.yml
- filename: restivity-ai-public-api-openapi.yml
  format: yaml
  label: Restivity Public API
  slug: restivity-ai-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-public-api-openapi.yml
- filename: restivity-ai-tags-api-openapi.yml
  format: yaml
  label: Restivity Tags API
  slug: restivity-ai-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-tags-api-openapi.yml
- filename: restivity-ai-tasks-api-openapi.yml
  format: yaml
  label: Restivity Tasks API
  slug: restivity-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-tasks-api-openapi.yml
- filename: restivity-ai-teams-api-openapi.yml
  format: yaml
  label: Restivity Teams API
  slug: restivity-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-teams-api-openapi.yml
- filename: restivity-ai-work-sessions-api-openapi.yml
  format: yaml
  label: Restivity Work Sessions API
  slug: restivity-ai-work-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-work-sessions-api-openapi.yml
- filename: restivity-ai-workspaces-api-openapi.yml
  format: yaml
  label: Restivity Workspaces API
  slug: restivity-ai-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/restivity-ai/openapi/restivity-ai-workspaces-api-openapi.yml
authorization_urls:
- https://restivity.ai/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Restivity Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Restivity publishes 18 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Restivity API on a user''s behalf.


  Tokens are issued from https://restivity.ai/api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Restivity
provider_slug: restivity-ai
schemes:
- description: 'OAuth 2.1 authorization code with PKCE (S256). Use Dynamic Client Registration (RFC 7591) via POST /api/oauth/register, then drive the user through /oauth/authorize → /api/oauth/token. profile:delete is intentionally not offered: account removal is human-only.'
  flows:
  - authorizationUrl: https://restivity.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://restivity.ai/api/oauth/token
  name: oauth2
  source: openapi/restivity-ai-openapi.json
scope_count: 18
scope_names:
- comments:delete
- comments:read
- comments:write
- earnings:read
- pomodoro:delete
- pomodoro:read
- pomodoro:write
- profile:read
- profile:write
- projects:delete
- projects:read
- projects:write
- tags:delete
- tags:read
- tags:write
- tasks:delete
- tasks:read
- tasks:write
scopes:
- description: Soft-delete comments.
  flows:
  - authorizationCode
  scope: comments:delete
- description: Read task comments.
  flows:
  - authorizationCode
  scope: comments:read
- description: Create, edit and restore task comments.
  flows:
  - authorizationCode
  scope: comments:write
- description: Read earnings summaries (worked hours and amounts by project, client, and period).
  flows:
  - authorizationCode
  scope: earnings:read
- description: Soft-delete pomodoro sessions.
  flows:
  - authorizationCode
  scope: pomodoro:delete
- description: Read pomodoro / work-session history, and preview where a session can be moved.
  flows:
  - authorizationCode
  scope: pomodoro:read
- description: Start, update and restore pomodoro sessions, and move a session, decide a move request or undo a move.
  flows:
  - authorizationCode
  scope: pomodoro:write
- description: Read the user profile.
  flows:
  - authorizationCode
  scope: profile:read
- description: Update whitelisted profile fields.
  flows:
  - authorizationCode
  scope: profile:write
- description: Soft-delete projects.
  flows:
  - authorizationCode
  scope: projects:delete
- description: Read projects and the status lists of projects, teams and workspaces.
  flows:
  - authorizationCode
  scope: projects:read
- description: Create, update and restore projects, use the agent inbox, change the status lists of projects, teams and workspaces, and reopen an archived team.
  flows:
  - authorizationCode
  scope: projects:write
- description: Soft-delete tags.
  flows:
  - authorizationCode
  scope: tags:delete
- description: Read tags.
  flows:
  - authorizationCode
  scope: tags:read
- description: Create, rename and restore tags.
  flows:
  - authorizationCode
  scope: tags:write
- description: Soft-delete tasks (30-day retention).
  flows:
  - authorizationCode
  scope: tasks:delete
- description: 'Read tasks: list, get, full-text search and the today list.'
  flows:
  - authorizationCode
  scope: tasks:read
- description: Create, update and restore tasks, batch-update them, and change or skip the rule of a recurring series.
  flows:
  - authorizationCode
  scope: tasks:write
slug: restivity-ai-scopes
source_filename: restivity-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/restivity-ai-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/restivity-ai-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://restivity.ai/oauth/authorize\n    tokenUrl: https://restivity.ai/api/oauth/token\n  description: 'OAuth 2.1 authorization code with PKCE (S256). Use Dynamic Client Registration\n    (RFC 7591) via POST /api/oauth/register, then drive the user through /oauth/authorize →\n    /api/oauth/token. profile:delete is intentionally not offered: account removal is human-only.'\nscopes:\n- scope: comments:delete\n  description: Soft-delete comments.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: comments:read\n  description: Read task comments.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: comments:write\n  description: Create, edit and restore task comments.\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: earnings:read\n  description: Read earnings summaries (worked hours and amounts by project, client, and period).\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: pomodoro:delete\n  description: Soft-delete pomodoro sessions.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: pomodoro:read\n  description: Read pomodoro / work-session history, and preview where a session can be moved.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: pomodoro:write\n  description: Start, update and restore pomodoro sessions, and move a session, decide a move\n    request or undo a move.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: profile:read\n  description: Read the user profile.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n\
  - scope: profile:write\n  description: Update whitelisted profile fields.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: projects:delete\n  description: Soft-delete projects.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: projects:read\n  description: Read projects and the status lists of projects, teams and workspaces.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: projects:write\n  description: Create, update and restore projects, use the agent inbox, change the status lists\n    of projects, teams and workspaces, and reopen an archived team.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: tags:delete\n  description: Soft-delete tags.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: tags:read\n  description: Read tags.\n  flows:\n  - authorizationCode\n  sources:\n\
  \  - openapi/restivity-ai-openapi.json\n- scope: tags:write\n  description: Create, rename and restore tags.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: tasks:delete\n  description: Soft-delete tasks (30-day retention).\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: tasks:read\n  description: 'Read tasks: list, get, full-text search and the today list.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n- scope: tasks:write\n  description: Create, update and restore tasks, batch-update them, and change or skip the rule\n    of a recurring series.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/restivity-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/restivity-ai/scopes/restivity-ai-scopes.yml
summary_line: 18 scopes · authorizationCode
tags:
- Productivity
- Artificial Intelligence
- Task Management
- Time Tracking
- Invoicing
token_bound: false
token_urls:
- https://restivity.ai/api/oauth/token
---
