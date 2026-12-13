---
api_specs:
- filename: google-blogger-blogs-api-openapi.yml
  format: yaml
  label: Google Blogger Blogs API
  slug: google-blogger-blogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-blogs-api-openapi.yml
- filename: google-blogger-users-api-openapi.yml
  format: yaml
  label: Google Blogger Users API
  slug: google-blogger-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-users-api-openapi.yml
- filename: google-blogger-comments-api-openapi.yml
  format: yaml
  label: Google Blogger Comments API
  slug: google-blogger-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-comments-api-openapi.yml
- filename: google-blogger-pages-api-openapi.yml
  format: yaml
  label: Google Blogger Pages API
  slug: google-blogger-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-pages-api-openapi.yml
- filename: google-blogger-posts-api-openapi.yml
  format: yaml
  label: Google Blogger Posts API
  slug: google-blogger-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-posts-api-openapi.yml
- filename: google-blogger-blog-user-infos-api-openapi.yml
  format: yaml
  label: Google Blogger Blogger Blog User Infos API
  slug: google-blogger-blog-user-infos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-blog-user-infos-api-openapi.yml
- filename: google-blogger-page-views-api-openapi.yml
  format: yaml
  label: Google Blogger Blogger Page Views API
  slug: google-blogger-page-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-page-views-api-openapi.yml
- filename: google-blogger-post-user-infos-api-openapi.yml
  format: yaml
  label: Google Blogger Blogger Post User Infos API
  slug: google-blogger-post-user-infos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-blogger/openapi/google-blogger-post-user-infos-api-openapi.yml
authorization_urls:
- https://accounts.google.com/o/oauth2/auth
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Google Blogger Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Google Blogger publishes 2 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Google Blogger API on a user''s behalf.


  Tokens are issued from https://oauth2.googleapis.com/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Google Blogger
provider_slug: google-blogger
schemes:
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  source: openapi/blogger.yml
scope_count: 2
scope_names:
- https://www.googleapis.com/auth/blogger
- https://www.googleapis.com/auth/blogger.readonly
scopes:
- description: Manage your Blogger account
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/blogger
- description: View your Blogger account
  flows:
  - authorizationCode
  scope: https://www.googleapis.com/auth/blogger.readonly
slug: google-blogger-scopes
source_filename: google-blogger-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-07-11'\nmethod: derived\nsource: openapi/blogger.yml\nschemes:\n- name: oauth2\n  source: openapi/blogger.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\nscopes:\n- scope: https://www.googleapis.com/auth/blogger\n  description: Manage your Blogger account\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/blogger.yml\n- scope: https://www.googleapis.com/auth/blogger.readonly\n  description: View your Blogger account\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/blogger.yml\n"
source_yaml_url: https://artifacts.apis.io/google-blogger/scopes/google-blogger-scopes.yml
summary_line: 2 scopes · authorizationCode
tags:
- Blogging
- CMS
- Comments
- Google
- Pages
- Posts
- Publishing
token_bound: false
token_urls:
- https://oauth2.googleapis.com/token
---
