---
authorization_urls: []
description: ''
docs: https://help.brand.endlss.io/en/articles/15525198-how-to-connect-an-ai-assistant-to-endlss
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Endlss Scopes
name_suffix: OAuth Scopes
note: Scope list read verbatim from the MCP protected-resource metadata and the authorization-server metadata, which list the same set. The help center states the user confirms the scopes being granted at connect time and that available actions depend on the scopes granted.
oauth_evidence: true
overview: 'Endlss publishes 31 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Endlss API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Endlss
provider_slug: endlss-io
schemes: []
scope_count: 31
scope_names:
- sellers:read
- activities:read
- ugc:read
- creators:stream
- creators:search
- orders:read
- analytics:read
- templates:read
- invites:read
- offers:read
- tiers:read
- sequences:read
- messages:read
- conversations:read
- ads:read
- submissions:read
- payouts:read
- promotions:read
- creators:write
- templates:write
- sequences:write
- sellers:write
- tiers:write
- brand-context:write
- promotions:write
- messages:send
- invites:write
- offers:write
- gifts:write
- ads:write
- submissions:write
scopes:
- description: Read access for sellers (scope name as published; descriptions are not published).
  flows: []
  scope: sellers:read
- description: Read access for activities (scope name as published; descriptions are not published).
  flows: []
  scope: activities:read
- description: Read access for ugc (scope name as published; descriptions are not published).
  flows: []
  scope: ugc:read
- description: Stream for creators (scope name as published; descriptions are not published).
  flows: []
  scope: creators:stream
- description: Search for creators (scope name as published; descriptions are not published).
  flows: []
  scope: creators:search
- description: Read access for orders (scope name as published; descriptions are not published).
  flows: []
  scope: orders:read
- description: Read access for analytics (scope name as published; descriptions are not published).
  flows: []
  scope: analytics:read
- description: Read access for templates (scope name as published; descriptions are not published).
  flows: []
  scope: templates:read
- description: Read access for invites (scope name as published; descriptions are not published).
  flows: []
  scope: invites:read
- description: Read access for offers (scope name as published; descriptions are not published).
  flows: []
  scope: offers:read
- description: Read access for tiers (scope name as published; descriptions are not published).
  flows: []
  scope: tiers:read
- description: Read access for sequences (scope name as published; descriptions are not published).
  flows: []
  scope: sequences:read
- description: Read access for messages (scope name as published; descriptions are not published).
  flows: []
  scope: messages:read
- description: Read access for conversations (scope name as published; descriptions are not published).
  flows: []
  scope: conversations:read
- description: Read access for ads (scope name as published; descriptions are not published).
  flows: []
  scope: ads:read
- description: Read access for submissions (scope name as published; descriptions are not published).
  flows: []
  scope: submissions:read
- description: Read access for payouts (scope name as published; descriptions are not published).
  flows: []
  scope: payouts:read
- description: Read access for promotions (scope name as published; descriptions are not published).
  flows: []
  scope: promotions:read
- description: Write access for creators (scope name as published; descriptions are not published).
  flows: []
  scope: creators:write
- description: Write access for templates (scope name as published; descriptions are not published).
  flows: []
  scope: templates:write
- description: Write access for sequences (scope name as published; descriptions are not published).
  flows: []
  scope: sequences:write
- description: Write access for sellers (scope name as published; descriptions are not published).
  flows: []
  scope: sellers:write
- description: Write access for tiers (scope name as published; descriptions are not published).
  flows: []
  scope: tiers:write
- description: Write access for brand-context (scope name as published; descriptions are not published).
  flows: []
  scope: brand-context:write
- description: Write access for promotions (scope name as published; descriptions are not published).
  flows: []
  scope: promotions:write
- description: Send for messages (scope name as published; descriptions are not published).
  flows: []
  scope: messages:send
- description: Write access for invites (scope name as published; descriptions are not published).
  flows: []
  scope: invites:write
- description: Write access for offers (scope name as published; descriptions are not published).
  flows: []
  scope: offers:write
- description: Write access for gifts (scope name as published; descriptions are not published).
  flows: []
  scope: gifts:write
- description: Write access for ads (scope name as published; descriptions are not published).
  flows: []
  scope: ads:write
- description: Write access for submissions (scope name as published; descriptions are not published).
  flows: []
  scope: submissions:write
slug: endlss-io-scopes
source_filename: endlss-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://mcp.endlss.io/.well-known/oauth-protected-resource\n- https://api.endlss.io/.well-known/oauth-authorization-server\ndocs: https://help.brand.endlss.io/en/articles/15525198-how-to-connect-an-ai-assistant-to-endlss\nauthorization_server: https://api.endlss.io\nscopes:\n- name: sellers:read\n  description: Read access for sellers (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: activities:read\n  description: Read access for activities (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: ugc:read\n  description: Read access for ugc (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: creators:stream\n  description: Stream for creators (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: creators:search\n  description:\
  \ Search for creators (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: orders:read\n  description: Read access for orders (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: analytics:read\n  description: Read access for analytics (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: templates:read\n  description: Read access for templates (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: invites:read\n  description: Read access for invites (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: offers:read\n  description: Read access for offers (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: tiers:read\n  description: Read access for tiers (scope name as published; descriptions are\
  \ not published).\n  resource: https://mcp.endlss.io\n- name: sequences:read\n  description: Read access for sequences (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: messages:read\n  description: Read access for messages (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: conversations:read\n  description: Read access for conversations (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: ads:read\n  description: Read access for ads (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: submissions:read\n  description: Read access for submissions (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: payouts:read\n  description: Read access for payouts (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n\
  - name: promotions:read\n  description: Read access for promotions (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: creators:write\n  description: Write access for creators (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: templates:write\n  description: Write access for templates (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: sequences:write\n  description: Write access for sequences (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: sellers:write\n  description: Write access for sellers (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: tiers:write\n  description: Write access for tiers (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: brand-context:write\n  description:\
  \ Write access for brand-context (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: promotions:write\n  description: Write access for promotions (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: messages:send\n  description: Send for messages (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: invites:write\n  description: Write access for invites (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: offers:write\n  description: Write access for offers (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: gifts:write\n  description: Write access for gifts (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\n- name: ads:write\n  description: Write access for ads (scope name as published; descriptions\
  \ are not published).\n  resource: https://mcp.endlss.io\n- name: submissions:write\n  description: Write access for submissions (scope name as published; descriptions are not published).\n  resource: https://mcp.endlss.io\nnote: Scope list read verbatim from the MCP protected-resource metadata and the authorization-server metadata, which list the same set. The help center states the user confirms the scopes being granted at connect time and that available actions depend on the scopes granted.\n"
source_yaml_url: https://artifacts.apis.io/endlss-io/scopes/endlss-io-scopes.yml
summary_line: 31 scopes
tags:
- Company
- Influencer Marketing
- Affiliate Marketing
- Creator Economy
- Shopify
- E-Commerce
- MCP
- OAuth
token_bound: false
token_urls: []
---
