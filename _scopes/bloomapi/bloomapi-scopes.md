---
api_specs:
- filename: bloomapi-audit-events-api-openapi.yml
  format: yaml
  label: BloomAPI Audit events API
  slug: bloomapi-audit-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-audit-events-api-openapi.yml
- filename: bloomapi-campaigns-api-openapi.yml
  format: yaml
  label: BloomAPI Campaigns API
  slug: bloomapi-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-campaigns-api-openapi.yml
- filename: bloomapi-conversations-api-openapi.yml
  format: yaml
  label: BloomAPI Conversations API
  slug: bloomapi-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-conversations-api-openapi.yml
- filename: bloomapi-member-events-api-openapi.yml
  format: yaml
  label: BloomAPI Member events API
  slug: bloomapi-member-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-member-events-api-openapi.yml
- filename: bloomapi-members-api-openapi.yml
  format: yaml
  label: BloomAPI Members API
  slug: bloomapi-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-members-api-openapi.yml
- filename: bloomapi-messages-api-openapi.yml
  format: yaml
  label: BloomAPI Messages API
  slug: bloomapi-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-messages-api-openapi.yml
- filename: bloomapi-organization-api-openapi.yml
  format: yaml
  label: BloomAPI Organization API
  slug: bloomapi-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-organization-api-openapi.yml
- filename: bloomapi-participants-api-openapi.yml
  format: yaml
  label: BloomAPI Participants API
  slug: bloomapi-participants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-participants-api-openapi.yml
- filename: bloomapi-patient-conversations-api-openapi.yml
  format: yaml
  label: BloomAPI Patient conversations API
  slug: bloomapi-patient-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patient-conversations-api-openapi.yml
- filename: bloomapi-patient-imports-api-openapi.yml
  format: yaml
  label: BloomAPI Patient imports API
  slug: bloomapi-patient-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patient-imports-api-openapi.yml
- filename: bloomapi-patient-messages-api-openapi.yml
  format: yaml
  label: BloomAPI Patient messages API
  slug: bloomapi-patient-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patient-messages-api-openapi.yml
- filename: bloomapi-patients-api-openapi.yml
  format: yaml
  label: BloomAPI Patients API
  slug: bloomapi-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-patients-api-openapi.yml
- filename: bloomapi-phone-numbers-api-openapi.yml
  format: yaml
  label: BloomAPI Phone numbers API
  slug: bloomapi-phone-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-phone-numbers-api-openapi.yml
- filename: bloomapi-profile-api-openapi.yml
  format: yaml
  label: BloomAPI Profile API
  slug: bloomapi-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-profile-api-openapi.yml
- filename: bloomapi-reactions-api-openapi.yml
  format: yaml
  label: BloomAPI Reactions API
  slug: bloomapi-reactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-reactions-api-openapi.yml
- filename: bloomapi-teams-api-openapi.yml
  format: yaml
  label: BloomAPI Teams API
  slug: bloomapi-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-teams-api-openapi.yml
- filename: bloomapi-users-api-openapi.yml
  format: yaml
  label: BloomAPI Users API
  slug: bloomapi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-users-api-openapi.yml
- filename: bloomapi-workspaces-api-openapi.yml
  format: yaml
  label: BloomAPI Workspaces API
  slug: bloomapi-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bloomapi/openapi/bloomapi-workspaces-api-openapi.yml
authorization_urls:
- https://app.bloomtext.com/oauth/authorize
description: ''
docs: ''
flows:
- authorizationCode
- clientCredentials
kind: oauth-scopes
layout: scope
method: derived
name: BloomAPI Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'BloomAPI publishes 8 OAuth 2.0 scopes via the authorizationCode and clientCredentials flows. Scopes are the fine-grained permissions an application requests at authorization time to act against the BloomAPI API on a user''s behalf.


  Tokens are issued from https://app.bloomtext.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BloomAPI
provider_slug: bloomapi
schemes:
- description: 'OAuth 2.0 in two flows. Authorization code with PKCE lets an app registered with BloomText act for a signed-in org admin, reaching the patient operations and the admin''s own conversations under /me. Client credentials is a second way for a server to authenticate an existing API key, with that key''s scopes. Send the access token as `Authorization: Bearer <token>`. Access tokens last 1 hour. Refresh tokens rotate on every use, expire after 90 days unused, and stop working 12 months after the user approved the app.'
  flows:
  - authorizationUrl: https://app.bloomtext.com/oauth/authorize
    flow: authorizationCode
    tokenUrl: https://app.bloomtext.com/oauth/token
  - flow: clientCredentials
    tokenUrl: https://app.bloomtext.com/oauth/token
  name: oauth2
  source: openapi/bloomapi-openapi.json
