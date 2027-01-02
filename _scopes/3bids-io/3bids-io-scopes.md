---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: 3Bids Scopes
name_suffix: OAuth Scopes
note: The MCP README says tools are scoped by role and permission inside the workspace; no fine-grained OAuth scopes are published.
oauth_evidence: true
overview: '3Bids publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the 3Bids API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: 3Bids
provider_slug: 3bids-io
schemes: []
scope_count: 6
scope_names:
- openid
- email
- offline_access
- profile
- public_metadata
- private_metadata
scopes:
- description: ''
  flows: []
  scope: openid
- description: ''
  flows: []
  scope: email
- description: ''
  flows: []
  scope: offline_access
- description: ''
  flows: []
  scope: profile
- description: ''
  flows: []
  scope: public_metadata
- description: ''
  flows: []
  scope: private_metadata
slug: 3bids-io-scopes
source_filename: 3bids-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.3bids.io/.well-known/oauth-protected-resource\n- https://clerk.3bids.io/.well-known/oauth-authorization-server\nname: 3Bids OAuth scopes\nscopes:\n- {name: openid, resource: https://mcp.3bids.io/mcp, note: advertised in protected-resource scopes_supported}\n- {name: email, resource: https://mcp.3bids.io/mcp, note: advertised in protected-resource scopes_supported}\n- {name: offline_access, resource: https://mcp.3bids.io/mcp, note: advertised in protected-resource scopes_supported}\n- {name: profile, note: advertised by the Clerk authorization server only}\n- {name: public_metadata, note: advertised by the Clerk authorization server only}\n- {name: private_metadata, note: advertised by the Clerk authorization server only}\nnote: The MCP README says tools are scoped by role and permission inside the workspace; no fine-grained OAuth scopes\n  are published.\n"
source_yaml_url: https://artifacts.apis.io/3bids-io/scopes/3bids-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Contractors
- Home Services
- Field Service Management
- CRM
- Dispatch
- MCP
token_bound: false
token_urls: []
---
