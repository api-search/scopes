---
api_specs:
- filename: productbridge-io-openapi-generated.yml
  format: yaml
  label: ProductBridge API
  slug: productbridge-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/productbridge-io/openapi/_ae-authored/productbridge-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.productbridge.io/integrations/ai-assistants/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ProductBridge Scopes
name_suffix: OAuth Scopes
note: The REST API has no OAuth scopes (single body api_key). Dashboard role permissions such as api_key:view, api_key:manage, webhook:view, webhook:manage, mcp:view and mcp:manage govern who can see credentials; they are not OAuth scopes.
oauth_evidence: true
overview: 'ProductBridge publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the ProductBridge API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ProductBridge
provider_slug: productbridge-io
schemes: []
scope_count: 1
scope_names:
- mcp:tools
scopes:
- description: Scope issued to OAuth 2.1 MCP clients; listed in scopes_supported of https://mcp.productbridge.io/.well-known/oauth-protected-resource (HTTP 200, 2026-12-25).
  flows: []
  scope: mcp:tools
slug: productbridge-io-scopes
source_filename: productbridge-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.productbridge.io/integrations/ai-assistants/mcp-server\n- https://mcp.productbridge.io/.well-known/oauth-protected-resource\ndocs: https://docs.productbridge.io/integrations/ai-assistants/mcp-server\nscopes:\n- name: mcp:tools\n  surface: MCP server\n  description: Scope issued to OAuth 2.1 MCP clients; listed in scopes_supported of https://mcp.productbridge.io/.well-known/oauth-protected-resource (HTTP 200, 2026-12-25).\nnote: The REST API has no OAuth scopes (single body api_key). Dashboard role permissions such as api_key:view, api_key:manage, webhook:view, webhook:manage, mcp:view and mcp:manage govern who can see credentials; they are not OAuth scopes.\n"
source_yaml_url: https://artifacts.apis.io/productbridge-io/scopes/productbridge-io-scopes.yml
summary_line: 1 scope
tags:
- Customer Feedback
- Product Management
- Customer Service
- Roadmaps
- Changelog
- Surveys
- Help Center
- Webhook
- MCP
- Artificial Intelligence
token_bound: false
token_urls: []
---
