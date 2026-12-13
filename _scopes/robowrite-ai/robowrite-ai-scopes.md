---
api_specs:
- filename: robowrite-ai-public-api-api-openapi.yml
  format: yaml
  label: RoboWrite Public API
  slug: robowrite-ai-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/robowrite-ai/openapi/robowrite-ai-public-api-api-openapi.yml
authorization_urls:
- https://clerk.robowrite.ai/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: RoboWrite Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'RoboWrite publishes 3 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the RoboWrite API on a user''s behalf.


  Tokens are issued from https://clerk.robowrite.ai/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: RoboWrite
provider_slug: robowrite-ai
schemes:
- flows:
  - authorizationUrl: https://clerk.robowrite.ai/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://clerk.robowrite.ai/oauth/token
  name: RoboWriteMultiOrgOAuth
  source: openapi/robowrite-ai-openapi.yml
scope_count: 3
scope_names:
- robowrite:content:all_orgs
- robowrite:organizations:read
- robowrite:publish:all_orgs
scopes:
- description: Read and manage content in every eligible workspace you belong to now or join later, subject to current access and allowances.
  flows:
  - authorizationCode
  scope: robowrite:content:all_orgs
- description: Read your current workspace memberships and access eligibility.
  flows:
  - authorizationCode
  scope: robowrite:organizations:read
- description: Publish in eligible workspaces, only with enabled publication and explicit review and approval.
  flows:
  - authorizationCode
  scope: robowrite:publish:all_orgs
slug: robowrite-ai-scopes
source_filename: robowrite-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/robowrite-ai-openapi.yml\nschemes:\n- name: RoboWriteMultiOrgOAuth\n  source: openapi/robowrite-ai-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://clerk.robowrite.ai/oauth/authorize\n    tokenUrl: https://clerk.robowrite.ai/oauth/token\nscopes:\n- scope: robowrite:content:all_orgs\n  description: Read and manage content in every eligible workspace you belong to now or join\n    later, subject to current access and allowances.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/robowrite-ai-openapi.yml\n- scope: robowrite:organizations:read\n  description: Read your current workspace memberships and access eligibility.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/robowrite-ai-openapi.yml\n- scope: robowrite:publish:all_orgs\n  description: Publish in eligible workspaces, only with enabled publication and explicit review\n    and approval.\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/robowrite-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/robowrite-ai/scopes/robowrite-ai-scopes.yml
summary_line: 3 scopes · authorizationCode
tags:
- SEO
- Content Planning
- AI Writing
- Software-as-a-Service
- Keyword Research
- Content Generation
- CMS Integration
token_bound: false
token_urls:
- https://clerk.robowrite.ai/oauth/token
---
