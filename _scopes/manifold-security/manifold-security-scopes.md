---
api_specs:
- filename: manifold-security-cost-api-openapi.yml
  format: yaml
  label: Manifold Security Cost API
  slug: manifold-security-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-cost-api-openapi.yml
- filename: manifold-security-devices-api-openapi.yml
  format: yaml
  label: Manifold Security Devices API
  slug: manifold-security-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-devices-api-openapi.yml
- filename: manifold-security-governance-api-openapi.yml
  format: yaml
  label: Manifold Security Governance API
  slug: manifold-security-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-governance-api-openapi.yml
- filename: manifold-security-threats-api-openapi.yml
  format: yaml
  label: Manifold Security Threats API
  slug: manifold-security-threats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/manifold-security/openapi/manifold-security-threats-api-openapi.yml
authorization_urls: []
description: ''
docs: https://github.com/manifold-security/terraform-provider-manifold#authentication
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: Manifold Security Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Manifold Security publishes 7 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Manifold Security API on a user''s behalf.


  Tokens are issued from https://auth.manifoldsecurity.io/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Manifold Security
provider_slug: manifold-security
schemes:
- description: 'OAuth 2.0 client-credentials (M2M). Each operation names the scope

    it needs; authorisation is enforced at the gateway. A client issued

    without a scope answers 403 on operations that require it. Scopes

    cannot be changed after the OIDC client is created — issue a new

    client to change scopes.'
  flows:
  - flow: clientCredentials
    tokenUrl: https://auth.manifoldsecurity.io/oauth/token
  name: oauth2
  source: openapi/manifold-security-openapi.yml
scope_count: 7
scope_names:
- read:fleet
- read:org
- read:policies
- read:threats
- write:org
- write:policies
- write:threats
scopes:
- description: Read the enrolled device fleet and its groups.
  flows:
  - clientCredentials
  scope: read:fleet
- description: Read organization configuration, including negotiated model rates. An organisation-wide scope — broader than policy/threat scopes.
  flows:
  - clientCredentials
  scope: read:org
- description: Read governance policies and their audit trail.
  flows:
  - clientCredentials
  scope: read:policies
- description: Read threats, their audit trail, and the detection rule catalog.
  flows:
  - clientCredentials
  scope: read:threats
- description: Change organization configuration, including negotiated model rates. An organisation-wide scope — the Terraform provider README advises isolating cost configuration to its own OIDC client.
  flows:
  - clientCredentials
  scope: write:org
- description: Author, edit and delete governance policies.
  flows:
  - clientCredentials
  scope: write:policies
- description: Triage threats and tune detection rules.
  flows:
  - clientCredentials
  scope: write:threats
slug: manifold-security-scopes
source_filename: manifold-security-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/manifold-security-openapi.yml\n- https://github.com/manifold-security/terraform-provider-manifold#authentication\ndocs: https://github.com/manifold-security/terraform-provider-manifold#authentication\nschemes:\n- name: oauth2\n  source: openapi/manifold-security-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.manifoldsecurity.io/oauth/token\n  description: |-\n    OAuth 2.0 client-credentials (M2M). Each operation names the scope\n    it needs; authorisation is enforced at the gateway. A client issued\n    without a scope answers 403 on operations that require it. Scopes\n    cannot be changed after the OIDC client is created — issue a new\n    client to change scopes.\nscopes:\n- scope: read:fleet\n  description: Read the enrolled device fleet and its groups.\n  used_by:\n  - listDeviceGroups\n  terraform_uses:\n  - manifold_device_groups (data source)\n  flows:\n  - clientCredentials\n\
  \  sources:\n  - openapi/manifold-security-openapi.yml\n  - https://github.com/manifold-security/terraform-provider-manifold#authentication\n- scope: read:org\n  description: |\n    Read organization configuration, including negotiated model rates.\n    An organisation-wide scope — broader than policy/threat scopes.\n  used_by:\n  - listNegotiatedRates\n  - getNegotiatedRate\n  - getListPrice\n  - listCostModels\n  - listBudgetPolicies\n  terraform_uses:\n  - manifold_list_price (data source)\n  - manifold_cost_models (data source)\n  - manifold_budget_policies (data source)\n  - manifold_negotiated_rate (resource; plan/refresh)\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/manifold-security-openapi.yml\n  - https://github.com/manifold-security/terraform-provider-manifold#authentication\n- scope: read:policies\n  description: Read governance policies and their audit trail.\n  used_by:\n  - listGovernancePolicies\n  - getGovernancePolicy\n  terraform_uses:\n  - manifold_governance_policy\
  \ (data source)\n  - manifold_governance_policies (data source)\n  - manifold_governance_policy (resource; plan/refresh)\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/manifold-security-openapi.yml\n  - https://github.com/manifold-security/terraform-provider-manifold#authentication\n- scope: read:threats\n  description: Read threats, their audit trail, and the detection rule catalog.\n  used_by:\n  - listThreatDetectionRules\n  - getThreatDetectionRule\n  terraform_uses:\n  - manifold_threat_detection_rule (data source)\n  - manifold_threat_detection_rules (data source)\n  - manifold_threat_detection_rule (resource; plan/refresh)\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/manifold-security-openapi.yml\n  - https://github.com/manifold-security/terraform-provider-manifold#authentication\n- scope: write:org\n  description: |\n    Change organization configuration, including negotiated model\n    rates. An organisation-wide scope — the Terraform provider README\n\
  \    advises isolating cost configuration to its own OIDC client.\n  used_by:\n  - createNegotiatedRate\n  - updateNegotiatedRate\n  - deleteNegotiatedRate\n  terraform_uses:\n  - manifold_negotiated_rate (create, update, delete)\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/manifold-security-openapi.yml\n  - https://github.com/manifold-security/terraform-provider-manifold#authentication\n- scope: write:policies\n  description: Author, edit and delete governance policies.\n  used_by:\n  - createGovernancePolicy\n  - updateGovernancePolicy\n  - deleteGovernancePolicy\n  terraform_uses:\n  - manifold_governance_policy (create, update, delete)\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/manifold-security-openapi.yml\n  - https://github.com/manifold-security/terraform-provider-manifold#authentication\n- scope: write:threats\n  description: Triage threats and tune detection rules.\n  used_by:\n  - updateThreatDetectionRule\n  terraform_uses:\n  - manifold_threat_detection_rule\
  \ (tuning)\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/manifold-security-openapi.yml\n  - https://github.com/manifold-security/terraform-provider-manifold#authentication\n"
source_yaml_url: https://artifacts.apis.io/manifold-security/scopes/manifold-security-scopes.yml
summary_line: 7 scopes · clientCredentials
tags:
- AI Agents
- AI Security
- Runtime Security
- Agent Governance
- MCP
- Cybersecurity
- Endpoint Security
- Enterprise Security
token_bound: false
token_urls:
- https://auth.manifoldsecurity.io/oauth/token
---
