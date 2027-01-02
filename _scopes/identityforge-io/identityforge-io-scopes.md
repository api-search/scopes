---
api_specs:
- filename: identityforge-io-auth-api-openapi.yml
  format: yaml
  label: Identity Forge Auth API
  slug: identityforge-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-auth-api-openapi.yml
- filename: identityforge-io-brand-projects-api-openapi.yml
  format: yaml
  label: Identity Forge Brand Projects API
  slug: identityforge-io-brand-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-brand-projects-api-openapi.yml
- filename: identityforge-io-collections-api-openapi.yml
  format: yaml
  label: Identity Forge Collections API
  slug: identityforge-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-collections-api-openapi.yml
- filename: identityforge-io-design-kits-api-openapi.yml
  format: yaml
  label: Identity Forge Design Kits API
  slug: identityforge-io-design-kits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-design-kits-api-openapi.yml
- filename: identityforge-io-discovery-api-openapi.yml
  format: yaml
  label: Identity Forge Discovery API
  slug: identityforge-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-discovery-api-openapi.yml
- filename: identityforge-io-naming-api-openapi.yml
  format: yaml
  label: Identity Forge Naming API
  slug: identityforge-io-naming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-naming-api-openapi.yml
- filename: identityforge-io-versioning-api-openapi.yml
  format: yaml
  label: Identity Forge Versioning API
  slug: identityforge-io-versioning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/identityforge-io/openapi/identityforge-io-versioning-api-openapi.yml
authorization_urls: []
description: ''
docs: https://identityforge.io/api/v1/llms.txt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Identity Forge Scopes
name_suffix: OAuth Scopes
note: Scopes are carried by Bearer API keys (ifk_); the CLI login is a browser PKCE loopback flow. The OpenAPI contract declares only an http bearer scheme.
oauth_evidence: true
overview: 'Identity Forge publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Identity Forge API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Identity Forge
provider_slug: identityforge-io
schemes: []
scope_count: 4
scope_names:
- kits:read
- kits:write
- naming:read
- naming:write
scopes:
- description: design systems, exports, collection payloads, owned brand projects, mockup jobs, and the client comments left on a share
  flows: []
  scope: kits:read
- description: creating, remixing and editing kits, building shareable brand projects, and generating their credit-spending mockups
  flows: []
  scope: kits:write
- description: owned naming boards plus domain, DNS, and SERP research
  flows: []
  scope: naming:read
- description: project creation, generation, and candidate-board changes
  flows: []
  scope: naming:write
slug: identityforge-io-scopes
source_filename: identityforge-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://identityforge.io/api/v1 (auth.scopes)\ndocs: https://identityforge.io/api/v1/llms.txt\nnote: Scopes are carried by Bearer API keys (ifk_); the CLI login is a browser PKCE loopback flow. The OpenAPI contract declares only an http bearer scheme.\nscopes:\n- name: kits:read\n  description: design systems, exports, collection payloads, owned brand projects, mockup jobs, and the client comments left on a share\n- name: kits:write\n  description: creating, remixing and editing kits, building shareable brand projects, and generating their credit-spending mockups\n- name: naming:read\n  description: owned naming boards plus domain, DNS, and SERP research\n- name: naming:write\n  description: project creation, generation, and candidate-board changes\n"
source_yaml_url: https://artifacts.apis.io/identityforge-io/scopes/identityforge-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Design Systems
- Design Tokens
- Branding
- AI Agents
- MCP
- Developer Tools
- Domain Names
token_bound: false
token_urls: []
---
