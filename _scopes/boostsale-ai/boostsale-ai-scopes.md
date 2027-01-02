---
authorization_urls: []
description: ''
docs: https://boostsale.ai/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Boost Sales AI Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Boost Sales AI publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Boost Sales AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Boost Sales AI
provider_slug: boostsale-ai
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: Look only. Read the workspace details, outreach results, replies, campaigns and suppress list.
  flows: []
  scope: read
- description: Let it make changes. Send replies, mark conversations handled or deals closed, pause and resume campaigns (owners and admins), add to the suppress list.
  flows: []
  scope: write
slug: boostsale-ai-scopes
source_filename: boostsale-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://mcp.boostsale.ai/.well-known/oauth-protected-resource/mcp\n- https://boostsale.ai/mcp\ndocs: https://boostsale.ai/mcp\nscopes:\n- name: read\n  description: Look only. Read the workspace details, outreach results, replies, campaigns and suppress list.\n  evidence: scopes_supported in the protected-resource metadata; the MCP page says users can \"switch off \\\"Let it make changes\\\" when you connect\".\n- name: write\n  description: Let it make changes. Send replies, mark conversations handled or deals closed, pause and resume campaigns (owners and admins), add to the suppress list.\n  evidence: scopes_supported in the protected-resource metadata; \"decide whether the assistant may make changes or only look\".\n"
source_yaml_url: https://artifacts.apis.io/boostsale-ai/scopes/boostsale-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Sales
- Cold Email
- AI SDR
- Email Deliverability
- Lead Generation
- MCP
- B2B
token_bound: false
token_urls: []
---
