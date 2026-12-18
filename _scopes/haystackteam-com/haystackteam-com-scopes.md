---
authorization_urls: []
description: ''
docs: https://support.haystackteam.com/en/connecting-haystack-to-custom-mcp-connectors-via-oauth-2.0
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Haystack Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Haystack publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Haystack API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Haystack
provider_slug: haystackteam-com
schemes: []
scope_count: 2
scope_names:
- haystack.search
- haystack.write
scopes:
- description: Search only (read-only MCP search tools).
  flows: []
  scope: haystack.search
- description: Used together with haystack.search ('haystack.search haystack.write') to also create posts and pages.
  flows: []
  scope: haystack.write
slug: haystackteam-com-scopes
source_filename: haystackteam-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://support.haystackteam.com/en/connecting-haystack-to-custom-mcp-connectors-via-oauth-2.0\ndocs: https://support.haystackteam.com/en/connecting-haystack-to-custom-mcp-connectors-via-oauth-2.0\napi: haystackteam-com:haystack-mcp\nscopes:\n- name: haystack.search\n  description: Search only (read-only MCP search tools).\n- name: haystack.write\n  description: \"Used together with haystack.search ('haystack.search haystack.write') to also create posts and pages.\"\n"
source_yaml_url: https://artifacts.apis.io/haystackteam-com/scopes/haystackteam-com-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Intranet
- Internal Communications
- Employee Experience
- Knowledge Management
- Employee Directory
- HR Technology
token_bound: false
token_urls: []
---
