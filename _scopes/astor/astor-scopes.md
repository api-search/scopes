---
authorization_urls: []
description: ''
docs: https://www.astor.app/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Astor Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Astor publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Astor API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Astor
provider_slug: astor
schemes: []
scope_count: 4
scope_names:
- openid
- astor:read
- astor:write
- offline_access
scopes:
- description: OpenID Connect sign-in (the user signs in with the email or phone number used for Astor).
  flows: []
  scope: openid
- description: Read lets the assistant see your accounts, holdings, activity, research and Astor's updates, and ask Astor questions.
  flows: []
  scope: astor:read
- description: Update your accounts also lets it create manually tracked accounts, change their holdings, and create a link for you to connect new accounts. It can't change accounts that sync from your bank or brokerage.
  flows: []
  scope: astor:write
- description: Refresh-token access (standard OIDC scope, advertised in scopes_supported).
  flows: []
  scope: offline_access
slug: astor-scopes
source_filename: astor-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: probed\nsource: https://mcp.astor.app/.well-known/oauth-protected-resource\ndocs: https://www.astor.app/docs/mcp\nname: Astor OAuth scopes\nauthorization_servers:\n  - https://clerk.astor.app\nscopes:\n  - name: openid\n    description: OpenID Connect sign-in (the user signs in with the email or phone number used for Astor).\n  - name: astor:read\n    description: \"Read lets the assistant see your accounts, holdings, activity, research and Astor's updates, and ask Astor questions.\"\n    source: https://www.astor.app/docs/mcp\n  - name: astor:write\n    description: \"Update your accounts also lets it create manually tracked accounts, change their holdings, and create a link for you to connect new accounts. It can't change accounts that sync from your bank or brokerage.\"\n    source: https://www.astor.app/docs/mcp\n    note: Mapping of astor:write to the documented \"Update your accounts\" permission is by name; the docs do not print the scope\
  \ string beside the permission.\n  - name: offline_access\n    description: Refresh-token access (standard OIDC scope, advertised in scopes_supported).\n"
source_yaml_url: https://artifacts.apis.io/astor/scopes/astor-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Investing
- Personal Finance
- Wealth Management
- AI Agents
- MCP
- Portfolio Analytics
- Fintech
token_bound: false
token_urls: []
---
