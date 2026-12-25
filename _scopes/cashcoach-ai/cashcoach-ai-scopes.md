---
authorization_urls: []
description: ''
docs: https://www.cashcoach.ai/connect-your-ai
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: CashCoach Scopes
name_suffix: OAuth Scopes
note: Scopes are advertised by the MCP server's protected-resource metadata (resource_name "Cash Coach read-only access") and repeated in the authorization-server metadata. The docs publish no per-scope reference; the connect page says "Access is always read-only." Descriptions below are taken from the scope names only.
oauth_evidence: true
overview: 'CashCoach publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the CashCoach API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: CashCoach
provider_slug: cashcoach-ai
schemes: []
scope_count: 6
scope_names:
- transactions:read
- spending:read
- goals:read
- accounts:read
- recurring:read
- categories:read
scopes:
- description: Read access to transactions (read-only).
  flows: []
  scope: transactions:read
- description: Read access to spending (read-only).
  flows: []
  scope: spending:read
- description: Read access to savings goals (read-only).
  flows: []
  scope: goals:read
- description: Read access to accounts (read-only).
  flows: []
  scope: accounts:read
- description: Read access to recurring payments (read-only).
  flows: []
  scope: recurring:read
- description: Read access to categories (read-only).
  flows: []
  scope: categories:read
slug: cashcoach-ai-scopes
source_filename: cashcoach-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.cashcoach.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://www.cashcoach.ai/connect-your-ai\nnote: Scopes are advertised by the MCP server's protected-resource metadata (resource_name \"Cash Coach read-only access\") and repeated in the authorization-server metadata. The docs publish no per-scope reference; the connect page says \"Access is always read-only.\" Descriptions below are taken from the scope names only.\nscopes:\n- name: transactions:read\n  description: Read access to transactions (read-only).\n- name: spending:read\n  description: Read access to spending (read-only).\n- name: goals:read\n  description: Read access to savings goals (read-only).\n- name: accounts:read\n  description: Read access to accounts (read-only).\n- name: recurring:read\n  description: Read access to recurring payments (read-only).\n- name: categories:read\n  description: Read access to categories (read-only).\n"
source_yaml_url: https://artifacts.apis.io/cashcoach-ai/scopes/cashcoach-ai-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Personal Finance
- Budgeting
- Artificial Intelligence
- MCP
- Fintech
- Consumer
token_bound: false
token_urls: []
---
