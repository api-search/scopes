---
api_specs:
- filename: orbitfs-io-openapi-generated.yml
  format: yaml
  label: Orbit S3-Compatible API
  slug: orbit-s3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orbitfs-io/openapi/_ae-authored/orbitfs-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://docs.orbitfs.io/guides/agents
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Orbit Scopes
name_suffix: OAuth Scopes
note: Orbit publishes no OAuth scope strings (its authorization-server metadata has no scopes_supported). Access for an MCP connection is chosen on a consent page; these are those documented grants, recorded by their published labels.
oauth_evidence: true
overview: 'Orbit publishes 6 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Orbit API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Orbit
provider_slug: orbitfs-io
schemes: []
scope_count: 6
scope_names:
- Can view
- Can edit
- Every drive
- Only these drives
- May create and copy drives
- May delete drives
scopes:
- description: List, read and search the drives it can reach, and read file history.
  flows: []
  scope: Can view
- description: Also add, change, move and delete files, restore versions, create checkpoints, merge and undo changes.
  flows: []
  scope: Can edit
- description: Reach current drives and drives added to the workspace later.
  flows: []
  scope: Every drive
- description: Reach only the drives you select.
  flows: []
  scope: Only these drives
- description: Create empty drives and fork drives it can read. This needs Can edit and an owner or admin role.
  flows: []
  scope: May create and copy drives
- description: Delete a drive, and list or restore deleted drives. This needs May create and copy drives.
  flows: []
  scope: May delete drives
slug: orbitfs-io-scopes
source_filename: orbitfs-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.orbitfs.io/guides/agents#what-you-approve\ndocs: https://docs.orbitfs.io/guides/agents\nnote: Orbit publishes no OAuth scope strings (its authorization-server metadata has no scopes_supported). Access\n  for an MCP connection is chosen on a consent page; these are those documented grants, recorded by their published\n  labels.\nscopes:\n- name: Can view\n  description: List, read and search the drives it can reach, and read file history.\n- name: Can edit\n  description: Also add, change, move and delete files, restore versions, create checkpoints, merge and undo changes.\n- name: Every drive\n  description: Reach current drives and drives added to the workspace later.\n- name: Only these drives\n  description: Reach only the drives you select.\n- name: May create and copy drives\n  description: Create empty drives and fork drives it can read. This needs Can edit and an owner or admin role.\n- name: May delete\
  \ drives\n  description: Delete a drive, and list or restore deleted drives. This needs May create and copy drives.\naccess_key_levels:\n  source: https://docs.orbitfs.io/start/access-keys\n  values:\n  - read\n  - write\n  - admin\n"
source_yaml_url: https://artifacts.apis.io/orbitfs-io/scopes/orbitfs-io-scopes.yml
summary_line: 6 scopes
tags:
- Company
- Cloud Storage
- File Storage
- S3 Compatible
- MCP
- AI Agents
- Version Control
token_bound: false
token_urls: []
---
