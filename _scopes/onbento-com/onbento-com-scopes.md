---
authorization_urls: []
description: ''
docs: https://www.onbento.com/connector
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Bento Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Bento publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Bento API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Bento
provider_slug: onbento-com
schemes: []
scope_count: 2
scope_names:
- read
- write
scopes:
- description: Read the Bento account (advertised in scopes_supported of the protected-resource metadata; the connector page says the user allows the assistant to "read and make changes to your Bento account").
  flows: []
  scope: read
- description: Make changes to the Bento account, such as saving templates, sending pitches and launching campaigns (advertised in scopes_supported).
  flows: []
  scope: write
slug: onbento-com-scopes
source_filename: onbento-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://app.onbento.com/.well-known/oauth-protected-resource\n- https://www.onbento.com/connector\ndocs: https://www.onbento.com/connector\nscopes:\n- name: read\n  description: Read the Bento account (advertised in scopes_supported of the protected-resource metadata; the connector page says the user allows the assistant to \"read and make changes to your Bento account\").\n- name: write\n  description: Make changes to the Bento account, such as saving templates, sending pitches and launching campaigns (advertised in scopes_supported).\n"
source_yaml_url: https://artifacts.apis.io/onbento-com/scopes/onbento-com-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Creator Economy
- Influencer Marketing
- Email Outreach
- Artificial Intelligence
- MCP
- Brand Partnerships
token_bound: false
token_urls: []
---
