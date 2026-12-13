---
authorization_urls: []
description: 'OAuth scopes Bloomberg actually advertises in its published authorization-server metadata. There is no public scope reference page — these are read verbatim from scopes_supported. Note the shape of the finding: every scope Bloomberg publishes is an IDENTITY scope. The Data License data-plane entitlements (which catalogs, datasets and fields a client may read) are provisioned per contract in the Bloomberg Enterprise Console and are NOT expressed as OAuth scopes, so an agent cannot reason about its own data authority from the token.'
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Bloomberg Data Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Bloomberg Data publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Bloomberg Data API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Bloomberg Data
provider_slug: bloomberg-data
schemes: []
scope_count: 9
scope_names:
- openid
- profile
- email
- name
- firmid
- employeeid
- bbprofile
- user
- entitlements
scopes:
- description: OpenID Connect — request an ID token.
  flows: []
  scope: openid
- description: Standard OIDC profile claims.
  flows: []
  scope: profile
- description: Standard OIDC email claim.
  flows: []
  scope: email
- description: Subject display name claim.
  flows: []
  scope: name
- description: Bloomberg firm identifier for the authenticated principal.
  flows: []
  scope: firmid
- description: Bloomberg employee identifier for the authenticated principal.
  flows: []
  scope: employeeid
- description: Bloomberg profile claim set.
  flows: []
  scope: bbprofile
- description: bloomberg.com user profile.
  flows: []
  scope: user
- description: bloomberg.com subscription entitlements.
  flows: []
  scope: entitlements
slug: bloomberg-data-scopes
source_filename: bloomberg-data-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "specification: API Commons OAuth Scopes\nspecificationVersion: '0.1'\nprovider: Bloomberg Data\nproviderId: bloomberg-data\ngenerated: '2026-08-27'\nmethod: searched\nsource: https://bsso.blpprofessional.com/.well-known/oauth-authorization-server (200) and https://www.bloomberg.com/.well-known/openid-configuration\n  (200)\ndocs: null\ndescription: 'OAuth scopes Bloomberg actually advertises in its published authorization-server metadata. There is\n  no public scope reference page — these are read verbatim from scopes_supported. Note the shape of the finding:\n  every scope Bloomberg publishes is an IDENTITY scope. The Data License data-plane entitlements (which catalogs,\n  datasets and fields a client may read) are provisioned per contract in the Bloomberg Enterprise Console and are\n  NOT expressed as OAuth scopes, so an agent cannot reason about its own data authority from the token.'\nauthorization_servers:\n- issuer: https://bsso.blpprofessional.com\n  applies_to:\n \
  \ - Bloomberg Data License API\n  scopes:\n  - &id001\n    name: openid\n    description: OpenID Connect — request an ID token.\n  - &id002\n    name: profile\n    description: Standard OIDC profile claims.\n  - &id003\n    name: email\n    description: Standard OIDC email claim.\n  - &id004\n    name: name\n    description: Subject display name claim.\n  - &id005\n    name: firmid\n    description: Bloomberg firm identifier for the authenticated principal.\n  - &id006\n    name: employeeid\n    description: Bloomberg employee identifier for the authenticated principal.\n  - &id007\n    name: bbprofile\n    description: Bloomberg profile claim set.\n- issuer: https://www.bloomberg.com\n  applies_to:\n  - bloomberg.com account identity (not the Data License data plane)\n  scopes:\n  - name: openid\n    description: OpenID Connect — request an ID token.\n  - &id008\n    name: user\n    description: bloomberg.com user profile.\n  - &id009\n    name: entitlements\n    description: bloomberg.com\
  \ subscription entitlements.\ngrant_types_supported:\n- authorization_code\n- refresh_token\n- client_credentials\n- password\n- implicit\n- urn:ietf:params:oauth:grant-type:jwt-bearer\n- urn:ietf:params:oauth:grant-type:saml2-bearer\n- urn:ietf:params:oauth:grant-type:device_code\n- urn:ietf:params:oauth:grant-type:token-exchange\n- urn:openid:params:grant-type:ciba\n- urn:pingidentity.com:oauth2:grant_type:validate_bearer\ntoken_endpoint_auth_methods_supported:\n- client_secret_basic\n- client_secret_post\n- client_secret_jwt\n- private_key_jwt\n- tls_client_auth\ngaps:\n- No published scope-to-operation mapping; data entitlements are contractual, not scoped.\nmaintainers:\n- FN: Kin Lane\n  email: kin@apievangelist.com\nscopes:\n- *id001\n- *id002\n- *id003\n- *id004\n- *id005\n- *id006\n- *id007\n- *id008\n- *id009\n"
source_yaml_url: https://artifacts.apis.io/bloomberg-data/scopes/bloomberg-data-scopes.yml
summary_line: 9 scopes
tags:
- Analytics
- Financial Services
- Market Data
- News
- Real-Time Data
- Trading
token_bound: false
token_urls: []
---
