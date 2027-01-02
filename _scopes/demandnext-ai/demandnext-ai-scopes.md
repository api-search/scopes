---
authorization_urls: []
description: OAuth scopes for the DemandNext MCP server, as advertised in the authorization-server and protected-resource metadata (scopes_supported) and described in section 15 of the privacy policy.
docs: https://demandnext.ai/privacy
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: DemandNext Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'DemandNext publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the DemandNext API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: DemandNext
provider_slug: demandnext-ai
schemes: []
scope_count: 2
scope_names:
- read
- act
scopes:
- description: Read workspace counts and Operator status, Inbox folder summaries, results figures, People views and person records, Deals rows by stage, Content Plan rows and saved visibility/advertising figures.
  flows: []
  scope: read
- description: Take workspace actions (approve a Content strategy draft, confirm/reject a deal next step, hold or send email cards, publish a saved blog article, pause or resume the workspace) only where the workspace has switched the action on and the user has given separate consent.
  flows: []
  scope: act
slug: demandnext-ai-scopes
source_filename: demandnext-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://app.demandnext.ai/.well-known/oauth-authorization-server\ndocs: https://demandnext.ai/privacy\ndescription: OAuth scopes for the DemandNext MCP server, as advertised in the authorization-server and protected-resource metadata (scopes_supported) and described in section 15 of the privacy policy.\nscopes:\n- name: read\n  description: Read workspace counts and Operator status, Inbox folder summaries, results figures, People views and person records, Deals rows by stage, Content Plan rows and saved visibility/advertising figures.\n  source: https://demandnext.ai/privacy\n- name: act\n  description: Take workspace actions (approve a Content strategy draft, confirm/reject a deal next step, hold or send email cards, publish a saved blog article, pause or resume the workspace) only where the workspace has switched the action on and the user has given separate consent.\n  source: https://demandnext.ai/privacy\n"
source_yaml_url: https://artifacts.apis.io/demandnext-ai/scopes/demandnext-ai-scopes.yml
summary_line: 2 scopes
tags:
- Company
- B2B Lead Generation
- Sales Outreach
- LinkedIn Automation
- Email Outreach
- MCP
- OAuth
- Marketing Automation
token_bound: false
token_urls: []
---
