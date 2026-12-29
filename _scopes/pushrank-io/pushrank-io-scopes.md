---
authorization_urls: []
description: ''
docs: https://app.pushrank.io/en/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Pushrank Scopes
name_suffix: OAuth Scopes
note: Scopes listed on the Pushrank connector page and the API & MCP documentation. A token without the required scope gets insufficientScope. mcp:projects:read is named only as a default scope of manual tokens; its description is not published.
oauth_evidence: true
overview: 'Pushrank publishes 13 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pushrank API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pushrank
provider_slug: pushrank-io
schemes: []
scope_count: 13
scope_names:
- mcp:projects:read
- mcp:actions:read
- mcp:actions:write
- mcp:keywords:write
- mcp:articles:generate
- mcp:articles:write
- mcp:articles:publish
- mcp:analysis:run
- mcp:editorial:write
- mcp:integrations:write
- mcp:backlinks:write
- mcp:ai-visibility:write
- offline_access
scopes:
- description: Default scope of a manual token (no further description published).
  flows: []
  scope: mcp:projects:read
- description: Read projects, Search Console data, opportunities, keywords, articles and settings.
  flows: []
  scope: mcp:actions:read
- description: Update opportunity and article statuses, schedule or cancel publications.
  flows: []
  scope: mcp:actions:write
- description: Add keywords or change their status.
  flows: []
  scope: mcp:keywords:write
- description: Start article generation (beyond your monthly quota, raises the AI usage gauge).
  flows: []
  scope: mcp:articles:generate
- description: Edit article content.
  flows: []
  scope: mcp:articles:write
- description: Publish articles to your connected CMS and manage the publishing cadence.
  flows: []
  scope: mcp:articles:publish
- description: Rerun the SEO analysis of a page (raises the AI usage gauge).
  flows: []
  scope: mcp:analysis:run
- description: Edit the business profile and editorial context.
  flows: []
  scope: mcp:editorial:write
- description: Connect or update a CMS.
  flows: []
  scope: mcp:integrations:write
- description: Claim the welcome backlink gift.
  flows: []
  scope: mcp:backlinks:write
- description: Add, remove or reword tracked AI visibility prompts (per the API & MCP documentation).
  flows: []
  scope: mcp:ai-visibility:write
- description: Requesting it returns a 30-day refresh token alongside the 1 h access token.
  flows: []
  scope: offline_access
slug: pushrank-io-scopes
source_filename: pushrank-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://pushrank.io/mcp\ndocs: https://app.pushrank.io/en/docs/mcp\nnote: Scopes listed on the Pushrank connector page and the API & MCP documentation. A token without the required scope gets insufficientScope. mcp:projects:read is named only as a default scope of manual tokens; its description is not published.\nscopes:\n- name: mcp:projects:read\n  description: Default scope of a manual token (no further description published).\n- name: mcp:actions:read\n  description: Read projects, Search Console data, opportunities, keywords, articles and settings.\n- name: mcp:actions:write\n  description: Update opportunity and article statuses, schedule or cancel publications.\n- name: mcp:keywords:write\n  description: Add keywords or change their status.\n- name: mcp:articles:generate\n  description: Start article generation (beyond your monthly quota, raises the AI usage gauge).\n- name: mcp:articles:write\n  description: Edit article\
  \ content.\n- name: mcp:articles:publish\n  description: Publish articles to your connected CMS and manage the publishing cadence.\n- name: mcp:analysis:run\n  description: Rerun the SEO analysis of a page (raises the AI usage gauge).\n- name: mcp:editorial:write\n  description: Edit the business profile and editorial context.\n- name: mcp:integrations:write\n  description: Connect or update a CMS.\n- name: mcp:backlinks:write\n  description: Claim the welcome backlink gift.\n- name: mcp:ai-visibility:write\n  description: Add, remove or reword tracked AI visibility prompts (per the API & MCP documentation).\n- name: offline_access\n  description: Requesting it returns a 30-day refresh token alongside the 1 h access token.\n"
source_yaml_url: https://artifacts.apis.io/pushrank-io/scopes/pushrank-io-scopes.yml
summary_line: 13 scopes
tags:
- Company
- SEO
- AI Visibility
- Content Marketing
- Rank Tracking
- Keyword Research
- MCP
token_bound: false
token_urls: []
---
