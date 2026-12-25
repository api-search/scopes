---
api_specs:
- filename: salvy-outgoing-webhooks-api-openapi.yml
  format: yaml
  label: Salvy Outgoing Webhooks API
  slug: salvy-outgoing-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salvy/openapi/salvy-outgoing-webhooks-api-openapi.yml
- filename: salvy-public-api-api-openapi.yml
  format: yaml
  label: Salvy Public API
  slug: salvy-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salvy/openapi/salvy-public-api-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.salvy.com.br/api-reference/v3/api-keys.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Salvy Scopes
name_suffix: OAuth Scopes
note: Salvy scopes are API-key permissions, not OAuth2 scopes in the spec (the spec declares only http bearer). Organization keys are created with a selected set of scopes; MCP API-key connections are bounded by the key scopes. Each v3 operation states its required scope in its description ("Escopo necessário"); this list is read from those 75 operation descriptions.
oauth_evidence: true
overview: 'Salvy publishes 47 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Salvy API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Salvy
provider_slug: salvy
schemes: []
scope_count: 47
scope_names:
- asset-statement:read
- asset-statement:send
- asset-statement:simulate-signature
- asset:archive
- asset:create
- asset:delete
- asset:read
- asset:update
- company:read
- cost-center:create
- cost-center:delete
- cost-center:read
- cost-center:update
- employee:create
- employee:delete
- employee:read
- employee:sync
- employee:update
- invoice:read
- phone-account-call:read
- phone-account-call:read-audio
- phone-account-call:read-transcript
- phone-account-group:create
- phone-account-group:delete
- phone-account-group:read
- phone-account-group:update
- phone-account-holder:create
- phone-account-holder:read
- phone-account-holder:update
- phone-account:block
- phone-account:cancel
- phone-account:create-mobile
- phone-account:create-mobile-did
- phone-account:read
- phone-account:read-esim
- phone-account:read-sms
- phone-account:reserve-mobile-did-number
- phone-account:simulate-sms
- phone-account:top-up
- phone-account:unblock
- phone-account:update
- plan:read
- task:read
- webhook-endpoint:create
- webhook-endpoint:delete
- webhook-endpoint:read
- webrtc:issue-token
scopes:
- description: ''
  flows: []
  scope: asset-statement:read
- description: ''
  flows: []
  scope: asset-statement:send
- description: ''
  flows: []
  scope: asset-statement:simulate-signature
- description: ''
  flows: []
  scope: asset:archive
- description: ''
  flows: []
  scope: asset:create
- description: ''
  flows: []
  scope: asset:delete
- description: ''
  flows: []
  scope: asset:read
- description: ''
  flows: []
  scope: asset:update
- description: ''
  flows: []
  scope: company:read
- description: ''
  flows: []
  scope: cost-center:create
- description: ''
  flows: []
  scope: cost-center:delete
- description: ''
  flows: []
  scope: cost-center:read
- description: ''
  flows: []
  scope: cost-center:update
- description: ''
  flows: []
  scope: employee:create
- description: ''
  flows: []
  scope: employee:delete
- description: ''
  flows: []
  scope: employee:read
- description: ''
  flows: []
  scope: employee:sync
- description: ''
  flows: []
  scope: employee:update
- description: ''
  flows: []
  scope: invoice:read
- description: ''
  flows: []
  scope: phone-account-call:read
- description: ''
  flows: []
  scope: phone-account-call:read-audio
- description: ''
  flows: []
  scope: phone-account-call:read-transcript
- description: ''
  flows: []
  scope: phone-account-group:create
- description: ''
  flows: []
  scope: phone-account-group:delete
- description: ''
  flows: []
  scope: phone-account-group:read
- description: ''
  flows: []
  scope: phone-account-group:update
- description: ''
  flows: []
  scope: phone-account-holder:create
- description: ''
  flows: []
  scope: phone-account-holder:read
- description: ''
  flows: []
  scope: phone-account-holder:update
