---
authorization_urls: []
description: ''
docs: https://duckystocks.ai/en/developers/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Ducky Stocks Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Ducky Stocks publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ducky Stocks API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ducky Stocks
provider_slug: duckystocks-ai
schemes: []
scope_count: 5
scope_names:
- read
- write:watchlist
- write:follows
- write:holdings
- write:alerts
scopes:
- description: Read public research plus member data (watchlist, holdings, followed people, rules, playbooks, whoami).
  flows: []
  scope: read
- description: Add/remove watchlist tickers (ducky_watch, ducky_unwatch).
  flows: []
  scope: write:watchlist
- description: Listed in scopes_supported; the docs do not name which tools require it (skill.md attributes ducky_follow_person to write:alerts).
  flows: []
  scope: write:follows
- description: Merge, replace or remove private self-entered holdings (ducky_set_holdings, ducky_remove_holdings).
  flows: []
  scope: write:holdings
- description: Signal Studio rules, playbooks, confirmed alerts and person follows (ducky_confirm_rule, ducky_delete_rule, ducky_save_playbook, ducky_follow_person).
  flows: []
  scope: write:alerts
slug: duckystocks-ai-scopes
source_filename: duckystocks-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://api.duckystocks.ai/.well-known/oauth-protected-resource\ndocs: https://duckystocks.ai/en/developers/\nscopes:\n- name: read\n  description: Read public research plus member data (watchlist, holdings, followed people, rules, playbooks, whoami).\n- name: write:watchlist\n  description: \"Add/remove watchlist tickers (ducky_watch, ducky_unwatch).\"\n- name: write:follows\n  description: Listed in scopes_supported; the docs do not name which tools require it (skill.md attributes ducky_follow_person to write:alerts).\n- name: write:holdings\n  description: \"Merge, replace or remove private self-entered holdings (ducky_set_holdings, ducky_remove_holdings).\"\n- name: write:alerts\n  description: \"Signal Studio rules, playbooks, confirmed alerts and person follows (ducky_confirm_rule, ducky_delete_rule, ducky_save_playbook, ducky_follow_person).\"\n"
source_yaml_url: https://artifacts.apis.io/duckystocks-ai/scopes/duckystocks-ai-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Stock Market
- Financial Data
- Insider Trading
- SEC Filings
- 13F Holdings
- Investment Research
- MCP
token_bound: false
token_urls: []
---
