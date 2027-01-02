---
api_specs:
- filename: skillsboard-sh-check-api-openapi.yml
  format: yaml
  label: Skills Board Check API
  slug: skillsboard-sh-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-check-api-openapi.yml
- filename: skillsboard-sh-health-api-openapi.yml
  format: yaml
  label: Skills Board Health API
  slug: skillsboard-sh-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-health-api-openapi.yml
- filename: skillsboard-sh-mcp-api-openapi.yml
  format: yaml
  label: Skills Board MCP API
  slug: skillsboard-sh-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-mcp-api-openapi.yml
- filename: skillsboard-sh-server-json-api-openapi.yml
  format: yaml
  label: Skills Board Server.json API
  slug: skillsboard-sh-server-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-server-json-api-openapi.yml
- filename: skillsboard-sh-well-known-api-openapi.yml
  format: yaml
  label: Skills Board .well Known API
  slug: skillsboard-sh-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillsboard-sh/openapi/skillsboard-sh-well-known-api-openapi.yml
authorization_urls:
- https://www.skillsboard.sh/api/auth/oauth2/authorize
description: ''
docs: https://www.skillsboard.sh/auth.md
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Skills Board Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Skills Board publishes 6 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Skills Board API on a user''s behalf.


  Tokens are issued from https://www.skillsboard.sh/api/auth/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Skills Board
provider_slug: skillsboard-sh
schemes:
- description: User-delegated access. Register with RFC 7591 dynamic client registration, then run authorization code + PKCE. See https://www.skillsboard.sh/auth.md.
  flows:
  - authorizationUrl: https://www.skillsboard.sh/api/auth/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://www.skillsboard.sh/api/auth/oauth2/token
  name: oauth2
  source: openapi/skillsboard-sh-openapi.yml
scope_count: 6
scope_names:
- email
- offline_access
- openid
- profile
- skills:read
- skills:write
scopes:
- description: View your email address
  flows:
  - authorizationCode
  scope: email
- description: Keep access after you close the client
  flows:
  - authorizationCode
  scope: offline_access
- description: Confirm your Skills Board identity
  flows:
  - authorizationCode
  scope: openid
- description: View your name and basic profile
  flows:
  - authorizationCode
  scope: profile
- description: View and search saved skills, collections, public skills, and install commands
  flows:
  - authorizationCode
  scope: skills:read
- description: Save new skills and organize collections in your team libraries
  flows:
  - authorizationCode
  scope: skills:write
slug: skillsboard-sh-scopes
source_filename: skillsboard-sh-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://www.skillsboard.sh/developers\nschemes:\n- name: oauth2\n  source: openapi/skillsboard-sh-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.skillsboard.sh/api/auth/oauth2/authorize\n    tokenUrl: https://www.skillsboard.sh/api/auth/oauth2/token\n  description: User-delegated access. Register with RFC 7591 dynamic client registration, then run authorization code + PKCE. See https://www.skillsboard.sh/auth.md.\nscopes:\n- scope: email\n  description: View your email address\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/skillsboard-sh-openapi.yml\n  - https://www.skillsboard.sh/developers\n- scope: offline_access\n  description: Keep access after you close the client\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/skillsboard-sh-openapi.yml\n  - https://www.skillsboard.sh/developers\n  docs_note: 'auth.md: Receive a refresh token'\n- scope: openid\n  description:\
  \ Confirm your Skills Board identity\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/skillsboard-sh-openapi.yml\n  - https://www.skillsboard.sh/developers\n- scope: profile\n  description: View your name and basic profile\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/skillsboard-sh-openapi.yml\n  - https://www.skillsboard.sh/developers\n- scope: skills:read\n  description: View and search saved skills, collections, public skills, and install commands\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/skillsboard-sh-openapi.yml\n  - https://www.skillsboard.sh/developers\n  docs_note: 'auth.md: Required by every MCP tool: list and search team skills and collections, get install commands, discover public and repository skills. Without skills:read the MCP endpoint answers\n    403.'\n- scope: skills:write\n  description: Save new skills and organize collections in your team libraries\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/skillsboard-sh-openapi.yml\n\
  \  - https://www.skillsboard.sh/developers\n  docs_note: 'auth.md: Save new skills, create collections, add or remove skills from a collection. Required by add_skill, create_collection, add_skill_to_collection, remove_skill_from_collection.'\ndocs: https://www.skillsboard.sh/auth.md\n"
source_yaml_url: https://artifacts.apis.io/skillsboard-sh/scopes/skillsboard-sh-scopes.yml
summary_line: 6 scopes · authorizationCode
tags:
- Company
- AI Agents
- Agent Skills
- MCP
- Skills Registry
- Open Source
- Developer Tools
token_bound: false
token_urls:
- https://www.skillsboard.sh/api/auth/oauth2/token
---