- description: ''
  flows: []
  scope: phone-account:block
- description: ''
  flows: []
  scope: phone-account:cancel
- description: ''
  flows: []
  scope: phone-account:create-mobile
- description: ''
  flows: []
  scope: phone-account:create-mobile-did
- description: ''
  flows: []
  scope: phone-account:read
- description: ''
  flows: []
  scope: phone-account:read-esim
- description: ''
  flows: []
  scope: phone-account:read-sms
- description: ''
  flows: []
  scope: phone-account:reserve-mobile-did-number
- description: ''
  flows: []
  scope: phone-account:simulate-sms
- description: ''
  flows: []
  scope: phone-account:top-up
- description: ''
  flows: []
  scope: phone-account:unblock
- description: ''
  flows: []
  scope: phone-account:update
- description: ''
  flows: []
  scope: plan:read
- description: ''
  flows: []
  scope: task:read
- description: ''
  flows: []
  scope: webhook-endpoint:create
- description: ''
  flows: []
  scope: webhook-endpoint:delete
- description: ''
  flows: []
  scope: webhook-endpoint:read
- description: ''
  flows: []
  scope: webrtc:issue-token
slug: salvy-scopes
source_filename: salvy-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.salvy.com.br/api-reference/v3/openapi.json\ndocs: https://docs.salvy.com.br/api-reference/v3/api-keys.md\nname: Salvy API key scopes\nnote: Salvy scopes are API-key permissions, not OAuth2 scopes in the spec (the spec declares only http bearer). Organization keys are created with a selected set of scopes; MCP API-key connections are bounded\n  by the key scopes. Each v3 operation states its required scope in its description (\"Escopo necessário\"); this list is read from those 75 operation descriptions.\nscheme: api-key-permissions\nscopes:\n- name: asset-statement:read\n  operations:\n  - publicGetAssetStatementV3\n  - publicGetAssetStatementSignedFileV3\n  - publicListAssetStatementsV3\n- name: asset-statement:send\n  operations:\n  - publicSendAssetStatementV3\n- name: asset-statement:simulate-signature\n  operations:\n  - publicSimulateAssetStatementSignatureV3\n- name: asset:archive\n  operations:\n  - publicArchiveAssetV3\n\
  \  - publicUnarchiveAssetV3\n- name: asset:create\n  operations:\n  - publicCreateAssetV3\n- name: asset:delete\n  operations:\n  - publicDeleteAssetV3\n- name: asset:read\n  operations:\n  - publicListAssetsV3\n  - publicGetAssetV3\n- name: asset:update\n  operations:\n  - publicCreateAssetTimelineNoteV3\n  - publicUpdateAssetV3\n- name: company:read\n  operations:\n  - publicListCompaniesV3\n- name: cost-center:create\n  operations:\n  - publicCreateCostCenterV3\n- name: cost-center:delete\n  operations:\n  - publicDeleteCostCenterV3\n- name: cost-center:read\n  operations:\n  - publicListCostCentersV3\n  - publicGetCostCenterV3\n- name: cost-center:update\n  operations:\n  - publicUpdateCostCenterV3\n- name: employee:create\n  operations:\n  - publicCreateEmployeeV3\n- name: employee:delete\n  operations:\n  - publicDeleteEmployeeV3\n- name: employee:read\n  operations:\n  - publicListEmployeesV3\n  - publicGetEmployeeV3\n- name: employee:sync\n  operations:\n  - publicBatchSyncEmployeesV3\n\
  - name: employee:update\n  operations:\n  - publicCreateEmployeeTimelineNoteV3\n  - publicUpdateEmployeeV3\n- name: invoice:read\n  operations:\n  - publicGetInvoiceNfePdfV3\n  - publicGetInvoiceNfeXmlV3\n  - publicGetInvoicePdfV3\n  - publicGetInvoiceV3\n  - publicListInvoicesV3\n  - publicListInvoicePhoneAccountsV3\n- name: phone-account-call:read\n  operations:\n  - publicGetPhoneAccountCallV3\n  - publicListPhoneAccountCallsV3\n- name: phone-account-call:read-audio\n  operations:\n  - publicGetPhoneAccountCallAudioV3\n- name: phone-account-call:read-transcript\n  operations:\n  - publicGetPhoneAccountCallTranscriptV3\n- name: phone-account-group:create\n  operations:\n  - publicCreatePhoneAccountGroupV3\n- name: phone-account-group:delete\n  operations:\n  - publicDeletePhoneAccountGroupV3\n- name: phone-account-group:read\n  operations:\n  - publicListPhoneAccountGroupsV3\n  - publicGetPhoneAccountGroupV3\n- name: phone-account-group:update\n  operations:\n  - publicUpdatePhoneAccountGroupV3\n\
  - name: phone-account-holder:create\n  operations:\n  - publicCreatePhoneAccountHolderV3\n- name: phone-account-holder:read\n  operations:\n  - publicListPhoneAccountHoldersV3\n  - publicGetPhoneAccountHolderV3\n- name: phone-account-holder:update\n  operations:\n  - publicUpdatePhoneAccountHolderV3\n  - publicSetPhoneAccountHolderV3\n- name: phone-account:block\n  operations:\n  - publicBlockPhoneAccountV3\n- name: phone-account:cancel\n  operations:\n  - publicCancelPhoneAccountV3\n  - publicUnschedulePhoneAccountCancellationV3\n- name: phone-account:create-mobile\n  operations:\n  - publicActivatePhoneAccountV3\n  - publicCreateMobilePhoneAccountV3\n- name: phone-account:create-mobile-did\n  operations:\n  - publicCreateMobileDidPhoneAccountV3\n- name: phone-account:read\n  operations:\n  - publicListAreaCodesV3\n  - publicGetPhoneAccountBalanceV3\n  - publicGetPhoneAccountV3\n  - publicListPhoneAccountsV3\n- name: phone-account:read-esim\n  operations:\n  - publicGetPhoneAccountEsimV3\n\
  - name: phone-account:read-sms\n  operations:\n  - publicListPhoneAccountSmsMessagesV3\n- name: phone-account:reserve-mobile-did-number\n  operations:\n  - publicReserveMobileDidNumbersV3\n- name: phone-account:simulate-sms\n  operations:\n  - publicSimulatePhoneAccountSmsV3\n- name: phone-account:top-up\n  operations:\n  - publicTopUpPhoneAccountDataV3\n- name: phone-account:unblock\n  operations:\n  - publicUnblockPhoneAccountV3\n- name: phone-account:update\n  operations:\n  - publicBatchUpdatePhoneAccountsCostCenterV3\n  - publicCreatePhoneAccountTimelineNoteV3\n  - publicUpdatePhoneAccountV3\n- name: plan:read\n  operations:\n  - publicGetPlanV3\n  - publicListPlansV3\n- name: task:read\n  operations:\n  - publicGetTaskV3\n  - publicListTaskResultsV3\n- name: webhook-endpoint:create\n  operations:\n  - publicCreateWebhookEndpointV3\n- name: webhook-endpoint:delete\n  operations:\n  - publicDeleteWebhookEndpointV3\n- name: webhook-endpoint:read\n  operations:\n  - publicGetWebhookEndpointV3\n\
  \  - publicListWebhookEventTypesV3\n- name: webrtc:issue-token\n  operations:\n  - publicCreateWebrtcTokenV3\ndocs_related:\n- https://docs.salvy.com.br/mcp-guide/getting-started.md\n"
source_yaml_url: https://artifacts.apis.io/salvy/scopes/salvy-scopes.yml
summary_line: 47 scopes
tags:
- Company
- Telecommunications
- Mobile
- eSIM
- Virtual Numbers
- SMS
- Webhooks
- Brazil
token_bound: false
token_urls: []
---
