---
authorization_urls: []
description: ''
docs: https://www.estuarinemapping.io/agents.md
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Estuarine mapping Scopes
name_suffix: OAuth Scopes
note: No OpenAPI exists; scopes come from the authorization-server and protected-resource metadata. The resource (MCP server) advertises scopes_supported [maps].
oauth_evidence: true
overview: 'Estuarine mapping publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Estuarine mapping API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Estuarine mapping
provider_slug: estuarinemapping-io
schemes: []
scope_count: 3
scope_names:
- maps
- openid
- offline_access
scopes:
- description: Lets a connected AI work with the person's account maps. Ticking Read my maps as you connect lets your AI read your maps, Change my maps lets it change them too. Read my maps, and Change my maps with it, also turns off after 30 days without use.
  flows: []
  scope: maps
- description: OpenID Connect sign-in (authorization-server metadata).
  flows: []
  scope: openid
- description: Refresh tokens (authorization-server metadata).
  flows: []
  scope: offline_access
slug: estuarinemapping-io-scopes
source_filename: estuarinemapping-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Estuarine mapping OAuth scopes\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://www.estuarinemapping.io/.well-known/oauth-authorization-server\ndocs: https://www.estuarinemapping.io/agents.md\nnote: No OpenAPI exists; scopes come from the authorization-server and protected-resource metadata. The resource (MCP server) advertises scopes_supported [maps].\nscopes:\n- name: maps\n  description: Lets a connected AI work with the person's account maps. Ticking Read my maps as you connect lets your AI read your maps, Change my maps lets it change them too. Read my maps, and Change my maps with it, also turns off after 30 days without use.\n  resource: https://www.estuarinemapping.io\n  tools: [list_my_maps, open_map, change_map, draw_map]\n- name: openid\n  description: OpenID Connect sign-in (authorization-server metadata).\n- name: offline_access\n  description: Refresh tokens (authorization-server metadata).\n"
source_yaml_url: https://artifacts.apis.io/estuarinemapping-io/scopes/estuarinemapping-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Estuarine Mapping
- Mapping
- Collaboration
- Visualization
- MCP
- Cynefin
token_bound: false
token_urls: []
---
