---
api_specs:
- filename: computeportal-io-catalog-api-openapi.yml
  format: yaml
  label: ComputePortal Catalog API
  slug: computeportal-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-catalog-api-openapi.yml
- filename: computeportal-io-health-api-openapi.yml
  format: yaml
  label: ComputePortal Health API
  slug: computeportal-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-health-api-openapi.yml
- filename: computeportal-io-metrics-api-openapi.yml
  format: yaml
  label: ComputePortal Metrics API
  slug: computeportal-io-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-metrics-api-openapi.yml
- filename: computeportal-io-services-api-openapi.yml
  format: yaml
  label: ComputePortal Services API
  slug: computeportal-io-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-services-api-openapi.yml
- filename: computeportal-io-users-api-openapi.yml
  format: yaml
  label: ComputePortal Users API
  slug: computeportal-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-users-api-openapi.yml
- filename: computeportal-io-x402-api-openapi.yml
  format: yaml
  label: ComputePortal X402 API
  slug: computeportal-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/computeportal-io/openapi/computeportal-io-x402-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.computeportal.io/mcp-server.html
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: ComputePortal Scopes
name_suffix: OAuth Scopes
note: The docs list service.* scopes followed by an ellipsis, so the service.* list is not exhaustive.
oauth_evidence: true
overview: 'ComputePortal publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the ComputePortal API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: ComputePortal
provider_slug: computeportal-io
schemes: []
scope_count: 7
scope_names:
- mcp.read
- mcp.provision
- mcp.destroy
- mcp.billing
- service.read
- service.update
- service.destroy
scopes:
- description: Read-only MCP tools (catalog, service list/status/logs, domain list, GPU/node/region list).
  flows: []
  scope: mcp.read
- description: Mutating MCP tools that create or change resources (cp_deploy, cp_scale, cp_env_set, cp_db_create, cp_domain_add, cp_gpu_reserve, cp_gpu_run, cp_sandbox_create, cp_sandbox_exec).
  flows: []
  scope: mcp.provision
- description: Destructive MCP tools (cp_destroy, cp_sandbox_destroy, cp_domain_remove), which also require the dry_run -> confirm_token flow.
  flows: []
  scope: mcp.destroy
- description: Billing MCP tools (cp_billing_balance, cp_billing_usage, cp_billing_resync).
  flows: []
  scope: mcp.billing
- description: Named in the docs as an OAuth JWT scope issued by auth.computeportal.io; also a claim of the x402 deployment_jwt.
  flows: []
  scope: service.read
- description: Named in the docs as an OAuth JWT scope; also a claim of the x402 deployment_jwt.
  flows: []
  scope: service.update
- description: Named in the docs as an OAuth JWT scope; also a claim of the x402 deployment_jwt.
  flows: []
  scope: service.destroy
slug: computeportal-io-scopes
source_filename: computeportal-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: ComputePortal OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://mcp.computeportal.io/.well-known/oauth-protected-resource\ndocs: https://docs.computeportal.io/mcp-server.html\nauthorization_server: https://auth.computeportal.io\nscopes:\n- name: mcp.read\n  description: Read-only MCP tools (catalog, service list/status/logs, domain list, GPU/node/region list).\n  source: https://mcp.computeportal.io/tools.json\n- name: mcp.provision\n  description: Mutating MCP tools that create or change resources (cp_deploy, cp_scale, cp_env_set, cp_db_create, cp_domain_add, cp_gpu_reserve, cp_gpu_run, cp_sandbox_create, cp_sandbox_exec).\n  source: https://mcp.computeportal.io/tools.json\n- name: mcp.destroy\n  description: Destructive MCP tools (cp_destroy, cp_sandbox_destroy, cp_domain_remove), which also require the dry_run -> confirm_token flow.\n  source: https://mcp.computeportal.io/tools.json\n- name: mcp.billing\n  description: Billing MCP tools (cp_billing_balance,\
  \ cp_billing_usage, cp_billing_resync).\n  source: https://mcp.computeportal.io/tools.json\n- name: service.read\n  description: Named in the docs as an OAuth JWT scope issued by auth.computeportal.io; also a claim of the x402 deployment_jwt.\n  source: https://docs.computeportal.io/mcp-server.html\n- name: service.update\n  description: Named in the docs as an OAuth JWT scope; also a claim of the x402 deployment_jwt.\n  source: https://docs.computeportal.io/mcp-server.html\n- name: service.destroy\n  description: Named in the docs as an OAuth JWT scope; also a claim of the x402 deployment_jwt.\n  source: https://docs.computeportal.io/mcp-server.html\nnote: The docs list service.* scopes followed by an ellipsis, so the service.* list is not exhaustive.\n"
source_yaml_url: https://artifacts.apis.io/computeportal-io/scopes/computeportal-io-scopes.yml
summary_line: 7 scopes
tags:
- Company
- Compute
- GPU
- Cloud Infrastructure
- Deployment
- MCP
- AI Agents
- x402
token_bound: false
token_urls: []
---
