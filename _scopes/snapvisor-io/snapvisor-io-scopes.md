---
api_specs:
- filename: snapvisor-io-analytics-api-openapi.yml
  format: yaml
  label: Snapvisor Analytics API
  slug: snapvisor-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-analytics-api-openapi.yml
- filename: snapvisor-io-authentication-api-openapi.yml
  format: yaml
  label: Snapvisor Authentication API
  slug: snapvisor-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-authentication-api-openapi.yml
- filename: snapvisor-io-automations-api-openapi.yml
  format: yaml
  label: Snapvisor Automations API
  slug: snapvisor-io-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-automations-api-openapi.yml
- filename: snapvisor-io-billing-api-openapi.yml
  format: yaml
  label: Snapvisor Billing API
  slug: snapvisor-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-billing-api-openapi.yml
- filename: snapvisor-io-builds-api-openapi.yml
  format: yaml
  label: Snapvisor Builds API
  slug: snapvisor-io-builds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-builds-api-openapi.yml
- filename: snapvisor-io-comments-api-openapi.yml
  format: yaml
  label: Snapvisor Comments API
  slug: snapvisor-io-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-comments-api-openapi.yml
- filename: snapvisor-io-deployments-api-openapi.yml
  format: yaml
  label: Snapvisor Deployments API
  slug: snapvisor-io-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-deployments-api-openapi.yml
- filename: snapvisor-io-free-tools-api-openapi.yml
  format: yaml
  label: Snapvisor Free tools API
  slug: snapvisor-io-free-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-free-tools-api-openapi.yml
- filename: snapvisor-io-integrations-api-openapi.yml
  format: yaml
  label: Snapvisor Integrations API
  slug: snapvisor-io-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-integrations-api-openapi.yml
- filename: snapvisor-io-media-api-openapi.yml
  format: yaml
  label: Snapvisor Media API
  slug: snapvisor-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-media-api-openapi.yml
- filename: snapvisor-io-members-api-openapi.yml
  format: yaml
  label: Snapvisor Members API
  slug: snapvisor-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-members-api-openapi.yml
- filename: snapvisor-io-projects-api-openapi.yml
  format: yaml
  label: Snapvisor Projects API
  slug: snapvisor-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-projects-api-openapi.yml
- filename: snapvisor-io-repos-api-openapi.yml
  format: yaml
  label: Snapvisor Repos API
  slug: snapvisor-io-repos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-repos-api-openapi.yml
- filename: snapvisor-io-reviews-api-openapi.yml
  format: yaml
  label: Snapvisor Reviews API
  slug: snapvisor-io-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-reviews-api-openapi.yml
- filename: snapvisor-io-support-api-openapi.yml
  format: yaml
  label: Snapvisor Support API
  slug: snapvisor-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-support-api-openapi.yml
- filename: snapvisor-io-teams-api-openapi.yml
  format: yaml
  label: Snapvisor Teams API
  slug: snapvisor-io-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-teams-api-openapi.yml
- filename: snapvisor-io-tests-api-openapi.yml
  format: yaml
  label: Snapvisor Tests API
  slug: snapvisor-io-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-tests-api-openapi.yml
- filename: snapvisor-io-users-api-openapi.yml
  format: yaml
  label: Snapvisor Users API
  slug: snapvisor-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapvisor-io/openapi/snapvisor-io-users-api-openapi.yml
authorization_urls:
- https://app.snapvisor.io/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Snapvisor Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Snapvisor publishes 16 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Snapvisor API on a user''s behalf.


  Tokens are issued from https://app.snapvisor.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Snapvisor
provider_slug: snapvisor-io
schemes:
- description: 'Authenticate as a **user** via an OAuth 2.1 access token obtained

    through the authorization-code (+ PKCE) flow. Used by the CLI and by

    MCP clients/agents. The token acts on behalf of the authorizing user,

    limited to the granted scopes and organizations.'
  flows:
  - authorizationUrl: https://app.snapvisor.io/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://app.snapvisor.io/oauth/token
  name: oauth2
  source: openapi/snapvisor-io-openapi.yml
scope_count: 16
scope_names:
- account:admin
- account:manage
- billing:manage
- builds:write
- comments:read
- comments:write
- connections:manage
- data:delete
- keys:manage
- media:read
- media:write
- profile
- projects:read
- projects:write
- reviews:write
- support:write
scopes:
- description: Manage organization settings and members.
  flows:
  - authorizationCode
  scope: account:admin
- description: Edit your profile, emails, notification preferences, sessions and passkeys, export your data, and delete your account.
  flows:
  - authorizationCode
  scope: account:manage
- description: Start a checkout, open the billing portal, cancel, resume or refund a team subscription, and set spend limits.
  flows:
  - authorizationCode
  scope: billing:manage
- description: Create and upload builds and screenshots.
  flows:
  - authorizationCode
  scope: builds:write
