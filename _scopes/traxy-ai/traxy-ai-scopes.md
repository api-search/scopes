---
api_specs:
- filename: traxy-ai-customer-rest-api-openapi.yml
  format: yaml
  label: traxy Customer REST API
  slug: traxy-ai-customer-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-customer-rest-api-openapi.yml
- filename: traxy-ai-lead-requests-api-openapi.yml
  format: yaml
  label: traxy Lead requests API
  slug: traxy-ai-lead-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-lead-requests-api-openapi.yml
- filename: traxy-ai-mcp-api-openapi.yml
  format: yaml
  label: traxy MCP API
  slug: traxy-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-mcp-api-openapi.yml
- filename: traxy-ai-mcp-oauth-api-openapi.yml
  format: yaml
  label: traxy MCP OAuth API
  slug: traxy-ai-mcp-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-mcp-oauth-api-openapi.yml
- filename: traxy-ai-ordinal-audience-analytics-api-openapi.yml
  format: yaml
  label: traxy Ordinal Audience Analytics API
  slug: traxy-ai-ordinal-audience-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxy-ai/openapi/traxy-ai-ordinal-audience-analytics-api-openapi.yml
authorization_urls:
- https://api.traxy.ai/api/v1/mcp/oauth/authorize
description: ''
docs: https://docs.traxy.ai/api-reference/authentication
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: searched
name: traxy Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'traxy publishes 24 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the traxy API on a user''s behalf.


  Tokens are issued from https://api.traxy.ai/api/v1/mcp/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: traxy
provider_slug: traxy-ai
schemes:
- description: 'Named scopes for the customer API and MCP. REST calls still send a

    bearer API key (`CustomerApiKey`); they do not use this OAuth flow.

    MCP uses the authorization-code flow with PKCE S256. MCP OAuth does

    not offer `conversations:read`.'
  flows:
  - authorizationUrl: https://api.traxy.ai/api/v1/mcp/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://api.traxy.ai/api/v1/mcp/oauth/token
  name: CustomerOAuth
  source: openapi/traxy-ai-openapi.yml
scope_count: 24
scope_names:
- agent:read
- agent:run
- analytics:read
- audience_analytics:read
- audience_analytics:request
- campaigns:send
- campaigns:write
- content:read
- conversations:read
- icp:manage
- icp:read
- integrations:deliver
- integrations:manage
- integrations:read
- leads:contact_enrich
- leads:contact_read
- leads:generate
- leads:manage
- leads:read
- post_qualification:manage
- sync:read
- watchlist:manage
- watchlist:read
- workspace:read
scopes:
- description: Read discovery status, capacity, runs, and candidates.
  flows:
  - authorizationCode
  scope: agent:read
- description: Run discovery and supported campaign, outreach, inbox, memory, and workspace-setting actions.
  flows:
  - authorizationCode
  scope: agent:run
- description: Read aggregate performance and meeting analytics.
  flows:
  - authorizationCode
  scope: analytics:read
- description: Read aggregate audience analytics.
  flows:
  - authorizationCode
  scope: audience_analytics:read
- description: Request audience discovery.
  flows:
  - authorizationCode
  scope: audience_analytics:request
- description: Run a launched campaign, send a one-off message, reply, and handle lead drafts.
  flows:
  - authorizationCode
  scope: campaigns:send
- description: Build campaign drafts. Never launches a campaign.
  flows:
  - authorizationCode
  scope: campaigns:write
- description: Read content feeds.
  flows:
  - authorizationCode
  scope: content:read
- description: API keys only. Read senders and outreach conversations the key creator sees.
  flows:
  - authorizationCode
  scope: conversations:read
- description: Update the active ICP and Signal Brief.
  flows:
  - authorizationCode
  scope: icp:manage
- description: Read active targeting and its history.
  flows:
  - authorizationCode
  scope: icp:read
- description: Request delivery to a selected destination.
  flows:
  - authorizationCode
  scope: integrations:deliver
- description: Manage supported connections, delivery routes, webhook destinations, and integration settings.
  flows:
  - authorizationCode
  scope: integrations:manage
- description: Read integration and delivery state.
  flows:
  - authorizationCode
  scope: integrations:read
- description: Request contact lookups.
  flows:
  - authorizationCode
  scope: leads:contact_enrich
- description: Read saved contact details and profile URLs.
  flows:
  - authorizationCode
  scope: leads:contact_read
- description: Ask for leads for the workspace website and read those requests.
  flows:
  - authorizationCode
  scope: leads:generate
- description: Manage leads, saved views, notes, tags, company research, and supported exports.
  flows:
  - authorizationCode
  scope: leads:manage
- description: Read visible leads and supported meeting records.
  flows:
  - authorizationCode
  scope: leads:read
- description: Request qualification of a specific post.
  flows:
  - authorizationCode
  scope: post_qualification:manage
- description: Read synchronization and qualification status.
  flows:
  - authorizationCode
  scope: sync:read
- description: Manage tracked profiles.
  flows:
  - authorizationCode
  scope: watchlist:manage
- description: Read tracked profiles and summaries.
  flows:
  - authorizationCode
  scope: watchlist:read
- description: Read workspace access, settings, and supported campaign, sender, and inbox information.
  flows:
  - authorizationCode
  scope: workspace:read
