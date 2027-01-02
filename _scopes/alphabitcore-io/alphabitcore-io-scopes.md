---
authorization_urls: []
description: ''
docs: https://primen.alphabitcore.io/en/security.html
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Prime-N Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Prime-N publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Prime-N API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Prime-N
provider_slug: alphabitcore-io
schemes: []
scope_count: 2
scope_names:
- continuum
- offline_access
scopes:
- description: Access to the Prime-N MCP resource (the only scope the protected-resource metadata lists; also named in the WWW-Authenticate challenge).
  flows: []
  scope: continuum
- description: Refresh-token issuance (listed in authorization-server scopes_supported).
  flows: []
  scope: offline_access
slug: alphabitcore-io-scopes
source_filename: alphabitcore-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://primen.alphabitcore.io/.well-known/oauth-authorization-server\n- https://primen.alphabitcore.io/.well-known/oauth-protected-resource\ndocs: https://primen.alphabitcore.io/en/security.html\nscopes:\n- name: continuum\n  description: Access to the Prime-N MCP resource (the only scope the protected-resource metadata lists; also named in the WWW-Authenticate challenge).\n  evidence: https://primen.alphabitcore.io/.well-known/oauth-protected-resource\n- name: offline_access\n  description: Refresh-token issuance (listed in authorization-server scopes_supported).\n  evidence: https://primen.alphabitcore.io/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/alphabitcore-io/scopes/alphabitcore-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Research
- Citations
- Literature Review
- MCP
- Artificial Intelligence
- Knowledge Management
token_bound: false
token_urls: []
---
