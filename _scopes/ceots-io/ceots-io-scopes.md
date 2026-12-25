---
authorization_urls: []
description: The connector's OAuth authorization server metadata advertises a single scope. The docs describe permission levels the person picks at sign-in ("look things up only (the default), make changes, publish, or delete"), but publish no scope identifiers for those levels, so none are recorded here beyond the advertised one.
docs: https://connector.ceots.io/llms.txt
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: CEOToolSuite Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'CEOToolSuite publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the CEOToolSuite API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CEOToolSuite
provider_slug: ceots-io
schemes: []
scope_count: 1
scope_names:
- ceots.write
scopes:
- description: Only scope listed in scopes_supported. Its relationship to the documented sign-in permission levels is not stated in the docs.
  flows: []
  scope: ceots.write
slug: ceots-io-scopes
source_filename: ceots-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://connector.ceots.io/.well-known/oauth-authorization-server\ndocs: https://connector.ceots.io/llms.txt\ndescription: The connector's OAuth authorization server metadata advertises a single scope. The docs describe permission\n  levels the person picks at sign-in (\"look things up only (the default), make changes, publish, or delete\"), but publish\n  no scope identifiers for those levels, so none are recorded here beyond the advertised one.\nscopes:\n- name: ceots.write\n  description: Only scope listed in scopes_supported. Its relationship to the documented sign-in permission levels is not\n    stated in the docs.\n  source: https://connector.ceots.io/.well-known/oauth-authorization-server\npermission_levels_documented:\n- look things up only (default)\n- make changes\n- publish\n- delete\n"
source_yaml_url: https://artifacts.apis.io/ceots-io/scopes/ceots-io-scopes.yml
summary_line: 1 scope
tags:
- Company
- Small Business
- Business Operating System
- Websites
- Scheduling
- CRM
- E-Commerce
- MCP
- AI Assistants
token_bound: false
token_urls: []
---
