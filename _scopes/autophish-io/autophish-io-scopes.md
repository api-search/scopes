---
api_specs:
- filename: autophish-io-autopilot-api-openapi.yml
  format: yaml
  label: AutoPhish Autopilot API
  slug: autophish-io-autopilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-autopilot-api-openapi.yml
- filename: autophish-io-campaigns-api-openapi.yml
  format: yaml
  label: AutoPhish Campaigns API
  slug: autophish-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-campaigns-api-openapi.yml
- filename: autophish-io-companies-api-openapi.yml
  format: yaml
  label: AutoPhish Companies API
  slug: autophish-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-companies-api-openapi.yml
- filename: autophish-io-company-api-openapi.yml
  format: yaml
  label: AutoPhish Company API
  slug: autophish-io-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-company-api-openapi.yml
- filename: autophish-io-directorysync-api-openapi.yml
  format: yaml
  label: AutoPhish Directory Sync API
  slug: autophish-io-directorysync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-directorysync-api-openapi.yml
- filename: autophish-io-domains-api-openapi.yml
  format: yaml
  label: AutoPhish Domains API
  slug: autophish-io-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-domains-api-openapi.yml
- filename: autophish-io-editor-api-openapi.yml
  format: yaml
  label: AutoPhish Editor API
  slug: autophish-io-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-editor-api-openapi.yml
- filename: autophish-io-executions-api-openapi.yml
  format: yaml
  label: AutoPhish Executions API
  slug: autophish-io-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-executions-api-openapi.yml
- filename: autophish-io-meta-api-openapi.yml
  format: yaml
  label: AutoPhish Meta API
  slug: autophish-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-meta-api-openapi.yml
- filename: autophish-io-phishing-api-openapi.yml
  format: yaml
  label: AutoPhish Phishing API
  slug: autophish-io-phishing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-phishing-api-openapi.yml
- filename: autophish-io-reports-api-openapi.yml
  format: yaml
  label: AutoPhish Reports API
  slug: autophish-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-reports-api-openapi.yml
- filename: autophish-io-securityscans-api-openapi.yml
  format: yaml
  label: AutoPhish Security Scans API
  slug: autophish-io-securityscans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-securityscans-api-openapi.yml
- filename: autophish-io-targetlists-api-openapi.yml
  format: yaml
  label: AutoPhish Target Lists API
  slug: autophish-io-targetlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-targetlists-api-openapi.yml
- filename: autophish-io-team-api-openapi.yml
  format: yaml
  label: AutoPhish Team API
  slug: autophish-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-team-api-openapi.yml
- filename: autophish-io-audit-log-api-openapi.yml
  format: yaml
  label: AutoPhish Audit Log API
  slug: autophish-io-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autophish-io/openapi/autophish-io-audit-log-api-openapi.yml
authorization_urls: []
description: ''
docs: https://autophish.io/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: AutoPhish Scopes
name_suffix: OAuth Scopes
note: Scopes are published in the MCP protected-resource metadata (scopes_supported) and declared per operation in the OpenAPI x-required-scopes extension; the same permissions are chosen when creating an API key.
oauth_evidence: true
overview: 'AutoPhish publishes 20 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the AutoPhish API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: AutoPhish
provider_slug: autophish-io
schemes: []
scope_count: 20
scope_names:
- campaigns:read
- campaigns:write
- editor:write
- targets:read
- targets:write
- reports:read
- company:read
- company:write
- companies:read
- companies:write
- team:read
- team:write
- integrations:read
- integrations:write
- security-credentials:write
- security-scans:active
- security-evidence:read
- autopilot:read
- autopilot:write
- offline_access
scopes:
- description: Read campaigns
  flows: []
  scope: campaigns:read
- description: Create, update, schedule and cancel campaigns (can send real simulations)
  flows: []
  scope: campaigns:write
- description: Use the standalone email editor
  flows: []
  scope: editor:write
- description: Read target lists and targets
  flows: []
  scope: targets:read
- description: Create and update target lists and targets
  flows: []
  scope: targets:write
- description: Read reports and reported phishing emails
  flows: []
  scope: reports:read
- description: Read company and audit log
  flows: []
  scope: company:read
- description: ''
  flows: []
  scope: company:write
- description: ''
  flows: []
  scope: companies:read
- description: ''
  flows: []
  scope: companies:write
- description: Read team members and invites
  flows: []
  scope: team:read
- description: Invite and manage team members
  flows: []
  scope: team:write
- description: Read monitored domains, findings and security scans
  flows: []
  scope: integrations:read
- description: Trigger domain checks and security scans
  flows: []
  scope: integrations:write
- description: ''
  flows: []
  scope: security-credentials:write
- description: ''
  flows: []
  scope: security-scans:active
- description: ''
  flows: []
  scope: security-evidence:read
- description: ''
  flows: []
  scope: autopilot:read
- description: ''
  flows: []
  scope: autopilot:write
- description: ''
  flows: []
  scope: offline_access
