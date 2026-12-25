---
authorization_urls: []
description: ''
docs: https://api.mandible.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Mandible Scopes
name_suffix: OAuth Scopes
note: The six resource scopes are listed in https://api.mandible.io/.well-known/oauth-protected-resource; the authorization server additionally advertises profile, email and offline_access. Every scope is read-only.
oauth_evidence: true
overview: 'Mandible publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Mandible API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Mandible
provider_slug: mandible-io
schemes: []
scope_count: 6
scope_names:
- cases:read
- spaces:read
- profile:read
- org:read
- credentials:read
- files:read
scopes:
- description: Read your cases and case notes
  flows: []
  scope: cases:read
- description: See the spaces you belong to, their events, and colleagues who have chosen to be discoverable
  flows: []
  scope: spaces:read
- description: Read your profile, credentials, memberships and schedule
  flows: []
  scope: profile:read
- description: See rosters (names and roles), member counts and events for the spaces you administer
  flows: []
  scope: org:read
- description: Read your licenses, certifications and CE hours, and whether you are ready to renew. License numbers are shown as the last four digits only. If you run a practice, also see when the staff who chose to share with it have credentials expiring
  flows: []
  scope: credentials:read
- description: See the list of your Files (titles, types and dates). Not what is inside them
  flows: []
  scope: files:read
slug: mandible-io-scopes
source_filename: mandible-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-12-25''

  method: searched

  source: https://api.mandible.io/docs/mcp

  docs: https://api.mandible.io/docs/mcp

  scopes:

  - {name: ''cases:read'', description: Read your cases and case notes, tools: [list_my_cases, get_case, search_cdt_codes]}

  - {name: ''spaces:read'', description: ''See the spaces you belong to, their events, and colleagues who have chosen to be discoverable'', tools: [list_my_spaces, get_space, list_events, find_colleagues]}

  - {name: ''profile:read'', description: ''Read your profile, credentials, memberships and schedule'', tools: [get_my_profile, list_my_credentials, list_my_memberships, get_competency_progress, lookup_npi]}

  - {name: ''org:read'', description: ''See rosters (names and roles), member counts and events for the spaces you administer'', tools: [list_spaces_i_administer, get_space_roster]}

  - {name: ''credentials:read'', description: ''Read your licenses, certifications and CE hours, and whether you are ready to renew. License numbers are shown as the last four digits only. If you run a practice, also see when the staff who chose to share with it have credentials expiring'', tools: [get_renewal_readiness, list_expiring_credentials, get_ce_summary, list_ce_entries, export_ce_transcript]}

  - {name: ''files:read'', description: ''See the list of your Files (titles, types and dates). Not what is inside them'', tools: [list_my_files]}

  additional_authorization_server_scopes: [profile, email, offline_access]

  note: The six resource scopes are listed in https://api.mandible.io/.well-known/oauth-protected-resource; the authorization server additionally advertises profile, email and offline_access. Every scope is read-only.

  '
source_yaml_url: https://artifacts.apis.io/mandible-io/scopes/mandible-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Dental
- Healthcare
- Continuing Education
- Credentialing
- Professional Network
- Artificial Intelligence
- Model Context Protocol
token_bound: false
token_urls: []
---
