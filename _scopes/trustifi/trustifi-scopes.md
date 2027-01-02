---
authorization_urls: []
description: ''
docs: https://docs.trustifi.com/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Trustifi Scopes
name_suffix: OAuth Scopes
note: OAuth scopes are documented only for the MCP server (https://be.trustifi.com/api/i/v1/mcp). The REST API has no scopes; API key permissions follow the owning user's role (https://docs.trustifi.com/docs/api-key-and-secret).
oauth_evidence: true
overview: 'Trustifi publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Trustifi API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Trustifi
provider_slug: trustifi
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: 'Search and read your Trustifi data: audit logs, quarantine, archive, email trace and the knowledge base.'
  flows: []
  scope: mcp:read
- description: 'Act on your behalf: release or reclassify quarantined emails, change allow/block lists and notification settings, manage Inbound, Outbound, Archive and Account Takeover Protection reviewers, and change admin permissions.'
  flows: []
  scope: mcp:write
slug: trustifi-scopes
source_filename: trustifi-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.trustifi.com/docs/mcp\ndocs: https://docs.trustifi.com/docs/mcp\nnote: OAuth scopes are documented only for the MCP server (https://be.trustifi.com/api/i/v1/mcp). The REST API has no scopes; API key permissions follow the owning user's role (https://docs.trustifi.com/docs/api-key-and-secret).\nscopes:\n- name: mcp:read\n  description: \"Search and read your Trustifi data: audit logs, quarantine, archive, email trace and the knowledge base.\"\n- name: mcp:write\n  description: \"Act on your behalf: release or reclassify quarantined emails, change allow/block lists and notification settings, manage Inbound, Outbound, Archive and Account Takeover Protection reviewers, and change admin permissions.\"\n"
source_yaml_url: https://artifacts.apis.io/trustifi/scopes/trustifi-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Email Security
- Email Encryption
- Phishing Protection
- Data Loss Prevention
- Compliance
- Cybersecurity
token_bound: false
token_urls: []
---