slug: autophish-io-scopes
source_filename: autophish-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: AutoPhish OAuth scopes / API key permissions\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://autophish.io/.well-known/oauth-protected-resource\ndocs: https://autophish.io/mcp-server\nnote: Scopes are published in the MCP protected-resource metadata (scopes_supported) and declared per operation in the OpenAPI x-required-scopes extension; the same permissions are chosen when creating\n  an API key.\nscopes:\n- name: campaigns:read\n  description: Read campaigns\n  operations:\n  - getCampaign\n  - getCampaignApproval\n  - listCampaignApprovals\n  - listCampaigns\n  - previewCampaignApproval\n- name: campaigns:write\n  description: Create, update, schedule and cancel campaigns (can send real simulations)\n  operations:\n  - cancelCampaign\n  - cloneCampaignDraft\n  - createCampaign\n  - decideCampaignApproval\n  - deleteCampaign\n  - generateQuishingPrintMaterials\n  - patchCampaign\n  - prepareCampaignEmailSource\n  - previewCampaignEmail\n  - rewriteCampaignEmail\n\
  \  - rewriteCampaignSms\n  - scheduleCampaign\n- name: editor:write\n  description: Use the standalone email editor\n  operations:\n  - GenerateEditorEmail\n  - RenderEditorEmail\n  - RewriteEditorEmail\n- name: targets:read\n  description: Read target lists and targets\n  operations:\n  - exportTargets\n  - getTarget\n  - getTargetList\n  - listTargetLists\n  - listTargets\n- name: targets:write\n  description: Create and update target lists and targets\n  operations:\n  - bulkCreateTargets\n  - createTarget\n  - createTargetList\n  - deleteTarget\n  - deleteTargetFromList\n  - deleteTargetList\n  - importTargets\n  - patchTarget\n  - patchTargetInList\n  - patchTargetList\n- name: reports:read\n  description: Read reports and reported phishing emails\n  operations:\n  - exportCampaignReportPdf\n  - exportSecurityReportPdf\n  - getExecution\n  - getPhishingReportedEmail\n  - getReportSummary\n  - getReportTargets\n  - getReportTrends\n  - getSecurityTrends\n  - listCampaignExecutions\n\
  \  - listPhishingReportedEmails\n- name: company:read\n  description: Read company and audit log\n  operations:\n  - exportAuditLogEntriesCsv\n  - getCompany\n  - getCompanyContext\n  - listAuditLogEntries\n  - listCompanyVerifiedEmails\n- name: company:write\n  description: null\n  operations:\n  - createCompanyVerifiedEmail\n  - patchCompany\n  - putCompanyLogo\n  - putCompanyLogoFromUrl\n  - rebuildCompanyContext\n  - resendCompanyVerifiedEmail\n  - transferCompanyOwnership\n  - updateCompanyContext\n- name: companies:read\n  description: null\n  operations:\n  - listCompanies\n- name: companies:write\n  description: null\n  operations:\n  - createCompany\n  - deleteCompany\n- name: team:read\n  description: Read team members and invites\n  operations:\n  - listTeamInvites\n  - listTeamMembers\n- name: team:write\n  description: Invite and manage team members\n  operations:\n  - createTeamInvite\n  - removeTeamMember\n  - resendTeamInvite\n  - transferCompanyOwnership\n- name: integrations:read\n\
  \  description: Read monitored domains, findings and security scans\n  operations:\n  - estimateSecurityScan\n  - estimateSecurityScanPlan\n  - getExpandedSecurityScanCap\n  - getMonitoredDomain\n  - getMonitoredDomainDnsVerification\n  - getSecurityCoverage\n  - getSecurityDomainIpReputation\n  - getSecurityIssue\n  - getSecurityScan\n  - getSecurityScanIpReputation\n  - listDomainFindings\n  - listDomainScanHistory\n  - listMonitoredDomains\n  - listSecurityAssets\n  - listSecurityIssues\n  - listSecurityScanAuthProfileMetadata\n  - listSecurityScanFindings\n  - listSecurityScanPortExposures\n  - listSecurityScanProfiles\n  - listSecurityScans\n  - revealSecurityIssueEvidence\n- name: integrations:write\n  description: Trigger domain checks and security scans\n  operations:\n  - authorizeDeepActiveSecurityScan\n  - cancelSecurityScan\n  - checkMonitoredDomainDnsVerification\n  - clearSecurityAssetRedirectAlias\n  - createMonitoredDomain\n  - createSecurityScanAuthProfile\n  - deleteSecurityScanAuthProfile\n\
  \  - discoverSecurityBrowserLoginFields\n  - replaceSecurityScanAuthProfile\n  - setSecurityAssetRedirectAlias\n  - startMonitoredDomainDnsVerification\n  - startSecurityScan\n  - triggerDomainScan\n  - updateDomainPortScanning\n  - updateDomainSecurityScanning\n  - updateExpandedSecurityScanCap\n  - updateExpandedSecurityScanSchedule\n  - updateMonitoredDomainMailIntent\n  - updateSecurityAssetServiceState\n  - updateSecurityAssetState\n  - updateSecurityIssueState\n  - verifySecurityScanAuthProfile\n- name: security-credentials:write\n  description: null\n  operations:\n  - createSecurityScanAuthProfile\n  - deleteSecurityScanAuthProfile\n  - discoverSecurityBrowserLoginFields\n  - replaceSecurityScanAuthProfile\n  - verifySecurityScanAuthProfile\n- name: security-scans:active\n  description: null\n  operations:\n  - authorizeDeepActiveSecurityScan\n- name: security-evidence:read\n  description: null\n  operations:\n  - revealSecurityIssueEvidence\n- name: autopilot:read\n  description:\
  \ null\n  operations:\n  - getAutopilot\n  - getAutopilotNeedsAttention\n  - listAutopilotRounds\n  - previewAutopilotRound\n- name: autopilot:write\n  description: null\n  operations:\n  - launchAutopilot\n  - pauseAutopilot\n  - prepareAutopilotFirstRound\n  - resumeAutopilot\n  - swapAutopilotRoundTopic\n  - updateAutopilotSettings\n- name: offline_access\n  description: null\n  operations: 0\n"
source_yaml_url: https://artifacts.apis.io/autophish-io/scopes/autophish-io-scopes.yml
summary_line: 20 scopes
tags:
- Company
- Security Awareness
- Phishing Simulation
- Cybersecurity
- Training
- MCP
- Email Security
token_bound: false
token_urls: []
---
