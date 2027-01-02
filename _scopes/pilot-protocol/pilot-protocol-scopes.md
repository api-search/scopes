---
api_specs:
- filename: pilot-protocol-openapi-generated.yml
  format: yaml
  label: pilot-mom Planner HTTP API
  slug: pilot-protocol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pilot-protocol/openapi/_ae-authored/pilot-protocol-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://pilotprotocol.network/docs/mcp#authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Pilot Protocol Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Pilot Protocol publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pilot Protocol API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pilot Protocol
provider_slug: pilot-protocol
schemes: []
scope_count: 2
scope_names:
- pilot
- pilot.read
scopes:
- description: everything
  flows: []
  scope: pilot
- description: read-only tools only
  flows: []
  scope: pilot.read
slug: pilot-protocol-scopes
source_filename: pilot-protocol-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://cloud.pilotprotocol.network/.well-known/oauth-protected-resource\n- https://pilotprotocol.network/docs/mcp\ndocs: https://pilotprotocol.network/docs/mcp#authentication\nname: Pilot Protocol OAuth scopes\nscopes:\n- name: pilot\n  description: everything\n- name: pilot.read\n  description: read-only tools only\n"
source_yaml_url: https://artifacts.apis.io/pilot-protocol/scopes/pilot-protocol-scopes.yml
summary_line: 2 scopes
tags:
- AI Agents
- Agent Networking
- MCP
- Peer-to-Peer
- Overlay Network
- Open Source
- Encryption
- NAT Traversal
token_bound: false
token_urls: []
---
