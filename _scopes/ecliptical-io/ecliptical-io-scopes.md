---
authorization_urls: []
description: ''
docs: https://voipms-mcp.ecliptical.io/scopes
flows:
- authorization_code
- refresh_token
- urn:ietf:params:oauth:grant-type:device_code
kind: oauth-scopes
layout: scope
method: searched
name: Ecliptical Software Scopes
name_suffix: OAuth Scopes
note: Scope list confirmed against scopes_supported in the served OAuth metadata (https://voipms-mcp.ecliptical.io/.well-known/oauth-protected-resource/mcp, HTTP 200). Descriptions are the scope catalog text; a trailing word or two may be the next section heading on the page. The docs state a full scope implies its :read scope ("Write implies read"); account and cdr grant read access only.
oauth_evidence: true
overview: 'Ecliptical Software publishes 34 OAuth 2.0 scopes via the authorization_code, refresh_token, and urn:ietf:params:oauth:grant-type:device_code flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the Ecliptical Software API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Ecliptical Software
provider_slug: ecliptical-io
schemes: []
scope_count: 34
scope_names:
- dids
- dids:read
- subaccount
- subaccount:read
- porting
- porting:read
- e911
- e911:read
- sms
- sms:read
- mms
- mms:read
- fax
- fax:read
- voicemail
- voicemail:read
- callflow
- callflow:read
- forwarding
- forwarding:read
- ivr
- ivr:read
- queue
- queue:read
- conference
- conference:read
- account
- account:read
- cdr
- reseller
- reseller:read
- phonebook
- phonebook:read
- reference
scopes:
- description: Manage phone numbers View and manage the phone numbers (DIDs) on your voip.ms account, order new ones, and search availability.
  flows: []
  scope: dids
- description: View phone numbers View the phone numbers (DIDs) on your voip.ms account and browse availability. This includes a number's port-out PIN and SMS gateway login when the app asks for them. Sub-accounts
  flows: []
  scope: dids:read
- description: Manage sub-accounts Create, update, and delete Session Initiation Protocol (SIP) sub-accounts, SIP URIs, and account locations, including the reseller client, package, and setup charge a sub-account is billed with.
  flows: []
  scope: subaccount
- description: View sub-accounts View Session Initiation Protocol (SIP) sub-accounts, registration status, SIP URIs, and locations. This includes sub-account passwords and device IP addresses when the app asks for them. Number porting (LNP)
  flows: []
  scope: subaccount:read
- description: Manage number porting Submit and manage Local Number Portability (LNP) ports and attachments.
  flows: []
  scope: porting
- description: View number porting View Local Number Portability (LNP) ports, status, and notes. This includes the account number and PIN at the current carrier when the app asks for them. E911 emergency service
  flows: []
  scope: porting:read
- description: Manage Enhanced 911 (E911) Provision, validate, update, and cancel Enhanced 911 (E911) emergency service on your phone numbers (DIDs).
  flows: []
  scope: e911
- description: View Enhanced 911 (E911) View Enhanced 911 (E911) emergency-service information for your phone numbers (DIDs). Messaging (SMS)
  flows: []
  scope: e911:read
- description: Send and read SMS messages Send SMS messages, read and delete your SMS message history, and manage SMS settings.
  flows: []
  scope: sms
- description: Read SMS messages Read your SMS message history. Messaging (MMS)
  flows: []
  scope: sms:read
- description: Send and read MMS Send MMS messages, read your MMS history, and delete messages.
  flows: []
  scope: mms
- description: Read MMS Read your MMS message history. Fax
  flows: []
  scope: mms:read
- description: Manage fax Send faxes, which voip.ms bills, order and cancel fax numbers, and manage fax folders, messages, and email-to-fax settings.
  flows: []
  scope: fax
- description: View fax View fax numbers, folders, and messages. This includes email-to-fax security codes when the app asks for them. Voicemail
  flows: []
  scope: fax:read
- description: Manage voicemail Create, update, and delete voicemail boxes and manage voicemail messages.
  flows: []
  scope: voicemail
- description: View voicemail View voicemail boxes and messages. This includes mailbox PINs when the app asks for them. Call flow & routing
  flows: []
  scope: voicemail:read
- description: Manage call flow Manage callbacks, ring groups, call hunting, parking, time conditions, Direct Inward System Access (DISA), recordings, recorded calls and their transcriptions, caller-ID filtering, and music on hold. This includes emailing a call recording to any address and turning text into a recording with Amazon Polly.
  flows: []
  scope: callflow
- description: View call flow View callbacks, ring groups, call hunting, time conditions, recordings, recorded calls and their transcriptions, and related call-flow settings. This includes DISA PINs when the app asks for them. Call forwarding
  flows: []
  scope: callflow:read
- description: Manage forwardings Create, update, and delete call-forwarding entries.
  flows: []
  scope: forwarding
- description: View forwardings View call-forwarding entries. IVR menus
  flows: []
  scope: forwarding:read
- description: Manage Interactive Voice Response (IVR) menus Create, update, and delete Interactive Voice Response (IVR) menus.
  flows: []
  scope: ivr
- description: View Interactive Voice Response (IVR) menus View Interactive Voice Response (IVR) menus. Call queues
  flows: []
  scope: ivr:read
- description: Manage call queues Create, update, and delete call queues and their members.
  flows: []
  scope: queue
- description: View call queues View call queues and their members. This includes queue passwords when the app asks for them. Conferences
  flows: []
  scope: queue:read
- description: Manage conferences Create, update, and delete conference bridges and their members and recordings.
  flows: []
  scope: conference
- description: View conferences View conference bridges, members, and recordings. This includes member PINs when the app asks for them. Account & billing
  flows: []
  scope: conference:read
- description: Account & billing View your account balance and transaction history. No tool changes them, so this grants the same as viewing them.
  flows: []
  scope: account
- description: View account & billing View your account balance and transaction history. Call records (CDR)
  flows: []
  scope: account:read
- description: View call records View Call Detail Records (CDR) for your account and reseller clients. This includes the IP address and user agent of the device on each call when the app asks for them. Reseller clients
  flows: []
  scope: cdr
- description: Manage reseller clients Create, update, and delete reseller client accounts and thresholds, assign phone and fax numbers to clients with the fees they are billed, and post charges or payments to a client's balance.
  flows: []
  scope: reseller
- description: View reseller clients View reseller client accounts, packages and their rates, balances, charges, deposits, and messaging usage. This includes client passwords when the app asks for them. Phonebook
  flows: []
  scope: reseller:read
- description: Manage phonebook Create, update, and delete phonebook entries and groups.
  flows: []
  scope: phonebook
- description: View phonebook View phonebook entries and groups. Reference data
  flows: []
  scope: phonebook:read
- description: View reference data View static reference catalogs (countries, states, rate centers, locales, codecs, and similar lookups). No private account data.
  flows: []
  scope: reference
slug: ecliptical-io-scopes
source_filename: ecliptical-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://voipms-mcp.ecliptical.io/scopes\ndocs: https://voipms-mcp.ecliptical.io/scopes\nnote: Scope list confirmed against scopes_supported in the served OAuth metadata (https://voipms-mcp.ecliptical.io/.well-known/oauth-protected-resource/mcp,\n  HTTP 200). Descriptions are the scope catalog text; a trailing word or two may be the next section heading on\n  the page. The docs state a full scope implies its :read scope (\"Write implies read\"); account and cdr grant read\n  access only.\nflows:\n- authorization_code\n- refresh_token\n- urn:ietf:params:oauth:grant-type:device_code\nscopes:\n- name: dids\n  access: write\n  description: Manage phone numbers View and manage the phone numbers (DIDs) on your voip.ms account, order new\n    ones, and search availability.\n- name: dids:read\n  access: read\n  description: View phone numbers View the phone numbers (DIDs) on your voip.ms account and browse availability.\n    This includes\
  \ a number's port-out PIN and SMS gateway login when the app asks for them. Sub-accounts\n- name: subaccount\n  access: write\n  description: Manage sub-accounts Create, update, and delete Session Initiation Protocol (SIP) sub-accounts, SIP\n    URIs, and account locations, including the reseller client, package, and setup charge a sub-account is billed\n    with.\n- name: subaccount:read\n  access: read\n  description: View sub-accounts View Session Initiation Protocol (SIP) sub-accounts, registration status, SIP URIs,\n    and locations. This includes sub-account passwords and device IP addresses when the app asks for them. Number\n    porting (LNP)\n- name: porting\n  access: write\n  description: Manage number porting Submit and manage Local Number Portability (LNP) ports and attachments.\n- name: porting:read\n  access: read\n  description: View number porting View Local Number Portability (LNP) ports, status, and notes. This includes the\n    account number and PIN at the current\
  \ carrier when the app asks for them. E911 emergency service\n- name: e911\n  access: write\n  description: Manage Enhanced 911 (E911) Provision, validate, update, and cancel Enhanced 911 (E911) emergency\n    service on your phone numbers (DIDs).\n- name: e911:read\n  access: read\n  description: View Enhanced 911 (E911) View Enhanced 911 (E911) emergency-service information for your phone numbers\n    (DIDs). Messaging (SMS)\n- name: sms\n  access: write\n  description: Send and read SMS messages Send SMS messages, read and delete your SMS message history, and manage\n    SMS settings.\n- name: sms:read\n  access: read\n  description: Read SMS messages Read your SMS message history. Messaging (MMS)\n- name: mms\n  access: write\n  description: Send and read MMS Send MMS messages, read your MMS history, and delete messages.\n- name: mms:read\n  access: read\n  description: Read MMS Read your MMS message history. Fax\n- name: fax\n  access: write\n  description: Manage fax Send faxes,\
  \ which voip.ms bills, order and cancel fax numbers, and manage fax folders,\n    messages, and email-to-fax settings.\n- name: fax:read\n  access: read\n  description: View fax View fax numbers, folders, and messages. This includes email-to-fax security codes when\n    the app asks for them. Voicemail\n- name: voicemail\n  access: write\n  description: Manage voicemail Create, update, and delete voicemail boxes and manage voicemail messages.\n- name: voicemail:read\n  access: read\n  description: View voicemail View voicemail boxes and messages. This includes mailbox PINs when the app asks for\n    them. Call flow & routing\n- name: callflow\n  access: write\n  description: Manage call flow Manage callbacks, ring groups, call hunting, parking, time conditions, Direct Inward\n    System Access (DISA), recordings, recorded calls and their transcriptions, caller-ID filtering, and music on\n    hold. This includes emailing a call recording to any address and turning text into a recording\
  \ with Amazon Polly.\n- name: callflow:read\n  access: read\n  description: View call flow View callbacks, ring groups, call hunting, time conditions, recordings, recorded calls\n    and their transcriptions, and related call-flow settings. This includes DISA PINs when the app asks for them.\n    Call forwarding\n- name: forwarding\n  access: write\n  description: Manage forwardings Create, update, and delete call-forwarding entries.\n- name: forwarding:read\n  access: read\n  description: View forwardings View call-forwarding entries. IVR menus\n- name: ivr\n  access: write\n  description: Manage Interactive Voice Response (IVR) menus Create, update, and delete Interactive Voice Response\n    (IVR) menus.\n- name: ivr:read\n  access: read\n  description: View Interactive Voice Response (IVR) menus View Interactive Voice Response (IVR) menus. Call queues\n- name: queue\n  access: write\n  description: Manage call queues Create, update, and delete call queues and their members.\n- name:\
  \ queue:read\n  access: read\n  description: View call queues View call queues and their members. This includes queue passwords when the app asks\n    for them. Conferences\n- name: conference\n  access: write\n  description: Manage conferences Create, update, and delete conference bridges and their members and recordings.\n- name: conference:read\n  access: read\n  description: View conferences View conference bridges, members, and recordings. This includes member PINs when\n    the app asks for them. Account & billing\n- name: account\n  access: read\n  description: Account & billing View your account balance and transaction history. No tool changes them, so this\n    grants the same as viewing them.\n- name: account:read\n  access: read\n  description: View account & billing View your account balance and transaction history. Call records (CDR)\n- name: cdr\n  access: read\n  description: View call records View Call Detail Records (CDR) for your account and reseller clients. This includes\n\
  \    the IP address and user agent of the device on each call when the app asks for them. Reseller clients\n- name: reseller\n  access: write\n  description: Manage reseller clients Create, update, and delete reseller client accounts and thresholds, assign\n    phone and fax numbers to clients with the fees they are billed, and post charges or payments to a client's balance.\n- name: reseller:read\n  access: read\n  description: View reseller clients View reseller client accounts, packages and their rates, balances, charges,\n    deposits, and messaging usage. This includes client passwords when the app asks for them. Phonebook\n- name: phonebook\n  access: write\n  description: Manage phonebook Create, update, and delete phonebook entries and groups.\n- name: phonebook:read\n  access: read\n  description: View phonebook View phonebook entries and groups. Reference data\n- name: reference\n  access: read\n  description: View reference data View static reference catalogs (countries, states,\
  \ rate centers, locales, codecs,\n    and similar lookups). No private account data.\n"
source_yaml_url: https://artifacts.apis.io/ecliptical-io/scopes/ecliptical-io-scopes.yml
summary_line: 34 scopes · authorization_code/refresh_token/urn:ietf:params:oauth:grant-type:device_code
tags:
- Company
- MCP
- Telephony
- VoIP
- SMS
- Voicemail
- Rust
- OAuth
token_bound: false
token_urls: []
---
