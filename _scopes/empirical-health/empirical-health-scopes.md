---
authorization_urls: []
description: ''
docs: https://github.com/EmpiricalHealth/EmpiricalMcp/blob/main/docs/authorization.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Empirical Health Scopes
name_suffix: OAuth Scopes
note: Write scope does not imply read scope. Omitting scope uses the registered scope set.
oauth_evidence: true
overview: 'Empirical Health publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Empirical Health API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Empirical Health
provider_slug: empirical-health
schemes: []
scope_count: 2
scope_names:
- commerce:read
- commerce:write
scopes:
- description: Membership, appointment search, purchases, appointment listing
  flows: []
  scope: commerce:read
- description: Checkout creation, intake preparation, booking, cancellation
  flows: []
  scope: commerce:write
slug: empirical-health-scopes
source_filename: empirical-health-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://github.com/EmpiricalHealth/EmpiricalMcp/blob/main/docs/authorization.md\ndocs: https://github.com/EmpiricalHealth/EmpiricalMcp/blob/main/docs/authorization.md\nscopes:\n- name: commerce:read\n  description: Membership, appointment search, purchases, appointment listing\n- name: commerce:write\n  description: Checkout creation, intake preparation, booking, cancellation\nnote: Write scope does not imply read scope. Omitting scope uses the registered scope set.\n"
source_yaml_url: https://artifacts.apis.io/empirical-health/scopes/empirical-health-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Healthcare
- Heart Health
- Preventive Care
- Blood Testing
- Biomarkers
- Digital Health
- MCP
token_bound: false
token_urls: []
---