scope_count: 8
scope_names:
- members.read
- members.write
- messages.read
- messages.write
- offline_access
- patients.read
- patients.write
- teams.write
scopes:
- description: List workspaces, members and teams, and read member events.
  flows:
  - clientCredentials
  scope: members.read
- description: Add, change and remove members.
  flows:
  - clientCredentials
  scope: members.write
- description: Read patient messages and conversations in a time range, a message's delivery status, and phone numbers. With the authorization code flow, also the person's own conversations under /me, team chats included, plus reactions, participants, and the staff directory.
  flows:
  - authorizationCode
  - clientCredentials
  scope: messages.read
- description: Send messages to patients by patient ID or phone number (a new number creates the patient). With the authorization code flow, also send in the person's own conversations and react to messages. Grants no read access on its own.
  flows:
  - authorizationCode
  - clientCredentials
  scope: messages.write
- description: Issue a refresh token so the app can keep working while the user is signed out.
  flows:
  - authorizationCode
  scope: offline_access
- description: Read patient records, looked up by patient ID, phone number, or MRN.
  flows:
  - authorizationCode
  - clientCredentials
  scope: patients.read
- description: Create, update, delete, and import patient records.
  flows:
  - authorizationCode
  - clientCredentials
  scope: patients.write
- description: Add and remove people on teams.
  flows:
  - clientCredentials
  scope: teams.write
slug: bloomapi-scopes
source_filename: bloomapi-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: derived\nsource: openapi/bloomapi-openapi.json\nschemes:\n- name: oauth2\n  source: openapi/bloomapi-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.bloomtext.com/oauth/authorize\n    tokenUrl: https://app.bloomtext.com/oauth/token\n  - flow: clientCredentials\n    tokenUrl: https://app.bloomtext.com/oauth/token\n  description: 'OAuth 2.0 in two flows. Authorization code with PKCE lets an app registered\n    with BloomText act for a signed-in org admin, reaching the patient operations and the admin''s\n    own conversations under /me. Client credentials is a second way for a server to authenticate\n    an existing API key, with that key''s scopes. Send the access token as `Authorization: Bearer\n    <token>`. Access tokens last 1 hour. Refresh tokens rotate on every use, expire after 90\n    days unused, and stop working 12 months after the user approved the app.'\nscopes:\n- scope: members.read\n  description:\
  \ List workspaces, members and teams, and read member events.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/bloomapi-openapi.json\n- scope: members.write\n  description: Add, change and remove members.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/bloomapi-openapi.json\n- scope: messages.read\n  description: Read patient messages and conversations in a time range, a message's delivery\n    status, and phone numbers. With the authorization code flow, also the person's own conversations\n    under /me, team chats included, plus reactions, participants, and the staff directory.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/bloomapi-openapi.json\n- scope: messages.write\n  description: Send messages to patients by patient ID or phone number (a new number creates\n    the patient). With the authorization code flow, also send in the person's own conversations\n    and react to messages. Grants no read access on its own.\n  flows:\n \
  \ - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/bloomapi-openapi.json\n- scope: offline_access\n  description: Issue a refresh token so the app can keep working while the user is signed out.\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/bloomapi-openapi.json\n- scope: patients.read\n  description: Read patient records, looked up by patient ID, phone number, or MRN.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/bloomapi-openapi.json\n- scope: patients.write\n  description: Create, update, delete, and import patient records.\n  flows:\n  - authorizationCode\n  - clientCredentials\n  sources:\n  - openapi/bloomapi-openapi.json\n- scope: teams.write\n  description: Add and remove people on teams.\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/bloomapi-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/bloomapi/scopes/bloomapi-scopes.yml
summary_line: 8 scopes · authorizationCode/clientCredentials
tags:
- HIPAA Texting
- Patient Communication
- Healthcare Messaging
- Team Messaging
- Broadcast SMS
- Video Visits
- Patient API
token_bound: false
token_urls:
- https://app.bloomtext.com/oauth/token
---
