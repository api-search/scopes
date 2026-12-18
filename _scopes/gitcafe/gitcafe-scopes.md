---
api_specs:
- filename: gitcafe-actions-api-openapi.yml
  format: yaml
  label: GitCafe Actions API
  slug: gitcafe-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-actions-api-openapi.yml
- filename: gitcafe-administration-api-openapi.yml
  format: yaml
  label: GitCafe Administration API
  slug: gitcafe-administration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-administration-api-openapi.yml
- filename: gitcafe-apps-api-openapi.yml
  format: yaml
  label: GitCafe Apps API
  slug: gitcafe-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-apps-api-openapi.yml
- filename: gitcafe-attachments-api-openapi.yml
  format: yaml
  label: GitCafe Attachments API
  slug: gitcafe-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-attachments-api-openapi.yml
- filename: gitcafe-authentication-api-openapi.yml
  format: yaml
  label: GitCafe Authentication API
  slug: gitcafe-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-authentication-api-openapi.yml
- filename: gitcafe-avatars-api-openapi.yml
  format: yaml
  label: GitCafe Avatars API
  slug: gitcafe-avatars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-avatars-api-openapi.yml
- filename: gitcafe-billing-api-openapi.yml
  format: yaml
  label: GitCafe Billing API
  slug: gitcafe-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-billing-api-openapi.yml
- filename: gitcafe-ci-api-openapi.yml
  format: yaml
  label: GitCafe CI API
  slug: gitcafe-ci-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-ci-api-openapi.yml
- filename: gitcafe-comments-api-openapi.yml
  format: yaml
  label: GitCafe Comments API
  slug: gitcafe-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-comments-api-openapi.yml
- filename: gitcafe-credentials-api-openapi.yml
  format: yaml
  label: GitCafe Credentials API
  slug: gitcafe-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-credentials-api-openapi.yml
- filename: gitcafe-feedback-api-openapi.yml
  format: yaml
  label: GitCafe Feedback API
  slug: gitcafe-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-feedback-api-openapi.yml
- filename: gitcafe-git-mirrors-api-openapi.yml
  format: yaml
  label: GitCafe Git mirrors API
  slug: gitcafe-git-mirrors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-git-mirrors-api-openapi.yml
- filename: gitcafe-github-api-openapi.yml
  format: yaml
  label: GitCafe GitHub API
  slug: gitcafe-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-github-api-openapi.yml
- filename: gitcafe-issues-api-openapi.yml
  format: yaml
  label: GitCafe Issues API
  slug: gitcafe-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-issues-api-openapi.yml
- filename: gitcafe-oauth-api-openapi.yml
  format: yaml
  label: GitCafe OAuth API
  slug: gitcafe-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-oauth-api-openapi.yml
- filename: gitcafe-organizations-api-openapi.yml
  format: yaml
  label: GitCafe Organizations API
  slug: gitcafe-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-organizations-api-openapi.yml
- filename: gitcafe-pull-requests-api-openapi.yml
  format: yaml
  label: GitCafe Pull Requests API
  slug: gitcafe-pull-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-pull-requests-api-openapi.yml
- filename: gitcafe-repositories-api-openapi.yml
  format: yaml
  label: GitCafe Repositories API
  slug: gitcafe-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-repositories-api-openapi.yml
- filename: gitcafe-repository-emojis-api-openapi.yml
  format: yaml
  label: GitCafe Repository emojis API
  slug: gitcafe-repository-emojis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-repository-emojis-api-openapi.yml
- filename: gitcafe-repository-source-api-openapi.yml
  format: yaml
  label: GitCafe Repository source API
  slug: gitcafe-repository-source-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-repository-source-api-openapi.yml
- filename: gitcafe-teams-api-openapi.yml
  format: yaml
  label: GitCafe Teams API
  slug: gitcafe-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-teams-api-openapi.yml
- filename: gitcafe-users-api-openapi.yml
  format: yaml
  label: GitCafe Users API
  slug: gitcafe-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-users-api-openapi.yml
- filename: gitcafe-webhooks-api-openapi.yml
  format: yaml
  label: GitCafe Webhooks API
  slug: gitcafe-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitcafe/openapi/gitcafe-webhooks-api-openapi.yml
authorization_urls:
- /api/oauth/authorize
description: ''
docs: https://git.cafe/docs/account/personal-access-tokens.md
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: GitCafe Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'GitCafe publishes 95 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the GitCafe API on a user''s behalf.


  Tokens are issued from /api/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GitCafe
