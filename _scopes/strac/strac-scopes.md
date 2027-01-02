---
api_specs:
- filename: strac-anonymize-api-openapi.yml
  format: yaml
  label: Strac Anonymize API
  slug: strac-anonymize-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-anonymize-api-openapi.yml
- filename: strac-audit-log-api-openapi.yml
  format: yaml
  label: Strac Audit log API
  slug: strac-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-audit-log-api-openapi.yml
- filename: strac-audits-api-openapi.yml
  format: yaml
  label: Strac Audits API
  slug: strac-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-audits-api-openapi.yml
- filename: strac-controls-api-openapi.yml
  format: yaml
  label: Strac Controls API
  slug: strac-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-controls-api-openapi.yml
- filename: strac-data-security-risk-api-openapi.yml
  format: yaml
  label: Strac Data Security Risk API
  slug: strac-data-security-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-data-security-risk-api-openapi.yml
- filename: strac-detect-api-openapi.yml
  format: yaml
  label: Strac Detect API
  slug: strac-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-detect-api-openapi.yml
- filename: strac-document-api-openapi.yml
  format: yaml
  label: Strac Document API
  slug: strac-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-document-api-openapi.yml
- filename: strac-documents-api-openapi.yml
  format: yaml
  label: Strac Documents API
  slug: strac-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-documents-api-openapi.yml
- filename: strac-frameworks-api-openapi.yml
  format: yaml
  label: Strac Frameworks API
  slug: strac-frameworks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-frameworks-api-openapi.yml
- filename: strac-personnel-api-openapi.yml
  format: yaml
  label: Strac Personnel API
  slug: strac-personnel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-personnel-api-openapi.yml
- filename: strac-policies-api-openapi.yml
  format: yaml
  label: Strac Policies API
  slug: strac-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-policies-api-openapi.yml
- filename: strac-proxy-api-openapi.yml
  format: yaml
  label: Strac Proxy API
  slug: strac-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-proxy-api-openapi.yml
- filename: strac-redact-api-openapi.yml
  format: yaml
  label: Strac Redact API
  slug: strac-redact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-redact-api-openapi.yml
- filename: strac-sftp-proxy-api-openapi.yml
  format: yaml
  label: Strac SFTP Proxy API
  slug: strac-sftp-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-sftp-proxy-api-openapi.yml
- filename: strac-tests-api-openapi.yml
  format: yaml
  label: Strac Tests API
  slug: strac-tests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-tests-api-openapi.yml
- filename: strac-token-api-openapi.yml
  format: yaml
  label: Strac Token API
  slug: strac-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-token-api-openapi.yml
- filename: strac-tokens-api-openapi.yml
  format: yaml
  label: Strac Tokens API
  slug: strac-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-tokens-api-openapi.yml
- filename: strac-trust-portal-api-openapi.yml
  format: yaml
  label: Strac Trust portal API
  slug: strac-trust-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strac/openapi/strac-trust-portal-api-openapi.yml
authorization_urls: []
description: ''
docs: https://comply.strac.io/docs/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Strac Scopes
name_suffix: OAuth Scopes
note: tools/list is filtered to the scopes the token was granted. The Strac DLP API uses X-Api-Key keys with no published scope model.
oauth_evidence: true
overview: 'Strac publishes 23 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Strac API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Strac
provider_slug: strac
schemes: []
scope_count: 23
scope_names:
- compliance:read
- policies:read
- policies:write
- policies:approve
- documents:read
- documents:write
- tests:write
- personnel:read
- audits:read
- evidence:write
- chat:ask
- vendors:read
- vendors:write
- risks:read
- risks:write
- risks:manage
- audit-requests:write
- security-events:read
- trust:read
- trust:write
- trust:manage
- pentest:write
- access-reviews:write
scopes:
- description: Read compliance status, frameworks, controls, tests, integrations, open vulnerabilities, the asset inventory, connected SaaS apps, alert settings and the audit log, and create a link for you to connect an integration. For an owner or admin, it can also list workspace members and their roles, and your Slack channels.
  flows: []
  scope: compliance:read
