---
api_specs:
- filename: leadcapture-io-openapi-generated.yml
  format: yaml
  label: LeadCapture Data API
  slug: leadcapture-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadcapture-io/openapi/_ae-authored/leadcapture-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://leadcapture.io/mcp/
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: LeadCapture Scopes
name_suffix: OAuth Scopes
note: Scopes from the served protected-resource / authorization-server metadata; descriptions are the labels of the nine API key permissions on leadcapture.io/mcp/.
oauth_evidence: true
overview: 'LeadCapture publishes 9 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the LeadCapture API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: LeadCapture
provider_slug: leadcapture-io
schemes: []
scope_count: 9
scope_names:
- mcp
- funnels:read
- funnels:write
- analytics:read
- integrations:read
- integrations:write
- experiments:read
- experiments:write
- leads:read
scopes:
- description: Agent access (MCP)
  flows: []
  scope: mcp
- description: Read funnels
  flows: []
  scope: funnels:read
- description: Change funnels
  flows: []
  scope: funnels:write
- description: Read analytics
  flows: []
  scope: analytics:read
- description: Read integrations
  flows: []
  scope: integrations:read
- description: Manage integrations
  flows: []
  scope: integrations:write
- description: Read A/B tests
  flows: []
  scope: experiments:read
- description: Manage A/B tests
  flows: []
  scope: experiments:write
- description: Read leads
  flows: []
  scope: leads:read
slug: leadcapture-io-scopes
source_filename: leadcapture-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://my.leadcapture.io/.well-known/oauth-protected-resource\n- https://leadcapture.io/mcp/\ndocs: https://leadcapture.io/mcp/\nscopes:\n- name: mcp\n  description: Agent access (MCP)\n  access: read\n- name: funnels:read\n  description: Read funnels\n  access: read\n- name: funnels:write\n  description: Change funnels\n  access: write\n- name: analytics:read\n  description: Read analytics\n  access: read\n- name: integrations:read\n  description: Read integrations\n  access: read\n- name: integrations:write\n  description: Manage integrations\n  access: write\n- name: experiments:read\n  description: Read A/B tests\n  access: read\n- name: experiments:write\n  description: Manage A/B tests\n  access: write\n- name: leads:read\n  description: Read leads\n  access: read\nnote: Scopes from the served protected-resource / authorization-server metadata; descriptions are the labels of the nine API key permissions on leadcapture.io/mcp/.\n"
source_yaml_url: https://artifacts.apis.io/leadcapture-io/scopes/leadcapture-io-scopes.yml
summary_line: 9 scopes
tags:
- Company
- Lead Generation
- Lead Capture
- Forms
- Funnels
- Landing Pages
- Marketing
- MCP
- Webhook
- Data API
token_bound: false
token_urls: []
---
