---
authorization_urls: []
description: Scopes advertised by the Draftbit MCP server's protected-resource metadata, enriched with the permission-level descriptions on the MCP docs page. The docs describe three consent levels (Read, Build, Publish); only draftbit:build and draftbit:publish appear as Draftbit-specific scopes in the metadata, so the Read level's scope mapping is not published.
docs: https://docs.draftbit.com/features/mcp-server#permission-levels
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Draftbit Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Draftbit publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Draftbit API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Draftbit
provider_slug: draftbit
schemes: []
scope_count: 4
scope_names:
- draftbit:build
- draftbit:publish
- profile
- email
scopes:
- description: Everything in Read, plus change your apps and run the Draftbit agent.
  flows: []
  scope: draftbit:build
- description: Everything in Build, plus publish to the web and app stores, send live updates, and set up custom domains.
  flows: []
  scope: draftbit:publish
- description: Standard OpenID profile scope advertised by the resource metadata.
  flows: []
  scope: profile
- description: Standard OpenID email scope advertised by the resource metadata.
  flows: []
  scope: email
slug: draftbit-scopes
source_filename: draftbit-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://mcp.draftbit.com/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.draftbit.com/features/mcp-server#permission-levels\nname: Draftbit OAuth scopes\ndescription: Scopes advertised by the Draftbit MCP server's protected-resource metadata, enriched with the permission-level descriptions on the MCP docs page. The docs describe three consent levels (Read, Build, Publish); only draftbit:build and draftbit:publish appear as Draftbit-specific scopes in the metadata, so the Read level's scope mapping is not published.\nscopes:\n- name: 'draftbit:build'\n  level: Build\n  description: Everything in Read, plus change your apps and run the Draftbit agent.\n- name: 'draftbit:publish'\n  level: Publish\n  description: Everything in Build, plus publish to the web and app stores, send live updates, and set up custom domains.\n- name: profile\n  description: Standard OpenID profile scope advertised by the resource metadata.\n\
  - name: email\n  description: Standard OpenID email scope advertised by the resource metadata.\npermission_levels:\n- {level: Read, description: 'See your apps, their status, logs and databases, and their code on paid plans.', scope: null}\n- {level: Build, description: 'Everything in Read, plus change your apps and run the Draftbit agent.', scope: 'draftbit:build'}\n- {level: Publish, description: 'Everything in Build, plus publish to the web and app stores, send live updates, and set up custom domains.', scope: 'draftbit:publish'}\nauthorization_server_scopes_supported: [openid, profile, email, public_metadata, private_metadata, offline_access, 'draftbit:build', 'draftbit:publish']\n"
source_yaml_url: https://artifacts.apis.io/draftbit/scopes/draftbit-scopes.yml
summary_line: 4 scopes
tags:
- Company
- AI App Builder
- Low Code
- Mobile Apps
- Web Apps
- Visual Development
- MCP
- Developer Tools
token_bound: false
token_urls: []
---
