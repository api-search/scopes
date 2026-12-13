---
api_specs:
- filename: gitea-admin-api-openapi.yml
  format: yaml
  label: Gitea Admin API
  slug: gitea-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-admin-api-openapi.yml
- filename: gitea-issue-api-openapi.yml
  format: yaml
  label: Gitea Issue API
  slug: gitea-issue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-issue-api-openapi.yml
- filename: gitea-miscellaneous-api-openapi.yml
  format: yaml
  label: Gitea Miscellaneous API
  slug: gitea-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-miscellaneous-api-openapi.yml
- filename: gitea-notification-api-openapi.yml
  format: yaml
  label: Gitea Notification API
  slug: gitea-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-notification-api-openapi.yml
- filename: gitea-organization-api-openapi.yml
  format: yaml
  label: Gitea Organization API
  slug: gitea-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-organization-api-openapi.yml
- filename: gitea-package-api-openapi.yml
  format: yaml
  label: Gitea Package API
  slug: gitea-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-package-api-openapi.yml
- filename: gitea-repository-api-openapi.yml
  format: yaml
  label: Gitea Repository API
  slug: gitea-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-repository-api-openapi.yml
- filename: gitea-settings-api-openapi.yml
  format: yaml
  label: Gitea Settings API
  slug: gitea-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-settings-api-openapi.yml
- filename: gitea-user-api-openapi.yml
  format: yaml
  label: Gitea User API
  slug: gitea-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-user-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.gitea.com/development/oauth2-provider
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Gitea Scopes
name_suffix: OAuth Scopes
note: Gitea exposes two distinct scope systems. (1) OAuth2 / OpenID Connect provider scopes returned in the live openid-configuration. (2) Personal Access Token (PAT) permission scopes, formatted <read|write>:<category>, plus a special `all` scope. The Swagger 2.0 spec declares only apiKey/basic securityDefinitions (no oauth2 flow object), so these scopes are documented rather than derivable from the spec.
oauth_evidence: true
overview: 'Gitea publishes 23 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Gitea API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Gitea
provider_slug: gitea
schemes:
- authorizationUrl: https://gitea.com/login/oauth/authorize
  grantTypes:
  - authorization_code
  - refresh_token
  introspectionUrl: https://gitea.com/login/oauth/introspect
  issuer: https://gitea.com
  jwksUri: https://gitea.com/login/oauth/keys
  name: OpenIDConnect
  pkce:
  - plain
  - S256
  source: well-known/gitea-openid-configuration.json
  tokenUrl: https://gitea.com/login/oauth/access_token
  type: openIdConnect
  userinfoUrl: https://gitea.com/login/oauth/userinfo
scope_count: 23
scope_names:
- openid
- profile
- email
- groups
- read:activitypub
- write:activitypub
- read:admin
- write:admin
- read:issue
- write:issue
- read:misc
- write:misc
- read:notification
- write:notification
- read:organization
- write:organization
- read:package
- write:package
- read:repository
- write:repository
- read:user
- write:user
- all
scopes:
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: groups
- description: ''
  flows: []
  scope: read:activitypub
- description: ''
  flows: []
  scope: write:activitypub
- description: ''
  flows: []
  scope: read:admin
- description: ''
  flows: []
  scope: write:admin
- description: ''
  flows: []
  scope: read:issue
- description: ''
  flows: []
  scope: write:issue
- description: ''
  flows: []
  scope: read:misc
- description: ''
  flows: []
  scope: write:misc
- description: ''
  flows: []
  scope: read:notification
- description: ''
  flows: []
  scope: write:notification
- description: ''
  flows: []
  scope: read:organization
- description: ''
  flows: []
  scope: write:organization
- description: ''
  flows: []
  scope: read:package
- description: ''
  flows: []
  scope: write:package
- description: ''
  flows: []
  scope: read:repository
- description: ''
  flows: []
  scope: write:repository
- description: ''
  flows: []
  scope: read:user
- description: ''
  flows: []
  scope: write:user
- description: ''
  flows: []
  scope: all
slug: gitea-scopes
source_filename: gitea-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-06-20'\nmethod: searched\nsource: well-known/gitea-openid-configuration.json\ndocs: https://docs.gitea.com/development/oauth2-provider\nnote: >-\n  Gitea exposes two distinct scope systems. (1) OAuth2 / OpenID Connect provider\n  scopes returned in the live openid-configuration. (2) Personal Access Token\n  (PAT) permission scopes, formatted <read|write>:<category>, plus a special\n  `all` scope. The Swagger 2.0 spec declares only apiKey/basic securityDefinitions\n  (no oauth2 flow object), so these scopes are documented rather than derivable\n  from the spec.\nscopes:\n  - openid\n  - profile\n  - email\n  - groups\n  - read:activitypub\n  - write:activitypub\n  - read:admin\n  - write:admin\n  - read:issue\n  - write:issue\n  - read:misc\n  - write:misc\n  - read:notification\n  - write:notification\n  - read:organization\n  - write:organization\n  - read:package\n  - write:package\n  - read:repository\n  - write:repository\n  - read:user\n  - write:user\n\
  \  - all\nschemes:\n  - name: OpenIDConnect\n    type: openIdConnect\n    issuer: https://gitea.com\n    authorizationUrl: https://gitea.com/login/oauth/authorize\n    tokenUrl: https://gitea.com/login/oauth/access_token\n    userinfoUrl: https://gitea.com/login/oauth/userinfo\n    introspectionUrl: https://gitea.com/login/oauth/introspect\n    jwksUri: https://gitea.com/login/oauth/keys\n    grantTypes: [authorization_code, refresh_token]\n    pkce: [plain, S256]\n    source: well-known/gitea-openid-configuration.json\noidc_scopes:\n  - scope: openid\n    description: OpenID Connect authentication; issue an ID token.\n  - scope: profile\n    description: Access to the user's profile claims (name, preferred_username, picture, website, locale).\n  - scope: email\n    description: Access to the user's email and email_verified claims.\n  - scope: groups\n    description: Access to the user's group membership claim.\npat_scope_categories:\n  note: >-\n    Each category is grantable at read\
  \ or write level, e.g. read:repository,\n    write:issue. The `all` scope grants read+write across every category.\n  levels: [read, write]\n  categories:\n    - activitypub\n    - admin\n    - issue\n    - misc\n    - notification\n    - organization\n    - package\n    - repository\n    - user\n  special:\n    - scope: all\n      description: Grants both read and write permission across all categories.\n"
source_yaml_url: https://artifacts.apis.io/gitea/scopes/gitea-scopes.yml
summary_line: 23 scopes
tags:
- Gitea
- Version Control
- DevOps
- CI/CD
- Code Hosting
- Open Source
- Self-Hosted
- Package Registry
- Issue Tracking
- Pull Requests
token_bound: false
token_urls: []
---
