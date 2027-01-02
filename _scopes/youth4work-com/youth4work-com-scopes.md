---
api_specs:
- filename: youth4work-com-employer-api-openapi.yml
  format: yaml
  label: Youth4work Employer API
  slug: youth4work-com-employer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youth4work-com/openapi/youth4work-com-employer-api-openapi.yml
- filename: youth4work-com-public-api-openapi.yml
  format: yaml
  label: Youth4work Public API
  slug: youth4work-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youth4work-com/openapi/youth4work-com-public-api-openapi.yml
- filename: youth4work-com-seeker-api-openapi.yml
  format: yaml
  label: Youth4work Seeker API
  slug: youth4work-com-seeker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/youth4work-com/openapi/youth4work-com-seeker-api-openapi.yml
authorization_urls:
- https://mcp.youth4work.com/authorize
description: ''
docs: https://www.youth4work.com/auth.md
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: Youth4work Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Youth4work publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Youth4work API on a user''s behalf.


  Tokens are issued from https://mcp.youth4work.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Youth4work
provider_slug: youth4work-com
schemes:
- flows:
  - authorizationUrl: https://mcp.youth4work.com/authorize
    flow: authorizationCode
    tokenUrl: https://mcp.youth4work.com/oauth/token
  name: oauth2
  source: openapi/youth4work-com-agent-api-openapi.yml
scope_count: 2
scope_names:
- offline_access
- youth4work
scopes:
- description: Stay connected (refresh token); refresh tokens last up to 90 days or until disconnected.
  flows:
  - authorizationCode
  scope: offline_access
- description: 'Act on your Youth4work account (auth.md: "act on the account"); the only scope listed in the protected-resource metadata scopes_supported.'
  flows:
  - authorizationCode
  scope: youth4work
slug: youth4work-com-scopes
source_filename: youth4work-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/youth4work-com-agent-api-openapi.yml\n- https://www.youth4work.com/auth.md\n- https://mcp.youth4work.com/.well-known/oauth-protected-resource\nschemes:\n- name: oauth2\n  source: openapi/youth4work-com-agent-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.youth4work.com/authorize\n    tokenUrl: https://mcp.youth4work.com/oauth/token\nscopes:\n- scope: offline_access\n  description: Stay connected (refresh token); refresh tokens last up to 90 days or\n    until disconnected.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/youth4work-com-agent-api-openapi.yml\n- scope: youth4work\n  description: 'Act on your Youth4work account (auth.md: \"act on the account\"); the\n    only scope listed in the protected-resource metadata scopes_supported.'\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/youth4work-com-agent-api-openapi.yml\ndocs: https://www.youth4work.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/youth4work-com/scopes/youth4work-com-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Company
- Careers
- Job
- Recruiting
- Skills Assessment
- Talent
- Education
- India
- MCP
- AI Agents
token_bound: false
token_urls:
- https://mcp.youth4work.com/oauth/token
---
