---
api_specs:
- filename: starsling-openapi-generated.yml
  format: yaml
  label: StarSling API
  slug: starsling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsling/openapi/_ae-authored/starsling-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.starsling.dev/api/credentials#scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: StarSling Scopes
name_suffix: OAuth Scopes
note: Four endpoint groups require a named scope; endpoints not listed need a valid credential but no particular scope.
oauth_evidence: true
overview: 'StarSling publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the StarSling API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: StarSling
provider_slug: starsling
schemes: []
scope_count: 4
scope_names:
- orgs:read
- usage:read
- bill:read
- disks:delete
scopes:
- description: List organizations the caller can reach.
  flows: []
  scope: orgs:read
- description: Read runner-minute and cost attribution.
  flows: []
  scope: usage:read
- description: Read billing snapshots and invoice history.
  flows: []
  scope: bill:read
- description: Delete a repository's StarSling Disk.
  flows: []
  scope: disks:delete
slug: starsling-scopes
source_filename: starsling-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.starsling.dev/api/credentials#scopes\ndocs: https://docs.starsling.dev/api/credentials#scopes\nnote: Four endpoint groups require a named scope; endpoints not listed need a valid credential but no particular scope.\nscopes:\n- name: orgs:read\n  description: List organizations the caller can reach.\n  operations:\n  - GET /api/orgs\n- name: usage:read\n  description: Read runner-minute and cost attribution.\n  operations:\n  - GET /api/usage\n  - GET /api/top\n- name: bill:read\n  description: Read billing snapshots and invoice history.\n  operations:\n  - GET /api/bill\n  - GET /api/bill/history\n- name: disks:delete\n  description: Delete a repository's StarSling Disk.\n  operations:\n  - DELETE /api/disks\n"
source_yaml_url: https://artifacts.apis.io/starsling/scopes/starsling-scopes.yml
summary_line: 4 scopes
tags:
- Company
- CI/CD
- GitHub Actions
- Continuous Integration
- Runners
- DevOps
- Developer Tools
- AI Agents
token_bound: false
token_urls: []
---
