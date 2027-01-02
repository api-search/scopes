---
api_specs:
- filename: skillrepo-dev-auth-api-openapi.yml
  format: yaml
  label: SkillRepo Auth API
  slug: skillrepo-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-auth-api-openapi.yml
- filename: skillrepo-dev-catalog-api-openapi.yml
  format: yaml
  label: SkillRepo Catalog API
  slug: skillrepo-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-catalog-api-openapi.yml
- filename: skillrepo-dev-content-api-openapi.yml
  format: yaml
  label: SkillRepo Content API
  slug: skillrepo-dev-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-content-api-openapi.yml
- filename: skillrepo-dev-library-api-openapi.yml
  format: yaml
  label: SkillRepo Library API
  slug: skillrepo-dev-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-library-api-openapi.yml
- filename: skillrepo-dev-skills-api-openapi.yml
  format: yaml
  label: SkillRepo Skills API
  slug: skillrepo-dev-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-skills-api-openapi.yml
- filename: skillrepo-dev-system-api-openapi.yml
  format: yaml
  label: SkillRepo System API
  slug: skillrepo-dev-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skillrepo-dev/openapi/skillrepo-dev-system-api-openapi.yml
authorization_urls: []
description: ''
docs: https://skillrepo.dev/docs/automation
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: SkillRepo Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares only http bearer schemes; scopes are documented in prose and OAuth metadata.
oauth_evidence: true
overview: 'SkillRepo publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the SkillRepo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SkillRepo
provider_slug: skillrepo-dev
schemes: []
scope_count: 2
scope_names:
- registry:read
- registry:write
scopes:
- description: Default access-key scope; reads (GET /api/v1/library etc.) and all MCP tools. The only scope issued to OAuth tokens (scopes_supported in authorization-server metadata).
  flows: []
  scope: registry:read
- description: Opt-in at key creation; required by REST writes (POST, DELETE) such as push, refs, versions, publish/unpublish and delete. A read-only key returns 403 insufficient_scope.
  flows: []
  scope: registry:write
slug: skillrepo-dev-scopes
source_filename: skillrepo-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource:\n- https://skillrepo.dev/docs/automation\n- https://skillrepo.dev/docs/mcp-reference\n- https://skillrepo.dev/.well-known/oauth-authorization-server\ndocs: https://skillrepo.dev/docs/automation\nscopes:\n- name: registry:read\n  description: Default access-key scope; reads (GET /api/v1/library etc.) and all MCP tools. The only scope issued to OAuth tokens (scopes_supported in authorization-server metadata).\n- name: registry:write\n  description: Opt-in at key creation; required by REST writes (POST, DELETE) such as push, refs, versions, publish/unpublish and delete. A read-only key returns 403 insufficient_scope.\nnote: The OpenAPI declares only http bearer schemes; scopes are documented in prose and OAuth metadata.\n"
source_yaml_url: https://artifacts.apis.io/skillrepo-dev/scopes/skillrepo-dev-scopes.yml
summary_line: 2 scopes
tags:
- Company
- AI Agents
- Agent Skills
- MCP
- Developer Tools
- Governance
- Registry
token_bound: false
token_urls: []
---
