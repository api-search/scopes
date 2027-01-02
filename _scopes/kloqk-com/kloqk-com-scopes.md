---
api_specs:
- filename: kloqk-com-openapi.yml
  format: yaml
  label: Kloqk API
  slug: kloqk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kloqk-com/openapi/kloqk-com-openapi.yml
authorization_urls: []
description: ''
docs: https://kloqk.com/developers
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Kloqk Scopes
name_suffix: OAuth Scopes
note: Scopes apply to the MCP connector's OAuth sign-in (authorization_code + refresh_token at https://kloqk.com/oauth/authorize). The REST API uses API keys whose access is Read only or Read + write, with a separate Can see pay flag.
oauth_evidence: true
overview: 'Kloqk publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Kloqk API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Kloqk
provider_slug: kloqk-com
schemes: []
scope_count: 3
scope_names:
- read
- write
- pay
scopes:
- description: View only access (documented as "View only").
  flows: []
  scope: read
- description: View and make changes.
  flows: []
  scope: write
- description: Pay rates and dollar amounts; only the owner can let an app see pay.
  flows: []
  scope: pay
slug: kloqk-com-scopes
source_filename: kloqk-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'name: Kloqk OAuth scopes

  generated: ''2026-12-17''

  method: probed

  source: https://kloqk.com/.well-known/oauth-protected-resource

  docs: https://kloqk.com/developers

  scopes:

  - {name: read, description: View only access (documented as "View only").}

  - {name: write, description: View and make changes.}

  - {name: pay, description: Pay rates and dollar amounts; only the owner can let an app see pay.}

  note: Scopes apply to the MCP connector''s OAuth sign-in (authorization_code + refresh_token at https://kloqk.com/oauth/authorize). The REST API uses API keys whose access is Read only or Read + write, with a separate Can see pay flag.

  '
source_yaml_url: https://artifacts.apis.io/kloqk-com/scopes/kloqk-com-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Time Tracking
- Time Clock
- Timesheets
- Scheduling
- Time Off
- Payroll
- Human Resources
- Workforce Management
- MCP
token_bound: false
token_urls: []
---
