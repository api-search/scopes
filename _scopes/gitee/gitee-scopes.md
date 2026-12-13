---
api_specs:
- filename: gitee-enterprises-api-openapi.yml
  format: yaml
  label: Gitee Enterprises API
  slug: gitee-enterprises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-enterprises-api-openapi.yml
- filename: gitee-gists-api-openapi.yml
  format: yaml
  label: Gitee Gists API
  slug: gitee-gists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-gists-api-openapi.yml
- filename: gitee-issues-api-openapi.yml
  format: yaml
  label: Gitee Issues API
  slug: gitee-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-issues-api-openapi.yml
- filename: gitee-organizations-api-openapi.yml
  format: yaml
  label: Gitee Organizations API
  slug: gitee-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-organizations-api-openapi.yml
- filename: gitee-pull-requests-api-openapi.yml
  format: yaml
  label: Gitee Pull Requests API
  slug: gitee-pull-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-pull-requests-api-openapi.yml
- filename: gitee-repositories-api-openapi.yml
  format: yaml
  label: Gitee Repositories API
  slug: gitee-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-repositories-api-openapi.yml
- filename: gitee-search-api-openapi.yml
  format: yaml
  label: Gitee Search API
  slug: gitee-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-search-api-openapi.yml
- filename: gitee-users-api-openapi.yml
  format: yaml
  label: Gitee Users API
  slug: gitee-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-users-api-openapi.yml
- filename: gitee-webhooks-api-openapi.yml
  format: yaml
  label: Gitee Webhooks API
  slug: gitee-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitee/openapi/gitee-webhooks-api-openapi.yml
authorization_urls:
- https://gitee.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Gitee Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Gitee publishes 11 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Gitee API on a user''s behalf.


  Tokens are issued from https://gitee.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Gitee
provider_slug: gitee
schemes:
- description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for a token at https://gitee.com/oauth/token.
  flows:
  - authorizationUrl: https://gitee.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://gitee.com/oauth/token
  name: oauth2
  source: openapi/gitee-enterprises-api-openapi.yml
- description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for a token at https://gitee.com/oauth/token.
  flows:
  - authorizationUrl: https://gitee.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://gitee.com/oauth/token
  name: oauth2
  source: openapi/gitee-gists-api-openapi.yml
- description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for a token at https://gitee.com/oauth/token.
  flows:
  - authorizationUrl: https://gitee.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://gitee.com/oauth/token
  name: oauth2
  source: openapi/gitee-issues-api-openapi.yml
- description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for a token at https://gitee.com/oauth/token.
  flows:
  - authorizationUrl: https://gitee.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://gitee.com/oauth/token
  name: oauth2
  source: openapi/gitee-organizations-api-openapi.yml
- description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for a token at https://gitee.com/oauth/token.
  flows:
  - authorizationUrl: https://gitee.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://gitee.com/oauth/token
  name: oauth2
  source: openapi/gitee-pull-requests-api-openapi.yml
- description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for a token at https://gitee.com/oauth/token.
  flows:
  - authorizationUrl: https://gitee.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://gitee.com/oauth/token
  name: oauth2
  source: openapi/gitee-repositories-api-openapi.yml
- description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for a token at https://gitee.com/oauth/token.
  flows:
  - authorizationUrl: https://gitee.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://gitee.com/oauth/token
  name: oauth2
  source: openapi/gitee-search-api-openapi.yml
- description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for a token at https://gitee.com/oauth/token.
  flows:
  - authorizationUrl: https://gitee.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://gitee.com/oauth/token
  name: oauth2
  source: openapi/gitee-users-api-openapi.yml
- description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for a token at https://gitee.com/oauth/token.
  flows:
  - authorizationUrl: https://gitee.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://gitee.com/oauth/token
  name: oauth2
  source: openapi/gitee-webhooks-api-openapi.yml
scope_count: 11
scope_names:
- emails
- enterprises
- gists
- groups
- hook
- issues
- keys
- notes
- projects
- pull_requests
- user_info
scopes:
- description: Read the user's email addresses.
  flows:
  - authorizationCode
  scope: emails
- description: Read and manage enterprises.
  flows:
  - authorizationCode
  scope: enterprises
- description: Read and manage gists.
  flows:
  - authorizationCode
  scope: gists
- description: Read and manage organizations.
  flows:
  - authorizationCode
  scope: groups
- description: Read and manage webhooks.
  flows:
  - authorizationCode
  scope: hook
- description: Read and manage issues.
  flows:
  - authorizationCode
  scope: issues
- description: Read and manage SSH keys.
  flows:
  - authorizationCode
  scope: keys
- description: Read and manage comments.
  flows:
  - authorizationCode
  scope: notes
- description: Read and manage repositories.
  flows:
  - authorizationCode
  scope: projects
