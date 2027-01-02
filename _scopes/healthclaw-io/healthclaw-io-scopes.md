---
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: HealthClaw Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'HealthClaw publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the HealthClaw API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: HealthClaw
provider_slug: healthclaw-io
schemes: []
scope_count: 7
scope_names:
- fhir.read
- fhir.write
- context.read
- context.write
- audit.read
- smart/patient/*.read
- smart/patient/*.write
scopes:
- description: ''
  flows: []
  scope: fhir.read
- description: ''
  flows: []
  scope: fhir.write
- description: ''
  flows: []
  scope: context.read
- description: ''
  flows: []
  scope: context.write
- description: ''
  flows: []
  scope: audit.read
- description: ''
  flows: []
  scope: smart/patient/*.read
- description: ''
  flows: []
  scope: smart/patient/*.write
slug: healthclaw-io-scopes
source_filename: healthclaw-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://healthclaw.io/r6/fhir/.well-known/smart-configuration\nscopes:\n- name: fhir.read\n- name: fhir.write\n- name: context.read\n- name: context.write\n- name: audit.read\n- name: smart/patient/*.read\n- name: smart/patient/*.write\nmcp_extension_scopes:\n  source: MCP initialize capabilities.extensions[\"ai.promptopinion/fhir-context\"] on the demo remote\n  scopes:\n  - name: patient/*.read\n    required: true\n  - name: patient/*.write\n    required: false\n  - name: offline_access\n    required: false\n"
source_yaml_url: https://artifacts.apis.io/healthclaw-io/scopes/healthclaw-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Healthcare
- FHIR
- MCP
- AI Agents
- Guardrails
- PHI Redaction
- SMART on FHIR
- Open Source
- Audit
token_bound: false
token_urls: []
---