- description: Read build comments and threads.
  flows:
  - authorizationCode
  scope: comments:read
- description: Post, edit, and delete comments, add reactions, and manage subscriptions.
  flows:
  - authorizationCode
  scope: comments:write
- description: Connect, verify and disconnect GitHub, GitLab, Slack, Discord and Microsoft Teams, and link repositories to projects.
  flows:
  - authorizationCode
  scope: connections:manage
- description: Delete projects, media and comments, transfer projects and remove contributors. Each deletion is confirmed once by the agent.
  flows:
  - authorizationCode
  scope: data:delete
- description: Create, rotate and revoke personal access tokens, project upload tokens and authorized apps.
  flows:
  - authorizationCode
  scope: keys:manage
- description: Read the images and videos uploaded to your teams.
  flows:
  - authorizationCode
  scope: media:read
- description: Upload images and videos, and delete the ones already uploaded.
  flows:
  - authorizationCode
  scope: media:write
- description: Read your Snapvisor profile and the list of teams you belong to.
  flows:
  - authorizationCode
  scope: profile
- description: Read your projects, builds, screenshots, diffs, tests, and analytics.
  flows:
  - authorizationCode
  scope: projects:read
- description: Create and configure projects and their settings.
  flows:
  - authorizationCode
  scope: projects:write
- description: Approve, reject, or dismiss build reviews and ignore changes.
  flows:
  - authorizationCode
  scope: reviews:write
- description: Open support requests on your behalf.
  flows:
  - authorizationCode
  scope: support:write
slug: snapvisor-io-scopes
source_filename: snapvisor-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/snapvisor-io-openapi.yml\nschemes:\n- name: oauth2\n  source: openapi/snapvisor-io-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.snapvisor.io/oauth/authorize\n    tokenUrl: https://app.snapvisor.io/oauth/token\n  description: |-\n    Authenticate as a **user** via an OAuth 2.1 access token obtained\n    through the authorization-code (+ PKCE) flow. Used by the CLI and by\n    MCP clients/agents. The token acts on behalf of the authorizing user,\n    limited to the granted scopes and organizations.\nscopes:\n- scope: account:admin\n  description: Manage organization settings and members.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/snapvisor-io-openapi.yml\n- scope: account:manage\n  description: Edit your profile, emails, notification preferences, sessions and passkeys, export\n    your data, and delete your account.\n  flows:\n  - authorizationCode\n  sources:\n \
  \ - openapi/snapvisor-io-openapi.yml\n- scope: billing:manage\n  description: Start a checkout, open the billing portal, cancel, resume or refund a team subscription,\n    and set spend limits.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/snapvisor-io-openapi.yml\n- scope: builds:write\n  description: Create and upload builds and screenshots.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/snapvisor-io-openapi.yml\n- scope: comments:read\n  description: Read build comments and threads.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/snapvisor-io-openapi.yml\n- scope: comments:write\n  description: Post, edit, and delete comments, add reactions, and manage subscriptions.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/snapvisor-io-openapi.yml\n- scope: connections:manage\n  description: Connect, verify and disconnect GitHub, GitLab, Slack, Discord and Microsoft Teams,\n    and link repositories to projects.\n  flows:\n  - authorizationCode\n  sources:\n\
  \  - openapi/snapvisor-io-openapi.yml\n- scope: data:delete\n  description: Delete projects, media and comments, transfer projects and remove contributors.\n    Each deletion is confirmed once by the agent.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/snapvisor-io-openapi.yml\n- scope: keys:manage\n  description: Create, rotate and revoke personal access tokens, project upload tokens and authorized\n    apps.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/snapvisor-io-openapi.yml\n- scope: media:read\n  description: Read the images and videos uploaded to your teams.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/snapvisor-io-openapi.yml\n- scope: media:write\n  description: Upload images and videos, and delete the ones already uploaded.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/snapvisor-io-openapi.yml\n- scope: profile\n  description: Read your Snapvisor profile and the list of teams you belong to.\n  flows:\n  - authorizationCode\n \
  \ sources:\n  - openapi/snapvisor-io-openapi.yml\n- scope: projects:read\n  description: Read your projects, builds, screenshots, diffs, tests, and analytics.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/snapvisor-io-openapi.yml\n- scope: projects:write\n  description: Create and configure projects and their settings.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/snapvisor-io-openapi.yml\n- scope: reviews:write\n  description: Approve, reject, or dismiss build reviews and ignore changes.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/snapvisor-io-openapi.yml\n- scope: support:write\n  description: Open support requests on your behalf.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/snapvisor-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/snapvisor-io/scopes/snapvisor-io-scopes.yml
summary_line: 16 scopes · authorizationCode
tags:
- Visual Regression
- CI/CD
- Open Source
- Software-as-a-Service
- AI Integration
token_bound: false
token_urls:
- https://app.snapvisor.io/oauth/token
---
