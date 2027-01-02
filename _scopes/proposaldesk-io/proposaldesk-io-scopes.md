---
authorization_urls: []
description: ''
docs: https://proposaldesk.io/connect-ai
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ProposalDesk Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'ProposalDesk publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ProposalDesk API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ProposalDesk
provider_slug: proposaldesk-io
schemes: []
scope_count: 2
scope_names:
- proposaldesk:read
- proposaldesk:write
scopes:
- description: 'Look things up only: the app reads your data and changes nothing.'
  flows: []
  scope: proposaldesk:read
- description: Look things up and work in my account; further limited by per-app levels (Edit drafts and records, Send to clients, Money) chosen on the consent screen.
  flows: []
  scope: proposaldesk:write
slug: proposaldesk-io-scopes
source_filename: proposaldesk-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.proposaldesk.io/.well-known/oauth-protected-resource\n- https://proposaldesk.io/connect-ai\ndocs: https://proposaldesk.io/connect-ai\nscopes:\n- name: proposaldesk:read\n  description: 'Look things up only: the app reads your data and changes nothing.'\n- name: proposaldesk:write\n  description: Look things up and work in my account; further limited by per-app levels (Edit drafts and records, Send to clients, Money) chosen on the consent screen.\npermission_levels:\n- level: Look things up\n  default: Always on\n- level: Edit drafts and records\n  default: 'On'\n- level: Send to clients\n  default: 'On'\n- level: Money\n  default: 'Off'\n"
source_yaml_url: https://artifacts.apis.io/proposaldesk-io/scopes/proposaldesk-io-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Proposals
- Contracts
- Invoicing
- Freelancers
- Agencies
- MCP
- AI Connectors
token_bound: false
token_urls: []
---