slug: traxy-ai-scopes
source_filename: traxy-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.traxy.ai/api-reference/authentication.md\nschemes:\n- name: CustomerOAuth\n  source: openapi/traxy-ai-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.traxy.ai/api/v1/mcp/oauth/authorize\n    tokenUrl: https://api.traxy.ai/api/v1/mcp/oauth/token\n  description: 'Named scopes for the customer API and MCP. REST calls still send a\n\n    bearer API key (`CustomerApiKey`); they do not use this OAuth flow.\n\n    MCP uses the authorization-code flow with PKCE S256. MCP OAuth does\n\n    not offer `conversations:read`.'\nscopes:\n- scope: agent:read\n  description: Read discovery status, capacity, runs, and candidates.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: MCP only\n  docs_description: Read discovery status, capacity, runs and candidates.\n- scope: agent:run\n  description: Run discovery and supported campaign, outreach, inbox,\
  \ memory, and workspace-setting actions.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: MCP only\n  docs_description: Run discovery and supported campaign, outreach, inbox, memory and workspace actions.\n- scope: analytics:read\n  description: Read aggregate performance and meeting analytics.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: Read performance and meeting analytics.\n- scope: audience_analytics:read\n  description: Read aggregate audience analytics.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: Read audience analytics.\n- scope: audience_analytics:request\n  description: Request audience discovery.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: Ask traxy to find a LinkedIn\
  \ post's audience.\n- scope: campaigns:send\n  description: Run a launched campaign, send a one-off message, reply, and handle lead drafts.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: 'With a key: send one-off messages, reply in conversations and stop a lead''s sequences. Over MCP: also approve lead messages and add\n    leads to a launched campaign.'\n- scope: campaigns:write\n  description: Build campaign drafts. Never launches a campaign.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: MCP only\n  docs_description: 'Build campaign drafts: create, change, test and delete a draft, and turn a campaign off. It never launches a campaign.'\n- scope: content:read\n  description: Read content feeds.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: Read the content feed.\n-\
  \ scope: conversations:read\n  description: API keys only. Read senders and outreach conversations the key creator sees.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key only\n  docs_description: Read your senders and the inbox conversations you can see, with their messages.\n- scope: icp:manage\n  description: Update the active ICP and Signal Brief.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: MCP only\n  docs_description: Update the lead criteria and Signal Brief.\n- scope: icp:read\n  description: Read active targeting and its history.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: Read your active ICP (Lead criteria in the app).\n- scope: integrations:deliver\n  description: Request delivery to a selected destination.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n\
  \  availability: MCP only\n  docs_description: Send a lead to a chosen destination.\n- scope: integrations:manage\n  description: Manage supported connections, delivery routes, webhook destinations, and integration settings.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: MCP only\n  docs_description: Manage connections, delivery routes, webhook destinations and integration settings.\n- scope: integrations:read\n  description: Read integration and delivery state.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: Read integration status and lead delivery.\n- scope: leads:contact_enrich\n  description: Request contact lookups.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: MCP only\n  docs_description: Request contact lookups.\n- scope: leads:contact_read\n  description: Read saved contact details and profile URLs.\n\
  \  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: Read saved contact details and profile links.\n- scope: leads:generate\n  description: Ask for leads for the workspace website and read those requests.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: Ask for leads for the workspace's website and read those requests. In limited release. See [Lead requests](https://docs.traxy.ai/api-reference/lead-requests).\n- scope: leads:manage\n  description: Manage leads, saved views, notes, tags, company research, and supported exports.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: Create lead lists, add and remove people and edit the blocklist and do-not-contact list. Over MCP it also covers saved views, notes\n    and tags.\n- scope: leads:read\n\
  \  description: Read visible leads and supported meeting records.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: Read leads, their signals and engagements, lead lists, campaigns, meetings, account summaries, the blocklist and do-not-contact list.\n- scope: post_qualification:manage\n  description: Request qualification of a specific post.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: MCP only\n  docs_description: Request qualification of a specific post.\n- scope: sync:read\n  description: Read synchronization and qualification status.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: Read Watchlist sync status and the latest qualification run.\n- scope: watchlist:manage\n  description: Manage tracked profiles.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n\
  \  availability: MCP only\n  docs_description: Manage tracked people, companies and posts.\n- scope: watchlist:read\n  description: Read tracked profiles and summaries.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: Read tracked people and companies (Watchlist in the app) and their summary.\n- scope: workspace:read\n  description: Read workspace access, settings, and supported campaign, sender, and inbox information.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/traxy-ai-openapi.yml\n  availability: API key and MCP\n  docs_description: Read workspace access, settings and supported campaign, sender and inbox information.\ndocs: https://docs.traxy.ai/api-reference/authentication\nnotes: 'Docs: \"No permission lets a key or an assistant launch a campaign, change billing or change the team.\" REST API keys carry permissions named by\n  these scopes; MCP uses OAuth authorization code with PKCE\
  \ and does not offer conversations:read.'\n"
source_yaml_url: https://artifacts.apis.io/traxy-ai/scopes/traxy-ai-scopes.yml
summary_line: 24 scopes · authorizationCode
tags:
- Company
- Sales
- Lead Generation
- B2B
- LinkedIn
- Outbound
- Prospecting
- MCP
- Artificial Intelligence
token_bound: false
token_urls:
- https://api.traxy.ai/api/v1/mcp/oauth/token
---
