---
api_specs:
- filename: 1pass-dev-developer-api-openapi.yml
  format: yaml
  label: 1pass Developer API
  slug: 1pass-dev-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-developer-api-openapi.yml
- filename: 1pass-dev-devices-api-openapi.yml
  format: yaml
  label: 1pass Devices API
  slug: 1pass-dev-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-devices-api-openapi.yml
- filename: 1pass-dev-oauth-2-0-api-openapi.yml
  format: yaml
  label: 1pass OAuth 2.0 API
  slug: 1pass-dev-oauth-2-0-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-oauth-2-0-api-openapi.yml
- filename: 1pass-dev-oauth-2-0-qr-login-api-openapi.yml
  format: yaml
  label: 1pass OAuth 2.0 / QR Login API
  slug: 1pass-dev-oauth-2-0-qr-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-oauth-2-0-qr-login-api-openapi.yml
- filename: 1pass-dev-oidc-api-openapi.yml
  format: yaml
  label: 1pass OIDC API
  slug: 1pass-dev-oidc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-oidc-api-openapi.yml
- filename: 1pass-dev-passkey-api-openapi.yml
  format: yaml
  label: 1pass Passkey API
  slug: 1pass-dev-passkey-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-passkey-api-openapi.yml
- filename: 1pass-dev-personal-api-api-openapi.yml
  format: yaml
  label: 1pass Personal API
  slug: 1pass-dev-personal-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-personal-api-api-openapi.yml
- filename: 1pass-dev-push-api-openapi.yml
  format: yaml
  label: 1pass Push API
  slug: 1pass-dev-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-push-api-openapi.yml
- filename: 1pass-dev-qr-login-internal-mobile-app-api-openapi.yml
  format: yaml
  label: 1pass QR Login (Internal — Mobile App) API
  slug: 1pass-dev-qr-login-internal-mobile-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-qr-login-internal-mobile-app-api-openapi.yml
- filename: 1pass-dev-session-api-openapi.yml
  format: yaml
  label: 1pass Session API
  slug: 1pass-dev-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-session-api-openapi.yml
- filename: 1pass-dev-sso-api-openapi.yml
  format: yaml
  label: 1pass SSO API
  slug: 1pass-dev-sso-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-sso-api-openapi.yml
- filename: 1pass-dev-verification-api-openapi.yml
  format: yaml
  label: 1pass Verification API
  slug: 1pass-dev-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/1pass-dev/openapi/1pass-dev-verification-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.1pass.dev/oauth/scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: 1pass Scopes
name_suffix: OAuth Scopes
note: Two scope families. (1) OAuth/OIDC scopes an RP requests from logi users; scope drift policy defaults to `block` (an unregistered scope yields invalid_scope). Custom scopes use a `<client_id>:` namespace prefix. (2) Personal API Key (PAK) scopes, documented on the MCP reference page.
oauth_evidence: true
overview: '1pass publishes 13 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the 1pass API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: 1pass
provider_slug: 1pass-dev
schemes: []
scope_count: 13
scope_names:
- openid
- profile:basic
- email
- phone
- address
- identity:level
- apps:read
- apps:manage
- login_history:read
- login_history:write
- passkeys:read
- passkeys:manage
- profile:read
scopes:
- description: Enables OIDC 1.0; issues id_token + sub.
  flows: []
  scope: openid
- description: Basic identity - sub, preferred_name, full_name. A bare `profile` is rejected as unregistered under exact-match drift checking.
  flows: []
  scope: profile:basic
- description: sub, email, email_verified.
  flows: []
  scope: email
- description: sub, phone_number (separate consent).
  flows: []
  scope: phone
- description: sub, address, postal_code (separate consent).
  flows: []
  scope: address
- description: sub, identity_verified_level (0/1/2/3) - real-name verification level; new apps must request explicitly.
  flows: []
  scope: identity:level
- description: Read OAuth apps owned by the developer.
  flows: []
  scope: apps:read
- description: Manage owned OAuth apps (e.g. redirect URI changes).
  flows: []
  scope: apps:manage
- description: Read own login history.
  flows: []
  scope: login_history:read
- description: Delete / restore own login log entries.
  flows: []
  scope: login_history:write
- description: List own passkeys.
  flows: []
  scope: passkeys:read
- description: Delete own passkeys.
  flows: []
  scope: passkeys:manage
- description: Read connected apps and shared profile data.
  flows: []
  scope: profile:read
slug: 1pass-dev-scopes
source_filename: 1pass-dev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: logi OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.1pass.dev/oauth/scopes\ndocs: https://docs.1pass.dev/oauth/scopes\nnote: Two scope families. (1) OAuth/OIDC scopes an RP requests from logi users; scope drift policy defaults to `block` (an unregistered scope yields invalid_scope). Custom scopes use a `<client_id>:` namespace prefix. (2) Personal API Key (PAK) scopes, documented on the MCP reference page.\nscopes:\n- name: openid\n  description: Enables OIDC 1.0; issues id_token + sub.\n  family: oauth\n- name: profile:basic\n  description: Basic identity - sub, preferred_name, full_name. A bare `profile` is rejected as unregistered under exact-match drift checking.\n  family: oauth\n- name: email\n  description: sub, email, email_verified.\n  family: oauth\n- name: phone\n  description: sub, phone_number (separate consent).\n  family: oauth\n- name: address\n  description: sub, address, postal_code (separate consent).\n  family: oauth\n\
  - name: identity:level\n  description: sub, identity_verified_level (0/1/2/3) - real-name verification level; new apps must request explicitly.\n  family: oauth\n- name: apps:read\n  description: Read OAuth apps owned by the developer.\n  family: pak\n  source: https://docs.1pass.dev/reference/mcp\n- name: apps:manage\n  description: Manage owned OAuth apps (e.g. redirect URI changes).\n  family: pak\n  source: https://docs.1pass.dev/reference/mcp\n- name: login_history:read\n  description: Read own login history.\n  family: pak\n  source: https://docs.1pass.dev/reference/mcp\n- name: login_history:write\n  description: Delete / restore own login log entries.\n  family: pak\n  source: https://docs.1pass.dev/reference/mcp\n- name: passkeys:read\n  description: List own passkeys.\n  family: pak\n  source: https://docs.1pass.dev/reference/mcp\n- name: passkeys:manage\n  description: Delete own passkeys.\n  family: pak\n  source: https://docs.1pass.dev/reference/mcp\n- name: profile:read\n\
  \  description: Read connected apps and shared profile data.\n  family: pak\n  source: https://docs.1pass.dev/reference/mcp\n"
source_yaml_url: https://artifacts.apis.io/1pass-dev/scopes/1pass-dev-scopes.yml
summary_line: 13 scopes
tags:
- Company
- Identity
- Authentication
- OAuth
- OpenID Connect
- Passkeys
- Social Login
- SSO
- MCP
- South Korea
token_bound: false
token_urls: []
---
