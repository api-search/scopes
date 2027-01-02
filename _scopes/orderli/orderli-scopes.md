---
authorization_urls: []
description: ''
docs: https://orderli.com/en/features/ai-assistant
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Orderli Scopes
name_suffix: OAuth Scopes
note: Scope names from scopes_supported in the protected-resource metadata; descriptions paraphrase the read-only vs make-changes choice described at https://orderli.com/en/features/ai-assistant.
oauth_evidence: true
overview: 'Orderli publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Orderli API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Orderli
provider_slug: orderli
schemes: []
scope_count: 2
scope_names:
- dashboard.read
- dashboard.write
scopes:
- description: Read access to the Orderli dashboard data the signed-in user can see ("only read along").
  flows: []
  scope: dashboard.read
- description: Make changes the signed-in user's dashboard role allows ("also make changes").
  flows: []
  scope: dashboard.write
slug: orderli-scopes
source_filename: orderli-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://mcp.orderli.com/.well-known/oauth-protected-resource/mcp\ndocs: https://orderli.com/en/features/ai-assistant\nscopes:\n- name: dashboard.read\n  description: Read access to the Orderli dashboard data the signed-in user can see (\"only read along\").\n  applies_to: https://mcp.orderli.com/mcp\n- name: dashboard.write\n  description: Make changes the signed-in user's dashboard role allows (\"also make changes\").\n  applies_to: https://mcp.orderli.com/mcp\nnote: Scope names from scopes_supported in the protected-resource metadata; descriptions paraphrase the read-only\n  vs make-changes choice described at https://orderli.com/en/features/ai-assistant.\n"
source_yaml_url: https://artifacts.apis.io/orderli/scopes/orderli-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Hospitality
- Restaurant
- QR Ordering
- Payments
- Point-of-Sale
- MCP
- Webhook
token_bound: false
token_urls: []
---
