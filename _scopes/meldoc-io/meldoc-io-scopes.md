---
api_specs:
- filename: meldoc-io-openapi-generated.yml
  format: yaml
  label: Meldoc REST API
  slug: meldoc-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meldoc-io/openapi/_ae-authored/meldoc-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://meldoc.io/docs/integration-tokens
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Meldoc Scopes
name_suffix: OAuth Scopes
note: Meldoc does not publish OAuth scope strings (its authorization-server metadata lists no scopes_supported). Access is governed by integration-token permission levels, whose API values are recorded here, plus a token scope of Workspace or Selected Projects and a separate Glossary Write toggle.
oauth_evidence: true
overview: 'Meldoc publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Meldoc API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Meldoc
provider_slug: meldoc-io
schemes: []
scope_count: 4
scope_names:
- read
- write
- maintain
- glossary-write
scopes:
- description: View and search documents, drafts included, and comment on them
  flows: []
  scope: read
- description: Read + create and update documents
  flows: []
  scope: write
- description: Write + delete documents and manage project settings
  flows: []
  scope: maintain
- description: Toggle for Write or Write and Delete tokens to create, update, or delete glossary terms; not an API value string.
  flows: []
  scope: glossary-write
slug: meldoc-io-scopes
source_filename: meldoc-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://meldoc.io/docs/integration-tokens\ndocs: https://meldoc.io/docs/integration-tokens\nnote: Meldoc does not publish OAuth scope strings (its authorization-server metadata lists no scopes_supported). Access is governed by integration-token permission levels, whose API values are recorded here, plus a token scope of Workspace or Selected Projects and a separate Glossary Write toggle.\nscopes:\n- name: read\n  label: Read\n  description: View and search documents, drafts included, and comment on them\n- name: write\n  label: Write\n  description: Read + create and update documents\n- name: maintain\n  label: Write and Delete\n  description: Write + delete documents and manage project settings\n- name: glossary-write\n  label: Glossary Write\n  description: Toggle for Write or Write and Delete tokens to create, update, or delete glossary terms; not an API value string.\n  kind: toggle\n"
source_yaml_url: https://artifacts.apis.io/meldoc-io/scopes/meldoc-io-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Documentation
- Docs as Code
- Knowledge Management
- MCP
- Version Control
- Developer Tools
- Technical Writing
token_bound: false
token_urls: []
---
