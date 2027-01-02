---
api_specs:
- filename: taskade-com-agent-api-openapi.yml
  format: yaml
  label: Taskade Agent API
  slug: taskade-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-agent-api-openapi.yml
- filename: taskade-com-bundle-api-openapi.yml
  format: yaml
  label: Taskade Bundle API
  slug: taskade-com-bundle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-bundle-api-openapi.yml
- filename: taskade-com-folder-api-openapi.yml
  format: yaml
  label: Taskade Folder API
  slug: taskade-com-folder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-folder-api-openapi.yml
- filename: taskade-com-me-api-openapi.yml
  format: yaml
  label: Taskade Me API
  slug: taskade-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-me-api-openapi.yml
- filename: taskade-com-media-api-openapi.yml
  format: yaml
  label: Taskade Media API
  slug: taskade-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-media-api-openapi.yml
- filename: taskade-com-project-api-openapi.yml
  format: yaml
  label: Taskade Project API
  slug: taskade-com-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-project-api-openapi.yml
- filename: taskade-com-task-api-openapi.yml
  format: yaml
  label: Taskade Task API
  slug: taskade-com-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-task-api-openapi.yml
- filename: taskade-com-workspace-api-openapi.yml
  format: yaml
  label: Taskade Workspace API
  slug: taskade-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-workspace-api-openapi.yml
- filename: taskade-com-action-api-openapi.yml
  format: yaml
  label: Taskade Action API (v2, Beta)
  slug: taskade-com-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taskade-com/openapi/taskade-com-action-api-openapi.yml
authorization_urls:
- https://www.taskade.com/oauth2/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: none
name: Taskade Scopes
name_suffix: OAuth Scopes
note: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement references one.
oauth_evidence: true
overview: 'Taskade uses OAuth 2.0 but publishes no discrete scopes — access is governed by the grant itself (e.g. client-credentials or role-based authorization) rather than per-scope consent.


  Tokens are issued from https://www.taskade.com/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Taskade
provider_slug: taskade-com
schemes:
- flows:
  - authorizationUrl: https://www.taskade.com/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://www.taskade.com/oauth2/token
  name: oAuthAuthorizationCode
  source: openapi/taskade-com-openapi.json
scope_count: 0
scope_names: []
scopes: []
slug: taskade-com-scopes
source_filename: taskade-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: none\nsource: openapi/taskade-com-openapi.json\nschemes:\n- name: oAuthAuthorizationCode\n  source: openapi/taskade-com-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.taskade.com/oauth2/authorize\n    tokenUrl: https://www.taskade.com/oauth2/token\nscopes: []\nnote: The OAuth2 security scheme(s) in the OpenAPI declare no scopes, and no security requirement\n  references one.\n"
source_yaml_url: https://artifacts.apis.io/taskade-com/scopes/taskade-com-scopes.yml
summary_line: OAuth 2.0 · no documented scopes
tags:
- Collaboration
- Artificial Intelligence
- Productivity
- Remote Work
- Low-Code
token_bound: false
token_urls:
- https://www.taskade.com/oauth2/token
---