- description: Read policies and their versions, and run a scan that suggests what else a policy covers.
  flows: []
  scope: policies:read
- description: Upload, create and update policies as drafts, and set policy owners. It can also link a policy to be covered by another policy or document, and the covered policy then takes on that source's approval, without policies:approve. An owner or admin token can also ask the people who may approve a draft to approve it in Strac; it never approves.
  flows: []
  scope: policies:write
- description: Approve policy versions, which makes them count toward your audit, and record policy reviews.
  flows: []
  scope: policies:approve
- description: Read the document catalog and download documents.
  flows: []
  scope: documents:read
- description: Upload and publish documents (a published document counts toward your audit), record document reviews, add links to documents kept elsewhere, and set document owners.
  flows: []
  scope: documents:write
- description: Re-run an automated test, import historic test-run evidence (GRC migration), propose test waivers, propose accepting the risk of a Security finding (an owner or admin approves it in Strac), exclude resources from scope, assign check owners, and tighten (never loosen) the vulnerability reminder settings, including posting summaries to a Slack channel, declare the GitHub audit scope, and declare which Azure subscriptions are in the audit scope.
  flows: []
  scope: tests:write
- description: Read the employee directory. With compliance:read, also read access requests, access reviews, SaaS accounts and onboarding and offboarding checklists.
  flows: []
  scope: personnel:read
- description: Read audit binders and evidence requests.
  flows: []
  scope: audits:read
- description: Attach evidence to controls and tests, mark controls and evidence not applicable or undo it, set control owners, tighten completion-drop alerts, and record your ISO 27001 Statement of Applicability decisions (why a control is included, its implementation status) and generate a new draft of it. Statement decisions are marked as made through an AI agent; publishing the statement is a separate step this scope does not include.
  flows: []
  scope: evidence:write
- description: Ask compliance questions, answered from your own program.
  flows: []
  scope: chat:ask
- description: Read your vendor list.
  flows: []
  scope: vendors:read
- description: Import and enrich vendors, run vendor risk assessments, record vendor security reviews, and attach vendor documents. An assessment also updates the scores on that vendor's risk in your risk register.
  flows: []
  scope: vendors:write
- description: Read your risk register and waivers.
  flows: []
  scope: risks:read
- description: Import new risks into your risk register, including risks accepted on your behalf. Imported risks count toward your audit right away. Existing risks are not changed.
  flows: []
  scope: risks:write
- description: 'Change existing risks in your risk register from an AI assistant, together with risks:read: scores, treatment, status, owner, mitigation plan, linked controls, fraud-risk answer and review date of a risk a person added or imported, each with a reason. Changes to scores, treatment, status, owner and review date are shown on the risk''s history in Strac with the reason and the assistant; every change is in the MCP audit log, and your admins get a notification. Changes count toward your audit right away. An AI assistant can''t accept a risk, name its approver, or change an accepted risk or one Strac keeps current; it asks your owners and admins instead, and one of them approves or declines in Strac. Owners and admins only. A key made before this permission existed does not have it: reconnect your assistant or make a new access token.'
  flows: []
  scope: risks:manage
- description: Prepare and submit responses to auditor evidence requests (draft then send).
  flows: []
  scope: audit-requests:write
- description: List your company's Security events from the Strac endpoint agents, with people as pseudonyms only. Works only after an owner or admin turns on "Let AI assistants read security events", and every read is logged.
  flows: []
  scope: security-events:read
- description: 'Read your trust portal: its settings summary, the items it lists, the answer library, questionnaires and their answers. The lists of people with access and of access requests need the "Access" trust portal permission, and analytics needs "Analytics". The activity log needs an owner or admin key. Its Trust Center Updates as threads (list_trust_updates) need one too.'
  flows: []
  scope: trust:read
