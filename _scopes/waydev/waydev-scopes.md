---
api_specs:
- filename: waydev-openapi-generated.yml
  format: yaml
  label: Waydev API
  slug: waydev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waydev/openapi/_ae-authored/waydev-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.waydev.co/docs/api.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Waydev Scopes
name_suffix: OAuth Scopes
note: These are scopes attached to Waydev API tokens (wdv_), not OAuth 2.0 scopes; Waydev documents no OAuth flow for its API. A token lacking the required scope gets 403 rather than 401.
oauth_evidence: true
overview: 'Waydev publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Waydev API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Waydev
provider_slug: waydev
schemes: []
scope_count: 3
scope_names:
- Admin
- Stats
- Deployments/Incidents
scopes:
- description: Full control over the Waydev workspace. Satisfies the requirement for any endpoint in place of the specific scope.
  flows: []
  scope: Admin
- description: Read access to stats and reporting data. Required to list metrics and retrieve metric data.
  flows: []
  scope: Stats
- description: Access to send deployment and incident data to Waydev. Required to record deployments and incident windows.
  flows: []
  scope: Deployments/Incidents
slug: waydev-scopes
source_filename: waydev-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.waydev.co/docs/api-docs.md\ndocs: https://docs.waydev.co/docs/api.md\nkind: api-token-scopes\nnote: These are scopes attached to Waydev API tokens (wdv_), not OAuth 2.0 scopes; Waydev documents no OAuth flow for its API. A token lacking the required scope gets 403 rather than 401.\nscopes:\n- name: Admin\n  description: Full control over the Waydev workspace. Satisfies the requirement for any endpoint in place of the specific scope.\n- name: Stats\n  description: Read access to stats and reporting data. Required to list metrics and retrieve metric data.\n- name: Deployments/Incidents\n  description: Access to send deployment and incident data to Waydev. Required to record deployments and incident windows.\n"
source_yaml_url: https://artifacts.apis.io/waydev/scopes/waydev-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Engineering Intelligence
- Developer Productivity
- DORA Metrics
- Software Analytics
- AI Adoption
- DevOps
token_bound: false
token_urls: []
---
