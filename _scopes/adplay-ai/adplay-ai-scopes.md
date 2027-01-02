---
authorization_urls: []
description: ''
docs: https://adplay.ai/mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: AdPlay.ai Scopes
name_suffix: OAuth Scopes
note: Scope descriptions for adplay:* are not published as a reference table; the descriptions above restate which server challenges each scope (WWW-Authenticate) and what the connector docs say the permissions control.
oauth_evidence: true
overview: 'AdPlay.ai publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AdPlay.ai API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AdPlay.ai
provider_slug: adplay-ai
schemes: []
scope_count: 7
scope_names:
- adplay:read
- adplay:write
- adplay:ads
- openid
- email
- profile
- offline_access
scopes:
- description: Read access; challenged by both AdPlay Research and AdPlay Maker. The docs say a user can keep the connector to search and read by switching off the rest at consent.
  flows: []
  scope: adplay:read
- description: Write access; challenged by both AdPlay Research and AdPlay Maker (saving notes, assets and made ads).
  flows: []
  scope: adplay:write
- description: Ad-account access; challenged only by AdPlay Research, which launches ads and changes budgets on Meta, TikTok and Google after human approval. The docs say you can also connect without campaign access.
  flows: []
  scope: adplay:ads
- description: OpenID Connect sign-in (advertised by the authorization server).
  flows: []
  scope: openid
- description: Email address claim (advertised by the authorization server).
  flows: []
  scope: email
- description: Profile claims (advertised by the authorization server).
  flows: []
  scope: profile
- description: Refresh tokens (advertised by the authorization server).
  flows: []
  scope: offline_access
slug: adplay-ai-scopes
source_filename: adplay-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://app.adplay.ai/.well-known/oauth-protected-resource\ndocs: https://adplay.ai/mcp\nscopes:\n- name: adplay:read\n  description: Read access; challenged by both AdPlay Research and AdPlay Maker. The docs say a user can keep the connector to search and read by switching off the rest at consent.\n  resources: [https://app.adplay.ai/mcp, https://app.adplay.ai/mcp/maker]\n- name: adplay:write\n  description: Write access; challenged by both AdPlay Research and AdPlay Maker (saving notes, assets and made ads).\n  resources: [https://app.adplay.ai/mcp, https://app.adplay.ai/mcp/maker]\n- name: adplay:ads\n  description: Ad-account access; challenged only by AdPlay Research, which launches ads and changes budgets on Meta, TikTok and Google after human approval. The docs say you can also connect without campaign access.\n  resources: [https://app.adplay.ai/mcp]\n- name: openid\n  description: OpenID Connect sign-in (advertised by\
  \ the authorization server).\n- name: email\n  description: Email address claim (advertised by the authorization server).\n- name: profile\n  description: Profile claims (advertised by the authorization server).\n- name: offline_access\n  description: Refresh tokens (advertised by the authorization server).\nnote: Scope descriptions for adplay:* are not published as a reference table; the descriptions above restate which server challenges each scope (WWW-Authenticate) and what the connector docs say the permissions control.\n"
source_yaml_url: https://artifacts.apis.io/adplay-ai/scopes/adplay-ai-scopes.yml
summary_line: 7 scopes
tags:
- Advertising
- Ad Library
- Competitor Tracking
- AI Ad Generation
- Video Editing
- Marketing
- MCP
- Meta Ads
- TikTok Ads
- Google Ads
token_bound: false
token_urls: []
---
