---
authorization_urls: []
description: ''
docs: https://logistify.ai/plugins/quickbooks-desktop/
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Logistify AI Scopes
name_suffix: OAuth Scopes
note: The mapping of quickbooks.write / unleashed.write to the Allow changes box is an inference from the docs. The provider does not publish a scope reference page.
oauth_evidence: true
overview: 'Logistify AI publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Logistify AI API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Logistify AI
provider_slug: logistify-ai
schemes: []
scope_count: 5
scope_names:
- quickbooks.read
- quickbooks.write
- unleashed.read
- unleashed.write
- offline_access
scopes:
- description: Read access to a connected QuickBooks Desktop company file (the 141 read tools). Description derived from the plugin docs; the metadata lists only the scope name.
  flows: []
  scope: quickbooks.read
- description: Change tools (169 tools that create, edit, void or delete). The docs tie these to the "Allow changes" box ticked at connect time. Voiding and deleting also need the company admin or finance manager role.
  flows: []
  scope: quickbooks.write
- description: Read access to a connected Unleashed account.
  flows: []
  scope: unleashed.read
- description: Create and push sales orders and import Unleashed records into Logistify, with Allow changes ticked.
  flows: []
  scope: unleashed.write
- description: Refresh tokens (standard OIDC scope listed in scopes_supported).
  flows: []
  scope: offline_access
slug: logistify-ai-scopes
source_filename: logistify-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://mcp.logistify.ai/.well-known/oauth-protected-resource/quickbooks-desktop/mcp\n- https://mcp.logistify.ai/.well-known/oauth-protected-resource/unleashed/mcp\ndocs: https://logistify.ai/plugins/quickbooks-desktop/\nscopes:\n- name: quickbooks.read\n  resource: https://mcp.logistify.ai/quickbooks-desktop/mcp\n  description: Read access to a connected QuickBooks Desktop company file (the 141 read tools). Description derived from the plugin docs; the metadata lists only the scope name.\n- name: quickbooks.write\n  resource: https://mcp.logistify.ai/quickbooks-desktop/mcp\n  description: Change tools (169 tools that create, edit, void or delete). The docs tie these to the \"Allow changes\" box ticked at connect time. Voiding and deleting also need the company admin or finance manager role.\n- name: unleashed.read\n  resource: https://mcp.logistify.ai/unleashed/mcp\n  description: Read access to a connected Unleashed account.\n\
  - name: unleashed.write\n  resource: https://mcp.logistify.ai/unleashed/mcp\n  description: Create and push sales orders and import Unleashed records into Logistify, with Allow changes ticked.\n- name: offline_access\n  resource: both\n  description: Refresh tokens (standard OIDC scope listed in scopes_supported).\nnote: The mapping of quickbooks.write / unleashed.write to the Allow changes box is an inference from the docs. The provider does not publish a scope reference page.\n"
source_yaml_url: https://artifacts.apis.io/logistify-ai/scopes/logistify-ai-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Supply Chain
- QuickBooks Desktop
- Accounting
- MCP
- AI Agents
- Order Management
- ERP
token_bound: false
token_urls: []
---
