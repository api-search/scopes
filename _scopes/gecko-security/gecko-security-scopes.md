---
api_specs:
- filename: gecko-security-applications-api-openapi.yml
  format: yaml
  label: Gecko Security Applications API
  slug: gecko-security-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-applications-api-openapi.yml
- filename: gecko-security-integrations-api-openapi.yml
  format: yaml
  label: Gecko Security Integrations API
  slug: gecko-security-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-integrations-api-openapi.yml
- filename: gecko-security-releases-api-openapi.yml
  format: yaml
  label: Gecko Security Releases API
  slug: gecko-security-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-releases-api-openapi.yml
- filename: gecko-security-repositories-api-openapi.yml
  format: yaml
  label: Gecko Security Repositories API
  slug: gecko-security-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-repositories-api-openapi.yml
- filename: gecko-security-scans-api-openapi.yml
  format: yaml
  label: Gecko Security Scans API
  slug: gecko-security-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-scans-api-openapi.yml
- filename: gecko-security-schedules-api-openapi.yml
  format: yaml
  label: Gecko Security Schedules API
  slug: gecko-security-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-schedules-api-openapi.yml
- filename: gecko-security-vulnerabilities-api-openapi.yml
  format: yaml
  label: Gecko Security Vulnerabilities API
  slug: gecko-security-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gecko-security/openapi/gecko-security-vulnerabilities-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.gecko.security/docs/teams-permissions
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Gecko Security Scopes
name_suffix: OAuth Scopes
note: 'The v1 REST OpenAPI declares no oauth2 scheme (API key / bearer only). OAuth with PKCE and dynamic client registration is documented for the MCP server at https://app.gecko.security/api/mcp. Access is expressed as role permissions: "Permissions map one-to-one onto the" Gecko role model, and an OAuth connection can be capped at "Same as you" or a lower role such as Member or Read only. The permission names below are those the docs publish against each MCP tool (and, for scans.read / scans.run, against the REST API on the API reference introduction). They are not confirmed as literal OAuth scope strings in an authorization request.'
oauth_evidence: true
overview: 'Gecko Security publishes 17 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Gecko Security API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Gecko Security
provider_slug: gecko-security
schemes: []
scope_count: 17
scope_names:
- scans.read
- scans.run
- repos.read
- repos.manage
- vulns.read
- vulns.fix
- vulns.dismiss
- vulns.accept_risk
- vulns.reopen
- rules.read
- rules.manage
- schedules.read
- schedules.manage
- tickets.create
- team.read
- subteams.manage
- members.read
scopes:
- description: List and read scans (REST listScans; MCP list_scans
  flows: []
  scope: scans.read
- description: Trigger a scan (REST createScan).
  flows: []
  scope: scans.run
- description: Read repositories and applications (MCP list_repositories
  flows: []
  scope: repos.read
- description: Update repository settings (MCP update_repository_settings).
  flows: []
  scope: repos.manage
- description: Read findings and insights (MCP list_vulnerabilities
  flows: []
  scope: vulns.read
- description: Mark a finding fixed / in progress (MCP triage_vulnerability).
  flows: []
  scope: vulns.fix
- description: Dismiss a finding (MCP triage_vulnerability).
  flows: []
  scope: vulns.dismiss
- description: Accept a finding's risk (MCP triage_vulnerability).
  flows: []
  scope: vulns.accept_risk
- description: Reopen a finding (MCP triage_vulnerability).
  flows: []
  scope: vulns.reopen
- description: Read custom rules (MCP list_rules
  flows: []
  scope: rules.read
- description: Create and edit rules (MCP create_rule
  flows: []
  scope: rules.manage
- description: Read scan schedules (MCP list_scan_schedules).
  flows: []
  scope: schedules.read
- description: Create
  flows: []
  scope: schedules.manage
- description: File a ticket in Jira
  flows: []
  scope: tickets.create
- description: Send feedback as the user (MCP report_feedback).
  flows: []
  scope: team.read
- description: Manage subteams and applications (MCP list_subteams
  flows: []
  scope: subteams.manage
- description: Read subteam members (with list_subteams / create_subteam).
  flows: []
  scope: members.read
slug: gecko-security-scopes
source_filename: gecko-security-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://www.gecko.security/docs/ai-tools/overview\ndocs: https://www.gecko.security/docs/teams-permissions\nnote: >-\n  The v1 REST OpenAPI declares no oauth2 scheme (API key / bearer only). OAuth with PKCE and dynamic client\n  registration is documented for the MCP server at https://app.gecko.security/api/mcp. Access is expressed as\n  role permissions: \"Permissions map one-to-one onto the\" Gecko role model, and an OAuth connection can be capped\n  at \"Same as you\" or a lower role such as Member or Read only. The permission names below are those the docs\n  publish against each MCP tool (and, for scans.read / scans.run, against the REST API on the API reference\n  introduction). They are not confirmed as literal OAuth scope strings in an authorization request.\nscopes:\n- {name: scans.read, description: List and read scans (REST listScans; MCP list_scans, get_scan).}\n- {name: scans.run, description: Trigger a scan (REST\
  \ createScan).}\n- {name: repos.read, description: Read repositories and applications (MCP list_repositories, get_repository, list_applications, get_application, get_context).}\n- {name: repos.manage, description: Update repository settings (MCP update_repository_settings).}\n- {name: vulns.read, description: Read findings and insights (MCP list_vulnerabilities, get_vulnerability, get_insights).}\n- {name: vulns.fix, description: Mark a finding fixed / in progress (MCP triage_vulnerability).}\n- {name: vulns.dismiss, description: Dismiss a finding (MCP triage_vulnerability).}\n- {name: vulns.accept_risk, description: Accept a finding's risk (MCP triage_vulnerability).}\n- {name: vulns.reopen, description: Reopen a finding (MCP triage_vulnerability).}\n- {name: rules.read, description: Read custom rules (MCP list_rules, get_rule).}\n- {name: rules.manage, description: Create and edit rules (MCP create_rule, update_rule).}\n- {name: schedules.read, description: Read scan schedules (MCP list_scan_schedules).}\n\
  - {name: schedules.manage, description: Create, update, pause, resume or delete schedules (MCP manage_scan_schedule).}\n- {name: tickets.create, description: File a ticket in Jira, Linear, ClickUp or Shortcut (MCP create_ticket).}\n- {name: team.read, description: Send feedback as the user (MCP report_feedback).}\n- {name: subteams.manage, description: Manage subteams and applications (MCP list_subteams, create_subteam, update_subteam, manage_application).}\n- {name: members.read, description: Read subteam members (with list_subteams / create_subteam).}\nroles: [Admin, Manager, Member, Read Only]\n"
source_yaml_url: https://artifacts.apis.io/gecko-security/scopes/gecko-security-scopes.yml
summary_line: 17 scopes
tags:
- Company
- Application Security
- Artificial Intelligence
- Code Scanning
- Vulnerability Management
- DevSecOps
- Security
token_bound: false
token_urls: []
---