provider_slug: gitcafe
schemes:
- description: 'Public-client OAuth authorization-code flow for REST operations. Requires S256 PKCE and the exact absolute /api URL as the resource parameter in authorization and token requests. Register a public client using /api/oauth/register. Discover issuer metadata at /.well-known/oauth-authorization-server and protected-resource metadata at /.well-known/oauth-protected-resource/api. Consent restricts scopes to selected repositories; refresh cannot expand consent. Tokens are audience-bound: /api and /mcp are separate protected resources, and there is no /api/mcp compatibility resource. OpenAPI''s OAuth fields cannot encode the required resource indicator, so automation must also follow x-gc2-resource and x-gc2-pkce.'
  flows:
  - authorizationUrl: /api/oauth/authorize
    flow: authorizationCode
    tokenUrl: /api/oauth/token
  name: apiOAuth
  source: openapi/gitcafe-openapi.yml
scope_count: 95
scope_names:
- branch:contents:admin
- branch:contents:read
- branch:contents:write
- branch:rulesets:admin
- branch:rulesets:read
- branch:rulesets:write
- comment:contents:read
- comment:contents:write
- comment:moderation:read
- comment:moderation:write
- comment:triage:read
- comment:triage:write
- issue:assignees:write
- issue:contents:admin
- issue:contents:read
- issue:contents:write
- issue:edit:write
- issue:labels:write
- issue:links:write
- issue:lock:write
- issue:milestones:write
- issue:pin:write
- issue:state:write
- pr:assignees:write
- pr:contents:admin
- pr:contents:read
- pr:contents:write
- pr:dismiss:write
- pr:edit:write
- pr:labels:write
- pr:lock:write
- pr:merge:write
- pr:milestones:write
- pr:review:read
- pr:review:write
- pr:reviewers:write
- pr:state:write
- pr:verdict:write
- repo:administration:admin
- repo:administration:read
- repo:administration:write
- repo:attachments:admin
- repo:attachments:read
- repo:attachments:write
- repo:catalog:admin
- repo:catalog:read
- repo:catalog:write
- repo:checks:admin
- repo:checks:read
- repo:checks:write
- repo:ci:admin
- repo:ci:read
- repo:ci:write
- repo:collaborators:admin
- repo:collaborators:read
- repo:collaborators:write
- repo:contents:admin
- repo:contents:read
- repo:contents:write
- repo:default-branch:admin
- repo:default-branch:read
- repo:default-branch:write
- repo:maintenance:admin
- repo:maintenance:read
- repo:maintenance:write
- repo:metadata:admin
- repo:metadata:read
- repo:metadata:write
- repo:mirrors:admin
- repo:mirrors:read
- repo:mirrors:write
- repo:push-recovery:admin
- repo:push-recovery:read
- repo:push-recovery:write
- repo:rulesets:admin
- repo:rulesets:read
- repo:rulesets:write
- repo:settings:admin
- repo:settings:read
- repo:settings:write
- repo:stacks:admin
- repo:stacks:read
- repo:stacks:write
- repo:sync:admin
- repo:sync:read
- repo:sync:write
- repo:transfer:admin
- repo:transfer:read
- repo:transfer:write
- repo:visibility:admin
- repo:visibility:read
- repo:visibility:write
- repo:webhooks:admin
- repo:webhooks:read
- repo:webhooks:write
scopes:
- description: Existing branch:contents:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: branch:contents:admin
- description: Existing branch:contents:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: branch:contents:read
- description: Existing branch:contents:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: branch:contents:write
- description: Existing branch:rulesets:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: branch:rulesets:admin
- description: Existing branch:rulesets:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: branch:rulesets:read
- description: Existing branch:rulesets:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: branch:rulesets:write
- description: Existing comment:contents:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: comment:contents:read
- description: Existing comment:contents:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: comment:contents:write
- description: Existing comment:moderation:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: comment:moderation:read
- description: Existing comment:moderation:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: comment:moderation:write
- description: Existing comment:triage:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: comment:triage:read
- description: Existing comment:triage:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: comment:triage:write
- description: Existing issue:assignees:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: issue:assignees:write
- description: Existing issue:contents:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: issue:contents:admin
- description: Existing issue:contents:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: issue:contents:read
- description: Existing issue:contents:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: issue:contents:write
- description: Existing issue:edit:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: issue:edit:write
- description: Existing issue:labels:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: issue:labels:write
- description: Existing issue:links:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: issue:links:write
- description: Existing issue:lock:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: issue:lock:write
- description: Existing issue:milestones:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: issue:milestones:write
- description: Existing issue:pin:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: issue:pin:write
- description: Existing issue:state:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: issue:state:write
- description: Existing pr:assignees:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:assignees:write
- description: Existing pr:contents:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:contents:admin
- description: Existing pr:contents:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:contents:read
- description: Existing pr:contents:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:contents:write
- description: Existing pr:dismiss:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:dismiss:write
- description: Existing pr:edit:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:edit:write
- description: Existing pr:labels:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:labels:write
- description: Existing pr:lock:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:lock:write
- description: Existing pr:merge:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:merge:write
- description: Existing pr:milestones:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:milestones:write
- description: Existing pr:review:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:review:read
- description: Existing pr:review:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:review:write
- description: Existing pr:reviewers:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:reviewers:write
- description: Existing pr:state:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:state:write
- description: Existing pr:verdict:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: pr:verdict:write
- description: Existing repo:administration:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:administration:admin
- description: Existing repo:administration:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:administration:read
- description: Existing repo:administration:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:administration:write
- description: Existing repo:attachments:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:attachments:admin
- description: Existing repo:attachments:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:attachments:read
- description: Existing repo:attachments:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:attachments:write
- description: Existing repo:catalog:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:catalog:admin
- description: Existing repo:catalog:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:catalog:read
- description: Existing repo:catalog:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:catalog:write
- description: Existing repo:checks:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:checks:admin
- description: Existing repo:checks:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:checks:read
- description: Existing repo:checks:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:checks:write
- description: Existing repo:ci:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:ci:admin
- description: Existing repo:ci:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:ci:read
- description: Existing repo:ci:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:ci:write
- description: Existing repo:collaborators:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:collaborators:admin
- description: Existing repo:collaborators:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:collaborators:read
- description: Existing repo:collaborators:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:collaborators:write
- description: Existing repo:contents:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:contents:admin
- description: Existing repo:contents:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:contents:read
- description: Existing repo:contents:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:contents:write
- description: Existing repo:default-branch:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:default-branch:admin
- description: Existing repo:default-branch:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:default-branch:read
- description: Existing repo:default-branch:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:default-branch:write
- description: Existing repo:maintenance:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:maintenance:admin
- description: Existing repo:maintenance:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:maintenance:read
- description: Existing repo:maintenance:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:maintenance:write
- description: Existing repo:metadata:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:metadata:admin
- description: Existing repo:metadata:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:metadata:read
- description: Existing repo:metadata:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:metadata:write
- description: Existing repo:mirrors:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:mirrors:admin
- description: Existing repo:mirrors:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:mirrors:read
- description: Existing repo:mirrors:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:mirrors:write
- description: Existing repo:push-recovery:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:push-recovery:admin
- description: Existing repo:push-recovery:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:push-recovery:read
- description: Existing repo:push-recovery:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:push-recovery:write
- description: Existing repo:rulesets:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:rulesets:admin
- description: Existing repo:rulesets:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:rulesets:read
- description: Existing repo:rulesets:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:rulesets:write
- description: Existing repo:settings:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:settings:admin
- description: Existing repo:settings:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:settings:read
- description: Existing repo:settings:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:settings:write
- description: Existing repo:stacks:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:stacks:admin
- description: Existing repo:stacks:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:stacks:read
- description: Existing repo:stacks:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:stacks:write
- description: Existing repo:sync:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:sync:admin
- description: Existing repo:sync:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:sync:read
- description: Existing repo:sync:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:sync:write
- description: Existing repo:transfer:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:transfer:admin
- description: Existing repo:transfer:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:transfer:read
- description: Existing repo:transfer:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:transfer:write
- description: Existing repo:visibility:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:visibility:admin
- description: Existing repo:visibility:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:visibility:read
- description: Existing repo:visibility:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:visibility:write
- description: Existing repo:webhooks:admin permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:webhooks:admin
- description: Existing repo:webhooks:read permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:webhooks:read
- description: Existing repo:webhooks:write permission, limited to repositories selected during consent and current domain policy.
  flows:
  - authorizationCode
  scope: repo:webhooks:write