- description: Read and manage pull requests.
  flows:
  - authorizationCode
  scope: pull_requests
- description: Read the user's profile.
  flows:
  - authorizationCode
  scope: user_info
slug: gitee-scopes
source_filename: gitee-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: derived\nsource: openapi/gitee-enterprises-api-openapi.yml, openapi/gitee-gists-api-openapi.yml, openapi/gitee-issues-api-openapi.yml,\n  openapi/gitee-organizations-api-openapi.yml, openapi/gitee-pull-requests-api-openapi.yml,\n  openapi/gitee-repositories-api-openapi.yml, openapi/gitee-search-api-openapi.yml, openapi/gitee-users-api-openapi.yml,\n  openapi/gitee-webhooks-api-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/gitee-enterprises-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://gitee.com/oauth/authorize\n    tokenUrl: https://gitee.com/oauth/token\n  description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for\n    a token at https://gitee.com/oauth/token.\n- name: oauth2\n  source: openapi/gitee-gists-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://gitee.com/oauth/authorize\n    tokenUrl: https://gitee.com/oauth/token\n\
  \  description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for\n    a token at https://gitee.com/oauth/token.\n- name: oauth2\n  source: openapi/gitee-issues-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://gitee.com/oauth/authorize\n    tokenUrl: https://gitee.com/oauth/token\n  description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for\n    a token at https://gitee.com/oauth/token.\n- name: oauth2\n  source: openapi/gitee-organizations-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://gitee.com/oauth/authorize\n    tokenUrl: https://gitee.com/oauth/token\n  description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for\n    a token at https://gitee.com/oauth/token.\n- name: oauth2\n  source: openapi/gitee-pull-requests-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://gitee.com/oauth/authorize\n\
  \    tokenUrl: https://gitee.com/oauth/token\n  description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for\n    a token at https://gitee.com/oauth/token.\n- name: oauth2\n  source: openapi/gitee-repositories-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://gitee.com/oauth/authorize\n    tokenUrl: https://gitee.com/oauth/token\n  description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for\n    a token at https://gitee.com/oauth/token.\n- name: oauth2\n  source: openapi/gitee-search-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://gitee.com/oauth/authorize\n    tokenUrl: https://gitee.com/oauth/token\n  description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for\n    a token at https://gitee.com/oauth/token.\n- name: oauth2\n  source: openapi/gitee-users-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl:\
  \ https://gitee.com/oauth/authorize\n    tokenUrl: https://gitee.com/oauth/token\n  description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for\n    a token at https://gitee.com/oauth/token.\n- name: oauth2\n  source: openapi/gitee-webhooks-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://gitee.com/oauth/authorize\n    tokenUrl: https://gitee.com/oauth/token\n  description: Gitee OAuth2. Authorize at https://gitee.com/oauth/authorize and exchange for\n    a token at https://gitee.com/oauth/token.\nscopes:\n- scope: emails\n  description: Read the user's email addresses.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitee-enterprises-api-openapi.yml\n  - openapi/gitee-gists-api-openapi.yml\n  - openapi/gitee-issues-api-openapi.yml\n  - openapi/gitee-organizations-api-openapi.yml\n  - openapi/gitee-pull-requests-api-openapi.yml\n  - openapi/gitee-repositories-api-openapi.yml\n  - openapi/gitee-search-api-openapi.yml\n\
  \  - openapi/gitee-users-api-openapi.yml\n  - openapi/gitee-webhooks-api-openapi.yml\n- scope: enterprises\n  description: Read and manage enterprises.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitee-enterprises-api-openapi.yml\n  - openapi/gitee-gists-api-openapi.yml\n  - openapi/gitee-issues-api-openapi.yml\n  - openapi/gitee-organizations-api-openapi.yml\n  - openapi/gitee-pull-requests-api-openapi.yml\n  - openapi/gitee-repositories-api-openapi.yml\n  - openapi/gitee-search-api-openapi.yml\n  - openapi/gitee-users-api-openapi.yml\n  - openapi/gitee-webhooks-api-openapi.yml\n- scope: gists\n  description: Read and manage gists.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitee-enterprises-api-openapi.yml\n  - openapi/gitee-gists-api-openapi.yml\n  - openapi/gitee-issues-api-openapi.yml\n  - openapi/gitee-organizations-api-openapi.yml\n  - openapi/gitee-pull-requests-api-openapi.yml\n  - openapi/gitee-repositories-api-openapi.yml\n  - openapi/gitee-search-api-openapi.yml\n\
  \  - openapi/gitee-users-api-openapi.yml\n  - openapi/gitee-webhooks-api-openapi.yml\n- scope: groups\n  description: Read and manage organizations.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitee-enterprises-api-openapi.yml\n  - openapi/gitee-gists-api-openapi.yml\n  - openapi/gitee-issues-api-openapi.yml\n  - openapi/gitee-organizations-api-openapi.yml\n  - openapi/gitee-pull-requests-api-openapi.yml\n  - openapi/gitee-repositories-api-openapi.yml\n  - openapi/gitee-search-api-openapi.yml\n  - openapi/gitee-users-api-openapi.yml\n  - openapi/gitee-webhooks-api-openapi.yml\n- scope: hook\n  description: Read and manage webhooks.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitee-enterprises-api-openapi.yml\n  - openapi/gitee-gists-api-openapi.yml\n  - openapi/gitee-issues-api-openapi.yml\n  - openapi/gitee-organizations-api-openapi.yml\n  - openapi/gitee-pull-requests-api-openapi.yml\n  - openapi/gitee-repositories-api-openapi.yml\n  - openapi/gitee-search-api-openapi.yml\n\
  \  - openapi/gitee-users-api-openapi.yml\n  - openapi/gitee-webhooks-api-openapi.yml\n- scope: issues\n  description: Read and manage issues.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitee-enterprises-api-openapi.yml\n  - openapi/gitee-gists-api-openapi.yml\n  - openapi/gitee-issues-api-openapi.yml\n  - openapi/gitee-organizations-api-openapi.yml\n  - openapi/gitee-pull-requests-api-openapi.yml\n  - openapi/gitee-repositories-api-openapi.yml\n  - openapi/gitee-search-api-openapi.yml\n  - openapi/gitee-users-api-openapi.yml\n  - openapi/gitee-webhooks-api-openapi.yml\n- scope: keys\n  description: Read and manage SSH keys.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitee-enterprises-api-openapi.yml\n  - openapi/gitee-gists-api-openapi.yml\n  - openapi/gitee-issues-api-openapi.yml\n  - openapi/gitee-organizations-api-openapi.yml\n  - openapi/gitee-pull-requests-api-openapi.yml\n  - openapi/gitee-repositories-api-openapi.yml\n  - openapi/gitee-search-api-openapi.yml\n\
  \  - openapi/gitee-users-api-openapi.yml\n  - openapi/gitee-webhooks-api-openapi.yml\n- scope: notes\n  description: Read and manage comments.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitee-enterprises-api-openapi.yml\n  - openapi/gitee-gists-api-openapi.yml\n  - openapi/gitee-issues-api-openapi.yml\n  - openapi/gitee-organizations-api-openapi.yml\n  - openapi/gitee-pull-requests-api-openapi.yml\n  - openapi/gitee-repositories-api-openapi.yml\n  - openapi/gitee-search-api-openapi.yml\n  - openapi/gitee-users-api-openapi.yml\n  - openapi/gitee-webhooks-api-openapi.yml\n- scope: projects\n  description: Read and manage repositories.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitee-enterprises-api-openapi.yml\n  - openapi/gitee-gists-api-openapi.yml\n  - openapi/gitee-issues-api-openapi.yml\n  - openapi/gitee-organizations-api-openapi.yml\n  - openapi/gitee-pull-requests-api-openapi.yml\n  - openapi/gitee-repositories-api-openapi.yml\n  - openapi/gitee-search-api-openapi.yml\n\
  \  - openapi/gitee-users-api-openapi.yml\n  - openapi/gitee-webhooks-api-openapi.yml\n- scope: pull_requests\n  description: Read and manage pull requests.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitee-enterprises-api-openapi.yml\n  - openapi/gitee-gists-api-openapi.yml\n  - openapi/gitee-issues-api-openapi.yml\n  - openapi/gitee-organizations-api-openapi.yml\n  - openapi/gitee-pull-requests-api-openapi.yml\n  - openapi/gitee-repositories-api-openapi.yml\n  - openapi/gitee-search-api-openapi.yml\n  - openapi/gitee-users-api-openapi.yml\n  - openapi/gitee-webhooks-api-openapi.yml\n- scope: user_info\n  description: Read the user's profile.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitee-enterprises-api-openapi.yml\n  - openapi/gitee-gists-api-openapi.yml\n  - openapi/gitee-issues-api-openapi.yml\n  - openapi/gitee-organizations-api-openapi.yml\n  - openapi/gitee-pull-requests-api-openapi.yml\n  - openapi/gitee-repositories-api-openapi.yml\n  - openapi/gitee-search-api-openapi.yml\n\
  \  - openapi/gitee-users-api-openapi.yml\n  - openapi/gitee-webhooks-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/gitee/scopes/gitee-scopes.yml
summary_line: 11 scopes · authorizationCode
tags:
- Code Hosting
- Version Control
- Git Hosting
- Repositories
- Pull Requests
- Issue Tracking
- DevOps
- Open Source
- China
token_bound: false
token_urls:
- https://gitee.com/oauth/token
---
