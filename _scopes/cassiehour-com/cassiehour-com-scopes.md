---
authorization_urls: []
description: ''
docs: https://cassiehour.com/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Cassie Hour Scopes
name_suffix: OAuth Scopes
note: scopes_supported in the published authorization-server metadata lists one scope. The OpenAPI declares no oauth2 scheme.
oauth_evidence: true
overview: 'Cassie Hour publishes 1 OAuth 2.0 scope. Scopes are the fine-grained permissions an application requests at authorization time to act against the Cassie Hour API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Cassie Hour
provider_slug: cassiehour-com
schemes: []
scope_count: 1
scope_names:
- cassie:contribute
scopes:
- description: The existing contribution capability used by submit_cassie_note. Does not replace public anonymous access or grant owner, administrator, private manuscript, or raw-audio access.
  flows: []
  scope: cassie:contribute
slug: cassiehour-com-scopes
source_filename: cassiehour-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Cassie Hour OAuth scopes\ngenerated: '2026-11-03'\nmethod: searched\nsource: https://cassiehour.com/.well-known/oauth-authorization-server\ndocs: https://cassiehour.com/auth.md\nnote: scopes_supported in the published authorization-server metadata lists one scope. The OpenAPI declares no oauth2 scheme.\nscopes:\n- name: cassie:contribute\n  description: The existing contribution capability used by submit_cassie_note. Does not replace public anonymous access or grant owner, administrator, private manuscript, or raw-audio access.\n  operations: [submit_cassie_note]\n"
source_yaml_url: https://artifacts.apis.io/cassiehour-com/scopes/cassiehour-com-scopes.yml
summary_line: 1 scope
tags:
- Literature
- Mystery
- Music
- AI Experiment
token_bound: false
token_urls: []
---