slug: gitcafe-scopes
source_filename: gitcafe-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://git.cafe/docs/account/personal-access-tokens.md\nschemes:\n- name: apiOAuth\n  source: openapi/gitcafe-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /api/oauth/authorize\n    tokenUrl: /api/oauth/token\n  description: 'Public-client OAuth authorization-code flow for REST operations. Requires S256 PKCE and the exact\n    absolute /api URL as the resource parameter in authorization and token requests. Register a public client using\n    /api/oauth/register. Discover issuer metadata at /.well-known/oauth-authorization-server and protected-resource\n    metadata at /.well-known/oauth-protected-resource/api. Consent restricts scopes to selected repositories; refresh\n    cannot expand consent. Tokens are audience-bound: /api and /mcp are separate protected resources, and there\n    is no /api/mcp compatibility resource. OpenAPI''s OAuth fields cannot encode the required resource indicator,\n \
  \   so automation must also follow x-gc2-resource and x-gc2-pkce.'\nscopes:\n- scope: branch:contents:admin\n  description: Existing branch:contents:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: branch:contents:read\n  description: Existing branch:contents:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: branch:contents:write\n  description: Existing branch:contents:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: branch:rulesets:admin\n  description: Existing branch:rulesets:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: branch:rulesets:read\n  description: Existing branch:rulesets:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: branch:rulesets:write\n  description: Existing branch:rulesets:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: comment:contents:read\n  description: Existing comment:contents:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: comment:contents:write\n  description: Existing comment:contents:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  -\
  \ authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: comment:moderation:read\n  description: Existing comment:moderation:read permission, limited to repositories selected during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: comment:moderation:write\n  description: Existing comment:moderation:write permission, limited to repositories selected during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: comment:triage:read\n  description: Existing comment:triage:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: comment:triage:write\n  description: Existing comment:triage:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n \
  \ - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: issue:assignees:write\n  description: Existing issue:assignees:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: issue:contents:admin\n  description: Existing issue:contents:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: issue:contents:read\n  description: Existing issue:contents:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: issue:contents:write\n  description: Existing issue:contents:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: issue:edit:write\n  description: Existing issue:edit:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: issue:labels:write\n  description: Existing issue:labels:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: issue:links:write\n  description: Existing issue:links:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: issue:lock:write\n  description: Existing issue:lock:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n\
  - scope: issue:milestones:write\n  description: Existing issue:milestones:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: issue:pin:write\n  description: Existing issue:pin:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: issue:state:write\n  description: Existing issue:state:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:assignees:write\n  description: Existing pr:assignees:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:contents:admin\n\
  \  description: Existing pr:contents:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:contents:read\n  description: Existing pr:contents:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:contents:write\n  description: Existing pr:contents:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:dismiss:write\n  description: Existing pr:dismiss:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:edit:write\n  description: Existing pr:edit:write permission,\
  \ limited to repositories selected during consent and current domain\n    policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:labels:write\n  description: Existing pr:labels:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:lock:write\n  description: Existing pr:lock:write permission, limited to repositories selected during consent and current domain\n    policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:merge:write\n  description: Existing pr:merge:write permission, limited to repositories selected during consent and current domain\n    policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:milestones:write\n  description: Existing pr:milestones:write permission, limited to repositories selected during consent\
  \ and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:review:read\n  description: Existing pr:review:read permission, limited to repositories selected during consent and current domain\n    policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:review:write\n  description: Existing pr:review:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:reviewers:write\n  description: Existing pr:reviewers:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:state:write\n  description: Existing pr:state:write permission, limited to repositories selected during consent and current domain\n    policy.\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: pr:verdict:write\n  description: Existing pr:verdict:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:administration:admin\n  description: Existing repo:administration:admin permission, limited to repositories selected during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:administration:read\n  description: Existing repo:administration:read permission, limited to repositories selected during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:administration:write\n  description: Existing repo:administration:write permission, limited to repositories selected during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n\
  \  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:attachments:admin\n  description: Existing repo:attachments:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:attachments:read\n  description: Existing repo:attachments:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:attachments:write\n  description: Existing repo:attachments:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:catalog:admin\n  description: Existing repo:catalog:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n\
  \  - openapi/gitcafe-openapi.yml\n- scope: repo:catalog:read\n  description: Existing repo:catalog:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:catalog:write\n  description: Existing repo:catalog:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:checks:admin\n  description: Existing repo:checks:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:checks:read\n  description: Existing repo:checks:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n-\
  \ scope: repo:checks:write\n  description: Existing repo:checks:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:ci:admin\n  description: Existing repo:ci:admin permission, limited to repositories selected during consent and current domain\n    policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:ci:read\n  description: Existing repo:ci:read permission, limited to repositories selected during consent and current domain\n    policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:ci:write\n  description: Existing repo:ci:write permission, limited to repositories selected during consent and current domain\n    policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:collaborators:admin\n  description: Existing repo:collaborators:admin\
  \ permission, limited to repositories selected during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:collaborators:read\n  description: Existing repo:collaborators:read permission, limited to repositories selected during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:collaborators:write\n  description: Existing repo:collaborators:write permission, limited to repositories selected during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:contents:admin\n  description: Existing repo:contents:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:contents:read\n  description: Existing repo:contents:read permission,\
  \ limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:contents:write\n  description: Existing repo:contents:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:default-branch:admin\n  description: Existing repo:default-branch:admin permission, limited to repositories selected during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:default-branch:read\n  description: Existing repo:default-branch:read permission, limited to repositories selected during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:default-branch:write\n  description: Existing repo:default-branch:write\
  \ permission, limited to repositories selected during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:maintenance:admin\n  description: Existing repo:maintenance:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:maintenance:read\n  description: Existing repo:maintenance:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:maintenance:write\n  description: Existing repo:maintenance:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:metadata:admin\n  description: Existing repo:metadata:admin permission,\
  \ limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:metadata:read\n  description: Existing repo:metadata:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:metadata:write\n  description: Existing repo:metadata:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:mirrors:admin\n  description: Existing repo:mirrors:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:mirrors:read\n  description: Existing repo:mirrors:read permission, limited to repositories selected\
  \ during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:mirrors:write\n  description: Existing repo:mirrors:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:push-recovery:admin\n  description: Existing repo:push-recovery:admin permission, limited to repositories selected during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:push-recovery:read\n  description: Existing repo:push-recovery:read permission, limited to repositories selected during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:push-recovery:write\n  description: Existing repo:push-recovery:write permission, limited to repositories selected\
  \ during consent and\n    current domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:rulesets:admin\n  description: Existing repo:rulesets:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:rulesets:read\n  description: Existing repo:rulesets:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:rulesets:write\n  description: Existing repo:rulesets:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:settings:admin\n  description: Existing repo:settings:admin permission, limited to repositories selected during consent and current\n\
  \    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:settings:read\n  description: Existing repo:settings:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:settings:write\n  description: Existing repo:settings:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:stacks:admin\n  description: Existing repo:stacks:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:stacks:read\n  description: Existing repo:stacks:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n\
  \  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:stacks:write\n  description: Existing repo:stacks:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:sync:admin\n  description: Existing repo:sync:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:sync:read\n  description: Existing repo:sync:read permission, limited to repositories selected during consent and current domain\n    policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:sync:write\n  description: Existing repo:sync:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n\
  - scope: repo:transfer:admin\n  description: Existing repo:transfer:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:transfer:read\n  description: Existing repo:transfer:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:transfer:write\n  description: Existing repo:transfer:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:visibility:admin\n  description: Existing repo:visibility:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:visibility:read\n\
  \  description: Existing repo:visibility:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:visibility:write\n  description: Existing repo:visibility:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:webhooks:admin\n  description: Existing repo:webhooks:admin permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:webhooks:read\n  description: Existing repo:webhooks:read permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\n- scope: repo:webhooks:write\n  description: Existing\
  \ repo:webhooks:write permission, limited to repositories selected during consent and current\n    domain policy.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/gitcafe-openapi.yml\ndocs: https://git.cafe/docs/account/personal-access-tokens.md\ndocs_urls:\n- https://git.cafe/docs/account/personal-access-tokens.md\n- https://git.cafe/docs/integrations/sign-in-with-gitcafe.md\ndocs_notes:\n  openid_scopes:\n  - openid\n  - profile\n  - email\n  note: Personal access tokens use permission templates (e.g. Agent / CLI, Org admin) or a custom builder; a token\n    holds at most 100 permissions.\n"
source_yaml_url: https://artifacts.apis.io/gitcafe/scopes/gitcafe-scopes.yml
summary_line: 95 scopes · authorizationCode
tags:
- Company
- Git Hosting
- Code Review
- Pull Requests
- Developer Tools
- Version Control
- CLI
- MCP
token_bound: false
token_urls:
- /api/oauth/token
---
