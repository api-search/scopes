---
api_specs:
- filename: translateimage-io-openapi-generated.yml
  format: yaml
  label: TranslateImage API
  slug: translateimage-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/translateimage-io/openapi/_ae-authored/translateimage-io-openapi-generated.yml
authorization_urls: []
description: TranslateImage advertises two scope surfaces. The hosted MCP server's authorization server publishes a standard OIDC scope list (openid/profile/email/offline_access) at /.well-known/oauth-authorization-server. Separately, the REST API documents endpoint-level "scopes" attached to API keys — the /translate-api page lists "Scope translate" for POST /api/translate; the other three endpoints' scope strings are not published in the plain HTML (page tabs are JavaScript-rendered) and are recorded here as documented-but-unnamed.
docs: https://translateimage.io/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: TranslateImage Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'TranslateImage publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the TranslateImage API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: TranslateImage
provider_slug: translateimage-io
schemes:
- authorization_server: https://translateimage.io/api/auth
  authorization_url: https://translateimage.io/api/auth/oauth2/authorize
  docs: https://translateimage.io/.well-known/oauth-authorization-server
  name: mcpOAuth
  notes: Scopes supported by the MCP authorization server (standard OIDC set). PKCE (S256) required; DPoP supported.
  token_url: https://translateimage.io/api/auth/oauth2/token
  type: oauth2
- docs: https://translateimage.io/translate-api
  name: apiKeyScopes
  notes: Scoped API keys enforced per endpoint. Requests without the required scope are rejected.
  type: apiKey
scope_count: 8
scope_names:
- openid
- profile
- email
- offline_access
- translate
- ocr
- image-to-text
- remove-text
scopes:
- description: Required for OpenID Connect authentication to the hosted MCP server.
  flows: []
  scope: openid
- description: Access to the user's profile claims (name, given_name, family_name, picture).
  flows: []
  scope: profile
- description: Access to the user's email and email_verified claims.
  flows: []
  scope: email
- description: Issue a refresh token so the client can obtain new access tokens without re-prompting the user.
  flows: []
  scope: offline_access
- description: Required to call the image translation endpoint; 10 credits per image.
  flows: []
  scope: translate
- description: Documented as a scoped endpoint on /translate-api; the specific scope string is loaded dynamically by the page.
  flows: []
  scope: ocr
- description: Documented as a scoped endpoint on /translate-api; the specific scope string is loaded dynamically by the page.
  flows: []
  scope: image-to-text
- description: Documented as a scoped endpoint on /translate-api; the specific scope string is loaded dynamically by the page.
  flows: []
  scope: remove-text
slug: translateimage-io-scopes
source_filename: translateimage-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://translateimage.io/.well-known/oauth-authorization-server\ndocs: https://translateimage.io/mcp\ndescription: >-\n  TranslateImage advertises two scope surfaces. The hosted MCP server's authorization server\n  publishes a standard OIDC scope list (openid/profile/email/offline_access) at\n  /.well-known/oauth-authorization-server. Separately, the REST API documents endpoint-level\n  \"scopes\" attached to API keys — the /translate-api page lists \"Scope translate\" for\n  POST /api/translate; the other three endpoints' scope strings are not published in the plain\n  HTML (page tabs are JavaScript-rendered) and are recorded here as documented-but-unnamed.\nschemes:\n- name: mcpOAuth\n  type: oauth2\n  authorization_server: https://translateimage.io/api/auth\n  authorization_url: https://translateimage.io/api/auth/oauth2/authorize\n  token_url: https://translateimage.io/api/auth/oauth2/token\n  docs: https://translateimage.io/.well-known/oauth-authorization-server\n\
  \  notes: >-\n    Scopes supported by the MCP authorization server (standard OIDC set). PKCE (S256) required;\n    DPoP supported.\n- name: apiKeyScopes\n  type: apiKey\n  docs: https://translateimage.io/translate-api\n  notes: >-\n    Scoped API keys enforced per endpoint. Requests without the required scope are rejected.\nscopes:\n- scope: openid\n  scheme: mcpOAuth\n  surface: MCP\n  description: Required for OpenID Connect authentication to the hosted MCP server.\n- scope: profile\n  scheme: mcpOAuth\n  surface: MCP\n  description: Access to the user's profile claims (name, given_name, family_name, picture).\n- scope: email\n  scheme: mcpOAuth\n  surface: MCP\n  description: Access to the user's email and email_verified claims.\n- scope: offline_access\n  scheme: mcpOAuth\n  surface: MCP\n  description: Issue a refresh token so the client can obtain new access tokens without re-prompting the user.\n- scope: translate\n  scheme: apiKeyScopes\n  surface: REST\n  endpoint: POST /api/translate\n\
  \  description: Required to call the image translation endpoint; 10 credits per image.\n  source: https://translateimage.io/translate-api\n- scope: ocr\n  scheme: apiKeyScopes\n  surface: REST\n  endpoint: POST /api/ocr\n  description: Documented as a scoped endpoint on /translate-api; the specific scope string is loaded dynamically by the page.\n  note: documented-but-unnamed\n- scope: image-to-text\n  scheme: apiKeyScopes\n  surface: REST\n  endpoint: POST /api/image-to-text\n  description: Documented as a scoped endpoint on /translate-api; the specific scope string is loaded dynamically by the page.\n  note: documented-but-unnamed\n- scope: remove-text\n  scheme: apiKeyScopes\n  surface: REST\n  endpoint: POST /api/remove-text\n  description: Documented as a scoped endpoint on /translate-api; the specific scope string is loaded dynamically by the page.\n  note: documented-but-unnamed\n"
source_yaml_url: https://artifacts.apis.io/translateimage-io/scopes/translateimage-io-scopes.yml
summary_line: 8 scopes
tags:
- Image Translation
- OCR
- Text Removal
- Machine Translation
- Manga
- Localization
- Chrome Extension
- MCP
- REST API
token_bound: false
token_urls: []
---
