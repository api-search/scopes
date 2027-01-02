---
authorization_urls: []
description: ''
docs: https://www.probo.com/docs/developers/api/mcp/authentication
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Probo Scopes
name_suffix: OAuth Scopes
note: Scope list read from the live EU authorization-server discovery document; descriptions follow the documented naming rule. Effective access is the intersection of granted scopes and the user Probo permissions.
oauth_evidence: true
overview: 'Probo publishes 50 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Probo API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Probo
provider_slug: probo
schemes: []
scope_count: 50
scope_names:
- openid
- profile
- email
- offline_access
- v1:access-review
- v1:access-review:read
- v1:agent
- v1:agent:read
- v1:ai-system
- v1:ai-system:read
- v1:asset
- v1:asset:read
- v1:audit
- v1:audit:read
- v1:business-function
- v1:business-function:read
- v1:common-third-party:read
- v1:compliance-page
- v1:compliance-page:read
- v1:connector
- v1:connector:read
- v1:control
- v1:control:read
- v1:datum
- v1:datum:read
- v1:document
- v1:document:read
- v1:employee-portal
- v1:employee-portal:read
- v1:iam
- v1:iam:read
- v1:itam
- v1:itam:read
- v1:org
- v1:org:read
- v1:privacy
- v1:privacy:read
- v1:resource-alias
- v1:resource-alias:read
- v1:risk
- v1:risk:read
- v1:slack-connection:read
- v1:tag
- v1:tag:read
- v1:task
- v1:task:read
- v1:third-party
- v1:third-party:read
- v1:webhook
- v1:webhook:read
scopes:
- description: OpenID Connect sign-in
  flows: []
  scope: openid
- description: OpenID Connect profile claims
  flows: []
  scope: profile
- description: OpenID Connect email claims
  flows: []
  scope: email
- description: Issue a refresh token
  flows: []
  scope: offline_access
- description: Read and write operations for the access-review resource family
  flows: []
  scope: v1:access-review
- description: Read operations for the access-review resource family
  flows: []
  scope: v1:access-review:read
- description: Read and write operations for the agent resource family
  flows: []
  scope: v1:agent
- description: Read operations for the agent resource family
  flows: []
  scope: v1:agent:read
- description: Read and write operations for the ai-system resource family
  flows: []
  scope: v1:ai-system
- description: Read operations for the ai-system resource family
  flows: []
  scope: v1:ai-system:read
- description: Read and write operations for the asset resource family
  flows: []
  scope: v1:asset
- description: Read operations for the asset resource family
  flows: []
  scope: v1:asset:read
- description: Read and write operations for the audit resource family
  flows: []
  scope: v1:audit
- description: Read operations for the audit resource family
  flows: []
  scope: v1:audit:read
- description: Read and write operations for the business-function resource family
  flows: []
  scope: v1:business-function
- description: Read operations for the business-function resource family
  flows: []
  scope: v1:business-function:read
- description: Read operations for the common-third-party resource family
  flows: []
  scope: v1:common-third-party:read
- description: Read and write operations for the compliance-page resource family
  flows: []
  scope: v1:compliance-page
- description: Read operations for the compliance-page resource family
  flows: []
  scope: v1:compliance-page:read
- description: Read and write operations for the connector resource family
  flows: []
  scope: v1:connector
- description: Read operations for the connector resource family
  flows: []
  scope: v1:connector:read
- description: Read and write operations for the control resource family
  flows: []
  scope: v1:control
- description: Read operations for the control resource family
  flows: []
  scope: v1:control:read
- description: Read and write operations for the datum resource family
  flows: []
  scope: v1:datum
- description: Read operations for the datum resource family
  flows: []
  scope: v1:datum:read
- description: Read and write operations for the document resource family
  flows: []
  scope: v1:document
- description: Read operations for the document resource family
  flows: []
  scope: v1:document:read
- description: Read and write operations for the employee-portal resource family
  flows: []
  scope: v1:employee-portal
- description: Read operations for the employee-portal resource family
  flows: []
  scope: v1:employee-portal:read
- description: Read and write operations for the iam resource family
  flows: []
  scope: v1:iam
- description: Read operations for the iam resource family
  flows: []
  scope: v1:iam:read
- description: Read and write operations for the itam resource family
  flows: []
  scope: v1:itam
- description: Read operations for the itam resource family
  flows: []
  scope: v1:itam:read
- description: Read and write operations for the org resource family
  flows: []
  scope: v1:org
- description: Read operations for the org resource family
  flows: []
  scope: v1:org:read
- description: Read and write operations for the privacy resource family
  flows: []
  scope: v1:privacy
- description: Read operations for the privacy resource family
  flows: []
  scope: v1:privacy:read
- description: Read and write operations for the resource-alias resource family
  flows: []
  scope: v1:resource-alias
- description: Read operations for the resource-alias resource family
  flows: []
  scope: v1:resource-alias:read
- description: Read and write operations for the risk resource family
  flows: []
  scope: v1:risk
- description: Read operations for the risk resource family
  flows: []
  scope: v1:risk:read
- description: Read operations for the slack-connection resource family
  flows: []
  scope: v1:slack-connection:read
- description: Read and write operations for the tag resource family
  flows: []
  scope: v1:tag
- description: Read operations for the tag resource family
  flows: []
  scope: v1:tag:read
- description: Read and write operations for the task resource family
  flows: []
  scope: v1:task
- description: Read operations for the task resource family
  flows: []
  scope: v1:task:read
- description: Read and write operations for the third-party resource family
  flows: []
  scope: v1:third-party
- description: Read operations for the third-party resource family
  flows: []
  scope: v1:third-party:read