- description: Over /api/v1, approve or deny trust portal access requests (an approval emails the requester their access link); over MCP those two tools need trust:manage with trust:read. On both, post Trust Center Updates and follow-ups (by thread reference too), with their documents, publish them, and email them to subscribers only when asked (post_trust_update, start_trust_update_upload).
  flows: []
  scope: trust:write
- description: 'Change your trust portal from an AI assistant, together with trust:read: approve or deny access requests (an approval emails the requester their access link), give a person access to named items, remove access, show or hide a catalog document or policy, and edit answer library entries. Nobody is emailed when you give access. Owners and admins only.'
  flows: []
  scope: trust:manage
- description: 'Act on your AI Pen Test from an AI assistant: mark findings fixed or take that back, reopen a finding, add a note, accept the risk of a medium, low or informational finding with a reason, request a retest of findings marked fixed on your verified domains once retests are on for your workspace, and stage a scan a person starts. It never starts a scan, adds a target or spends money. Recorded in the MCP audit log as an AI assistant, and your admins get a notification. Owners and admins only. A key made before this permission existed does not have it: reconnect your assistant or make a new access token.'
  flows: []
  scope: pentest:write
- description: 'Let an AI assistant propose keep, revoke or a change for accounts in your access reviews, and ask you to confirm them. A proposal records nothing: you or your reviewers confirm each decision in Strac, and only a person closes a review. It never removes an account or signs anyone out. Recorded in the MCP audit log as an AI assistant, and your admins get a notification. Owners and admins only. A key made before this permission existed does not have it: reconnect your assistant or make a new access token.'
  flows: []
  scope: access-reviews:write
