---
api_specs:
- filename: bind-co-contacts-api-openapi.yml
  format: yaml
  label: bind.co Contacts API
  slug: bind-co-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-contacts-api-openapi.yml
- filename: bind-co-drafts-api-openapi.yml
  format: yaml
  label: bind.co Drafts API
  slug: bind-co-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-drafts-api-openapi.yml
- filename: bind-co-emails-api-openapi.yml
  format: yaml
  label: bind.co Emails API
  slug: bind-co-emails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-emails-api-openapi.yml
- filename: bind-co-oauth2-api-openapi.yml
  format: yaml
  label: bind.co O Auth2 API
  slug: bind-co-oauth2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-oauth2-api-openapi.yml
- filename: bind-co-oauth2-client-webhook-management-developer-api-openapi.yml
  format: yaml
  label: bind.co OAuth2 Client Webhook Management (Developer) API
  slug: bind-co-oauth2-client-webhook-management-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-oauth2-client-webhook-management-developer-api-openapi.yml
- filename: bind-co-operations-catalogue-api-openapi.yml
  format: yaml
  label: bind.co Operations Catalogue API
  slug: bind-co-operations-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-catalogue-api-openapi.yml
- filename: bind-co-operations-cra-eligible-expenses-api-openapi.yml
  format: yaml
  label: bind.co Operations:cra Eligible Expenses API
  slug: bind-co-operations-cra-eligible-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-cra-eligible-expenses-api-openapi.yml
- filename: bind-co-operations-expenses-api-openapi.yml
  format: yaml
  label: bind.co Operations:expenses API
  slug: bind-co-operations-expenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-expenses-api-openapi.yml
- filename: bind-co-operations-payroll-operations-api-openapi.yml
  format: yaml
  label: bind.co Operations:payroll Operations API
  slug: bind-co-operations-payroll-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-payroll-operations-api-openapi.yml
- filename: bind-co-operations-to-dos-api-openapi.yml
  format: yaml
  label: bind.co Operations:to Dos API
  slug: bind-co-operations-to-dos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-operations-to-dos-api-openapi.yml
- filename: bind-co-profile-api-openapi.yml
  format: yaml
  label: bind.co Profile API
  slug: bind-co-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bind-co/openapi/bind-co-profile-api-openapi.yml
authorization_urls:
- https://api.bind.co/oauth2/authorize
description: ''
docs: https://api.bind.co/docs/authentication
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: bind.co Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'bind.co publishes 17 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the bind.co API on a user''s behalf.


  Tokens are issued from https://api.bind.co/oauth2/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: bind.co
provider_slug: bind-co
schemes:
- description: 'The user''s access token, sent as `Authorization: Bearer <token>`. Authorization code grant with PKCE (`S256` only); the OAuth endpoints live at the API root.'
  flows:
  - authorizationUrl: https://api.bind.co/oauth2/authorize
    flow: authorizationCode
    tokenUrl: https://api.bind.co/oauth2/token
  name: oauth2
  source: openapi/bind-co-openapi.yml
scope_count: 17
scope_names:
- contacts:read
- contacts:write
- drafts:read
- drafts:send
- drafts:write
- files:read
- files:write
- operations:cra_eligible_expenses:read
- operations:cra_eligible_expenses:write
- operations:expenses:read
- operations:expenses:write
- operations:payroll_operations:read
- operations:payroll_operations:write
- operations:to_dos:read
- operations:to_dos:write
- profile:read
- profile:write
scopes:
- description: View the people and businesses the user deals with, and the roles they play.
  flows:
  - authorizationCode
  scope: contacts:read
- description: View and edit contacts and roles. Includes `contacts:read`.
  flows:
  - authorizationCode
  scope: contacts:write
- description: View drafted emails and the goals behind them.
  flows:
  - authorizationCode
  scope: drafts:read
- description: Send a draft from the user's mailbox, together with `drafts:write`.
  flows:
  - authorizationCode
  scope: drafts:send
- description: View, edit and decide on drafts and goals. Includes `drafts:read`.
  flows:
  - authorizationCode
  scope: drafts:write
- description: The user's files and their document types. The routes for files and documents are not in the public reference yet.
  flows:
  - authorizationCode
  scope: files:read
- description: Add files for the user and correct their document types. Includes `files:read`. The routes for files and documents are not in the public reference yet.
  flows:
  - authorizationCode
  scope: files:write
- description: View the user's `cra_eligible_expenses` records.
  flows:
  - authorizationCode
  scope: operations:cra_eligible_expenses:read