- description: Read and write operations for the webhook resource family
  flows: []
  scope: v1:webhook
- description: Read operations for the webhook resource family
  flows: []
  scope: v1:webhook:read
slug: probo-scopes
source_filename: probo-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://eu.probo.com/.well-known/oauth-authorization-server\n- https://www.probo.com/docs/developers/api/mcp/authentication\ndocs: https://www.probo.com/docs/developers/api/mcp/authentication\npattern: v1:<resource>:read grants read operations for a resource family; v1:<resource> grants both read and write operations\n  for that family (per the MCP authentication docs).\nnote: Scope list read from the live EU authorization-server discovery document; descriptions follow the documented naming\n  rule. Effective access is the intersection of granted scopes and the user Probo permissions.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in\n  kind: standard\n- name: profile\n  description: OpenID Connect profile claims\n  kind: standard\n- name: email\n  description: OpenID Connect email claims\n  kind: standard\n- name: offline_access\n  description: Issue a refresh token\n  kind: standard\n- name: v1:access-review\n\
  \  description: Read and write operations for the access-review resource family\n  kind: read-write\n- name: v1:access-review:read\n  description: Read operations for the access-review resource family\n  kind: read\n- name: v1:agent\n  description: Read and write operations for the agent resource family\n  kind: read-write\n- name: v1:agent:read\n  description: Read operations for the agent resource family\n  kind: read\n- name: v1:ai-system\n  description: Read and write operations for the ai-system resource family\n  kind: read-write\n- name: v1:ai-system:read\n  description: Read operations for the ai-system resource family\n  kind: read\n- name: v1:asset\n  description: Read and write operations for the asset resource family\n  kind: read-write\n- name: v1:asset:read\n  description: Read operations for the asset resource family\n  kind: read\n- name: v1:audit\n  description: Read and write operations for the audit resource family\n  kind: read-write\n- name: v1:audit:read\n  description:\
  \ Read operations for the audit resource family\n  kind: read\n- name: v1:business-function\n  description: Read and write operations for the business-function resource family\n  kind: read-write\n- name: v1:business-function:read\n  description: Read operations for the business-function resource family\n  kind: read\n- name: v1:common-third-party:read\n  description: Read operations for the common-third-party resource family\n  kind: read\n- name: v1:compliance-page\n  description: Read and write operations for the compliance-page resource family\n  kind: read-write\n- name: v1:compliance-page:read\n  description: Read operations for the compliance-page resource family\n  kind: read\n- name: v1:connector\n  description: Read and write operations for the connector resource family\n  kind: read-write\n- name: v1:connector:read\n  description: Read operations for the connector resource family\n  kind: read\n- name: v1:control\n  description: Read and write operations for the control resource\
  \ family\n  kind: read-write\n- name: v1:control:read\n  description: Read operations for the control resource family\n  kind: read\n- name: v1:datum\n  description: Read and write operations for the datum resource family\n  kind: read-write\n- name: v1:datum:read\n  description: Read operations for the datum resource family\n  kind: read\n- name: v1:document\n  description: Read and write operations for the document resource family\n  kind: read-write\n- name: v1:document:read\n  description: Read operations for the document resource family\n  kind: read\n- name: v1:employee-portal\n  description: Read and write operations for the employee-portal resource family\n  kind: read-write\n- name: v1:employee-portal:read\n  description: Read operations for the employee-portal resource family\n  kind: read\n- name: v1:iam\n  description: Read and write operations for the iam resource family\n  kind: read-write\n- name: v1:iam:read\n  description: Read operations for the iam resource family\n\
  \  kind: read\n- name: v1:itam\n  description: Read and write operations for the itam resource family\n  kind: read-write\n- name: v1:itam:read\n  description: Read operations for the itam resource family\n  kind: read\n- name: v1:org\n  description: Read and write operations for the org resource family\n  kind: read-write\n- name: v1:org:read\n  description: Read operations for the org resource family\n  kind: read\n- name: v1:privacy\n  description: Read and write operations for the privacy resource family\n  kind: read-write\n- name: v1:privacy:read\n  description: Read operations for the privacy resource family\n  kind: read\n- name: v1:resource-alias\n  description: Read and write operations for the resource-alias resource family\n  kind: read-write\n- name: v1:resource-alias:read\n  description: Read operations for the resource-alias resource family\n  kind: read\n- name: v1:risk\n  description: Read and write operations for the risk resource family\n  kind: read-write\n- name: v1:risk:read\n\
  \  description: Read operations for the risk resource family\n  kind: read\n- name: v1:slack-connection:read\n  description: Read operations for the slack-connection resource family\n  kind: read\n- name: v1:tag\n  description: Read and write operations for the tag resource family\n  kind: read-write\n- name: v1:tag:read\n  description: Read operations for the tag resource family\n  kind: read\n- name: v1:task\n  description: Read and write operations for the task resource family\n  kind: read-write\n- name: v1:task:read\n  description: Read operations for the task resource family\n  kind: read\n- name: v1:third-party\n  description: Read and write operations for the third-party resource family\n  kind: read-write\n- name: v1:third-party:read\n  description: Read operations for the third-party resource family\n  kind: read\n- name: v1:webhook\n  description: Read and write operations for the webhook resource family\n  kind: read-write\n- name: v1:webhook:read\n  description: Read operations\
  \ for the webhook resource family\n  kind: read\n"
source_yaml_url: https://artifacts.apis.io/probo/scopes/probo-scopes.yml
summary_line: 50 scopes
tags:
- Company
- Compliance
- Security
- GRC
- SOC 2
- ISO 27001
- GDPR
- Open Source
- GraphQL
- MCP
- Trust Center
- Risk Management
token_bound: false
token_urls: []
---
