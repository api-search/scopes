---
authorization_urls: []
description: ''
docs: https://support.heptabase.com/en/articles/12679581-heptabase-mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Heptabase Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Heptabase publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Heptabase API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Heptabase
provider_slug: heptabase
schemes: []
scope_count: 6
scope_names:
- space:read
- space:write
- openid
- profile
- email
- offline_access
scopes:
- description: Read access to the user's Heptabase space. The docs say "A read-only connection can search and read, but cannot change anything."
  flows: []
  scope: space:read
- description: Write access to the user's space. The docs say "To let the assistant make changes, reconnect and grant write access."
  flows: []
  scope: space:write
- description: Standard OIDC scope, listed in /.well-known/openid-configuration scopes_supported only.
  flows: []
  scope: openid
- description: Standard OIDC scope, listed in openid-configuration only.
  flows: []
  scope: profile
- description: Standard OIDC scope, listed in openid-configuration only.
  flows: []
  scope: email
- description: Lets the client obtain a refresh token (refresh_token is listed in grant_types_supported). Listed in openid-configuration only.
  flows: []
  scope: offline_access
slug: heptabase-scopes
source_filename: heptabase-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: https://api.heptabase.com/.well-known/oauth-protected-resource\ndocs: https://support.heptabase.com/en/articles/12679581-heptabase-mcp\nname: Heptabase OAuth scopes\nresource: https://api.heptabase.com/mcp\nscopes:\n- name: space:read\n  description: Read access to the user's Heptabase space. The docs say \"A read-only connection can search and read, but cannot change anything.\"\n- name: space:write\n  description: Write access to the user's space. The docs say \"To let the assistant make changes, reconnect and grant write access.\"\n- name: openid\n  description: Standard OIDC scope, listed in /.well-known/openid-configuration scopes_supported only.\n- name: profile\n  description: Standard OIDC scope, listed in openid-configuration only.\n- name: email\n  description: Standard OIDC scope, listed in openid-configuration only.\n- name: offline_access\n  description: Lets the client obtain a refresh token (refresh_token is listed\
  \ in grant_types_supported). Listed in openid-configuration only.\n"
source_yaml_url: https://artifacts.apis.io/heptabase/scopes/heptabase-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Knowledge Management
- Note Taking
- Whiteboards
- Productivity
- Artificial Intelligence
- MCP
- CLI
token_bound: false
token_urls: []
---
