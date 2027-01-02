---
authorization_urls: []
description: ''
docs: https://www.tributi.com/hazlo-conversando
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Tributi Scopes
name_suffix: OAuth Scopes
note: Scopes advertised by Tributi's MCP authorization-server metadata. The protected-resource document (https://mcp.tributi.com/.well-known/oauth-protected-resource) lists openid, profile and email; offline_access appears only in the authorization-server metadata. These are OpenID Connect identity scopes; Tributi publishes no resource-level permission scopes.
oauth_evidence: true
overview: 'Tributi publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Tributi API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tributi
provider_slug: tributi
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in (standard OIDC scope).
  flows: []
  scope: openid
- description: Basic profile claims (standard OIDC scope).
  flows: []
  scope: profile
- description: Email address claims (standard OIDC scope).
  flows: []
  scope: email
- description: Refresh token issuance (standard OIDC scope).
  flows: []
  scope: offline_access
slug: tributi-scopes
source_filename: tributi-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.tributi.com/.well-known/oauth-authorization-server\ndocs: https://www.tributi.com/hazlo-conversando\nnote: >-\n  Scopes advertised by Tributi's MCP authorization-server metadata. The protected-resource document\n  (https://mcp.tributi.com/.well-known/oauth-protected-resource) lists openid, profile and email;\n  offline_access appears only in the authorization-server metadata. These are OpenID Connect identity\n  scopes; Tributi publishes no resource-level permission scopes.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in (standard OIDC scope).\n  advertised_by: [protected-resource, authorization-server]\n- name: profile\n  description: Basic profile claims (standard OIDC scope).\n  advertised_by: [protected-resource, authorization-server]\n- name: email\n  description: Email address claims (standard OIDC scope).\n  advertised_by: [protected-resource, authorization-server]\n- name: offline_access\n\
  \  description: Refresh token issuance (standard OIDC scope).\n  advertised_by: [authorization-server]\n"
source_yaml_url: https://artifacts.apis.io/tributi/scopes/tributi-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Tax
- Tax Filing
- Personal Finance
- Colombia
- Fintech
- MCP
- AI Agents
token_bound: false
token_urls: []
---