- description: View and change the user's `cra_eligible_expenses` records. Includes `operations:cra_eligible_expenses:read`.
  flows:
  - authorizationCode
  scope: operations:cra_eligible_expenses:write
- description: View the user's `expenses` records.
  flows:
  - authorizationCode
  scope: operations:expenses:read
- description: View and change the user's `expenses` records. Includes `operations:expenses:read`.
  flows:
  - authorizationCode
  scope: operations:expenses:write
- description: View the user's `payroll_operations` records.
  flows:
  - authorizationCode
  scope: operations:payroll_operations:read
- description: View and change the user's `payroll_operations` records. Includes `operations:payroll_operations:read`.
  flows:
  - authorizationCode
  scope: operations:payroll_operations:write
- description: View the user's `to_dos` records.
  flows:
  - authorizationCode
  scope: operations:to_dos:read
- description: View and change the user's `to_dos` records. Includes `operations:to_dos:read`.
  flows:
  - authorizationCode
  scope: operations:to_dos:write
- description: View who the user is, their own profile, the companies they belong to, and links to the emails a record came from.
  flows:
  - authorizationCode
  scope: profile:read
- description: View and edit the user's profile and companies. Includes `profile:read`.
  flows:
  - authorizationCode
  scope: profile:write
slug: bind-co-scopes
source_filename: bind-co-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://bind.co/docs/authentication.md\nschemes:\n- name: oauth2\n  source: openapi/bind-co-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.bind.co/oauth2/authorize\n    tokenUrl: https://api.bind.co/oauth2/token\n  description: 'The user''s access token, sent as `Authorization: Bearer <token>`. Authorization code grant with\n    PKCE (`S256` only); the OAuth endpoints live at the API root.'\nscopes:\n- scope: contacts:read\n  description: View the people and businesses the user deals with, and the roles they play.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: contacts:write\n  description: View and edit contacts and roles. Includes `contacts:read`.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: drafts:read\n  description: View drafted emails and the goals behind them.\n  flows:\n  - authorizationCode\n \
  \ sources:\n  - openapi/bind-co-openapi.yml\n- scope: drafts:send\n  description: Send a draft from the user's mailbox, together with `drafts:write`.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: drafts:write\n  description: View, edit and decide on drafts and goals. Includes `drafts:read`.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: files:read\n  description: The user's files and their document types. The routes for files and documents are not in the public\n    reference yet.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: files:write\n  description: Add files for the user and correct their document types. Includes `files:read`. The routes for files\n    and documents are not in the public reference yet.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: operations:cra_eligible_expenses:read\n  description: View the user's\
  \ `cra_eligible_expenses` records.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: operations:cra_eligible_expenses:write\n  description: View and change the user's `cra_eligible_expenses` records. Includes `operations:cra_eligible_expenses:read`.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: operations:expenses:read\n  description: View the user's `expenses` records.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: operations:expenses:write\n  description: View and change the user's `expenses` records. Includes `operations:expenses:read`.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: operations:payroll_operations:read\n  description: View the user's `payroll_operations` records.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: operations:payroll_operations:write\n  description: View and\
  \ change the user's `payroll_operations` records. Includes `operations:payroll_operations:read`.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: operations:to_dos:read\n  description: View the user's `to_dos` records.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: operations:to_dos:write\n  description: View and change the user's `to_dos` records. Includes `operations:to_dos:read`.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: profile:read\n  description: View who the user is, their own profile, the companies they belong to, and links to the emails a\n    record came from.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\n- scope: profile:write\n  description: View and edit the user's profile and companies. Includes `profile:read`.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bind-co-openapi.yml\ndocs: https://api.bind.co/docs/authentication\n\
  notes:\n- Each data area has a :read and a :write scope; :write includes :read.\n- drafts:send is needed with drafts:write to send a draft (POST /v1/drafts/{draft_id}/send); without it the route\n  answers 403 invalid_scope.\n- Operation-type scopes follow operations:<type>:read / operations:<type>:write.\n- Ask for profile:read in every authorization.\n- Re-authorizing replaces the earlier grant; a scope left out stops working at once, on issued tokens too.\n- Required scopes are listed per operation under x-required-scopes.\n- files:read / files:write routes are not in the public reference yet.\ndiscovery: https://api.bind.co/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/bind-co/scopes/bind-co-scopes.yml
summary_line: 17 scopes · authorizationCode
tags:
- Company
- Email
- Inbox
- Gmail
- Outlook
- Contacts
- Consent
- OAuth
- Webhook
- AI Agents
token_bound: false
token_urls:
- https://api.bind.co/oauth2/token
---