slug: strac-scopes
source_filename: strac-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Strac Comply OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://comply.strac.io/docs/mcp\n- https://mcp.comply.strac.io/.well-known/oauth-protected-resource\ndocs: https://comply.strac.io/docs/mcp\napplies_to:\n- Strac Comply REST API (PAT scopes)\n- Strac Comply MCP server (OAuth scopes)\nnote: tools/list is filtered to the scopes the token was granted. The Strac DLP API uses X-Api-Key keys with no published scope model.\nscopes:\n- name: compliance:read\n  description: Read compliance status, frameworks, controls, tests, integrations, open vulnerabilities, the asset inventory, connected SaaS apps, alert settings and the audit log, and create a link for you to connect an integration. For an owner or admin, it can also list workspace members and their roles, and your Slack channels.\n- name: policies:read\n  description: Read policies and their versions, and run a scan that suggests what else a policy covers.\n- name: policies:write\n  description:\
  \ Upload, create and update policies as drafts, and set policy owners. It can also link a policy to be covered by another policy or document, and the covered policy then takes on that source's approval, without policies:approve. An owner or admin token can also ask the people who may approve a draft to approve it in Strac; it never approves.\n- name: policies:approve\n  description: Approve policy versions, which makes them count toward your audit, and record policy reviews.\n- name: documents:read\n  description: Read the document catalog and download documents.\n- name: documents:write\n  description: Upload and publish documents (a published document counts toward your audit), record document reviews, add links to documents kept elsewhere, and set document owners.\n- name: tests:write\n  description: Re-run an automated test, import historic test-run evidence (GRC migration), propose test waivers, propose accepting the risk of a Security finding (an owner or admin approves it in Strac),\
  \ exclude resources from scope, assign check owners, and tighten (never loosen) the vulnerability reminder settings, including posting summaries to a Slack channel, declare the GitHub audit scope, and declare which Azure subscriptions are in the audit scope.\n- name: personnel:read\n  description: Read the employee directory. With compliance:read, also read access requests, access reviews, SaaS accounts and onboarding and offboarding checklists.\n- name: audits:read\n  description: Read audit binders and evidence requests.\n- name: evidence:write\n  description: Attach evidence to controls and tests, mark controls and evidence not applicable or undo it, set control owners, tighten completion-drop alerts, and record your ISO 27001 Statement of Applicability decisions (why a control is included, its implementation status) and generate a new draft of it. Statement decisions are marked as made through an AI agent; publishing the statement is a separate step this scope does not include.\n-\
  \ name: chat:ask\n  description: Ask compliance questions, answered from your own program.\n- name: vendors:read\n  description: Read your vendor list.\n- name: vendors:write\n  description: Import and enrich vendors, run vendor risk assessments, record vendor security reviews, and attach vendor documents. An assessment also updates the scores on that vendor's risk in your risk register.\n- name: risks:read\n  description: Read your risk register and waivers.\n- name: risks:write\n  description: Import new risks into your risk register, including risks accepted on your behalf. Imported risks count toward your audit right away. Existing risks are not changed.\n- name: risks:manage\n  description: 'Change existing risks in your risk register from an AI assistant, together with risks:read: scores, treatment, status, owner, mitigation plan, linked controls, fraud-risk answer and review date of a risk a person added or imported, each with a reason. Changes to scores, treatment, status, owner\
  \ and review date are shown on the risk''s history in Strac with the reason and the assistant; every change is in the MCP audit log, and your admins get a notification. Changes count toward your audit right away. An AI assistant can''t accept a risk, name its approver, or change an accepted risk or one Strac keeps current; it asks your owners and admins instead, and one of them approves or declines in Strac. Owners and admins only. A key made before this permission existed does not have it: reconnect your assistant or make a new access token.'\n- name: audit-requests:write\n  description: Prepare and submit responses to auditor evidence requests (draft then send).\n- name: security-events:read\n  description: List your company's Security events from the Strac endpoint agents, with people as pseudonyms only. Works only after an owner or admin turns on \"Let AI assistants read security events\", and every read is logged.\n- name: trust:read\n  description: 'Read your trust portal: its settings\
  \ summary, the items it lists, the answer library, questionnaires and their answers. The lists of people with access and of access requests need the \"Access\" trust portal permission, and analytics needs \"Analytics\". The activity log needs an owner or admin key. Its Trust Center Updates as threads (list_trust_updates) need one too.'\n- name: trust:write\n  description: Over /api/v1, approve or deny trust portal access requests (an approval emails the requester their access link); over MCP those two tools need trust:manage with trust:read. On both, post Trust Center Updates and follow-ups (by thread reference too), with their documents, publish them, and email them to subscribers only when asked (post_trust_update, start_trust_update_upload).\n- name: trust:manage\n  description: 'Change your trust portal from an AI assistant, together with trust:read: approve or deny access requests (an approval emails the requester their access link), give a person access to named items, remove access,\
  \ show or hide a catalog document or policy, and edit answer library entries. Nobody is emailed when you give access. Owners and admins only.'\n- name: pentest:write\n  description: 'Act on your AI Pen Test from an AI assistant: mark findings fixed or take that back, reopen a finding, add a note, accept the risk of a medium, low or informational finding with a reason, request a retest of findings marked fixed on your verified domains once retests are on for your workspace, and stage a scan a person starts. It never starts a scan, adds a target or spends money. Recorded in the MCP audit log as an AI assistant, and your admins get a notification. Owners and admins only. A key made before this permission existed does not have it: reconnect your assistant or make a new access token.'\n- name: access-reviews:write\n  description: 'Let an AI assistant propose keep, revoke or a change for accounts in your access reviews, and ask you to confirm them. A proposal records nothing: you or your reviewers\
  \ confirm each decision in Strac, and only a person closes a review. It never removes an account or signs anyone out. Recorded in the MCP audit log as an AI assistant, and your admins get a notification. Owners and admins only. A key made before this permission existed does not have it: reconnect your assistant or make a new access token.'\n"
source_yaml_url: https://artifacts.apis.io/strac/scopes/strac-scopes.yml
summary_line: 23 scopes
tags:
- Company
- Data Loss Prevention
- Data Security
- Tokenization
- Redaction
- PII
- Compliance
- SOC 2
- AI Security
- MCP
token_bound: false
token_urls: []
---
