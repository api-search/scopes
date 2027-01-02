---
api_specs:
- filename: traxer-ai-diagnostics-api-openapi.yml
  format: yaml
  label: Traxer Diagnostics API
  slug: traxer-ai-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-diagnostics-api-openapi.yml
- filename: traxer-ai-fitment-api-openapi.yml
  format: yaml
  label: Traxer Fitment API
  slug: traxer-ai-fitment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-fitment-api-openapi.yml
- filename: traxer-ai-identity-api-openapi.yml
  format: yaml
  label: Traxer Identity API
  slug: traxer-ai-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-identity-api-openapi.yml
- filename: traxer-ai-machines-api-openapi.yml
  format: yaml
  label: Traxer Machines API
  slug: traxer-ai-machines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-machines-api-openapi.yml
- filename: traxer-ai-manuals-api-openapi.yml
  format: yaml
  label: Traxer Manuals API
  slug: traxer-ai-manuals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traxer-ai/openapi/traxer-ai-manuals-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.traxer.ai/developers
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Traxer Scopes
name_suffix: OAuth Scopes
note: Scopes are attached to bearer API keys (not an OAuth2 flow); the protected-resource metadata lists them under scopes_supported. All tiers include all scopes.
oauth_evidence: true
overview: 'Traxer publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Traxer API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Traxer
provider_slug: traxer-ai
schemes: []
scope_count: 8
scope_names:
- identity:read
- specs:read
- maintenance:read
- fitment:read
- recalls:read
- manuals:read
- diagnostics:read
- provenance:urls
scopes:
- description: Grants resolvePowersportsMachine / resolve_powersports_machine
  flows: []
  scope: identity:read
- description: Grants getVerifiedMachineSpecs / get_verified_machine_specs
  flows: []
  scope: specs:read
- description: Grants getOemMaintenanceSchedule / get_oem_maintenance_schedule
  flows: []
  scope: maintenance:read
- description: Grants verifyConsumableAndBeltFitment / verify_consumable_and_belt_fitment
  flows: []
  scope: fitment:read
- description: Grants checkMachineRecalls / check_machine_recalls
  flows: []
  scope: recalls:read
- description: Grants retrieveOemManualPassages / retrieve_oem_manual_passages
  flows: []
  scope: manuals:read
- description: Grants triagePowersportsSymptom, diagnoseVehicleIssue
  flows: []
  scope: diagnostics:read
- description: Grants include provenance URLs in responses
  flows: []
  scope: provenance:urls
slug: traxer-ai-scopes
source_filename: traxer-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Traxer API key scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://www.traxer.ai/.well-known/oauth-protected-resource; https://www.traxer.ai/.well-known/mcp.json\ndocs: https://www.traxer.ai/developers\nnote: Scopes are attached to bearer API keys (not an OAuth2 flow); the protected-resource metadata lists them under scopes_supported. All tiers include all scopes.\nscopes:\n- name: identity:read\n  description: Grants resolvePowersportsMachine / resolve_powersports_machine\n- name: specs:read\n  description: Grants getVerifiedMachineSpecs / get_verified_machine_specs\n- name: maintenance:read\n  description: Grants getOemMaintenanceSchedule / get_oem_maintenance_schedule\n- name: fitment:read\n  description: Grants verifyConsumableAndBeltFitment / verify_consumable_and_belt_fitment\n- name: recalls:read\n  description: Grants checkMachineRecalls / check_machine_recalls\n- name: manuals:read\n  description: Grants retrieveOemManualPassages / retrieve_oem_manual_passages\n\
  - name: diagnostics:read\n  description: Grants triagePowersportsSymptom, diagnoseVehicleIssue\n- name: provenance:urls\n  description: Grants include provenance URLs in responses\n"
source_yaml_url: https://artifacts.apis.io/traxer-ai/scopes/traxer-ai-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Power-Sports
- Automotive
- Vehicle Data
- Diagnostics
- Recalls
- MCP
- AI Agents
token_bound: false
token_urls: []
---
