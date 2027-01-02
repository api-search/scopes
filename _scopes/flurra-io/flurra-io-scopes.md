---
authorization_urls: []
description: ''
docs: https://www.flurra.io/connectors
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Flurra Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Flurra publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Flurra API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Flurra
provider_slug: flurra-io
schemes: []
scope_count: 10
scope_names:
- flurra:read
- flurra:write
- flurra:generate
- flurra:voice
- openid
- profile
- email
- public_metadata
- private_metadata
- offline_access
scopes:
- description: Read your workspaces, creator context, saved drafts, saved ideas, content plans, and video projects, including downloading original clips and rendered videos. These may include private footage, notes, and unpublished writing.
  flows: []
  scope: flurra:read
- description: Edit and render your video projects, save a hook to your Idea Bank, create and edit video script drafts, upload edited videos as new projects, and request reference-style edits using your Flurra allowance. Read access is still required.
  flows: []
  scope: flurra:write
- description: Advertised in the Flurra protected-resource document alongside read and write; consistent with the AI edit, AI first cut, and reference-style edit capabilities that consume Flurra AI allowance.
  flows: []
  scope: flurra:generate
- description: Advertised in the Flurra protected-resource document; consistent with the creator-voice capability (read the saved creator voice, audience, brand preferences, and recent content signals).
  flows: []
  scope: flurra:voice
- description: OpenID Connect sign-in scope issued by the Flurra authorization server.
  flows: []
  scope: openid
- description: End-user profile claims (name, picture, preferred_username).
  flows: []
  scope: profile
- description: End-user email and email_verified claim.
  flows: []
  scope: email
- description: Public account metadata exposed by the Flurra authorization server; Grok's custom connector requests this alongside flurra:read/flurra:write.
  flows: []
  scope: public_metadata
- description: Private account metadata exposed by the Flurra authorization server; Grok's custom connector requests this alongside flurra:read/flurra:write.
  flows: []
  scope: private_metadata
- description: OIDC offline access scope, which permits the client to receive a refresh token and continue to call Flurra on the user's behalf.
  flows: []
  scope: offline_access
slug: flurra-io-scopes
source_filename: flurra-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.flurra.io/.well-known/oauth-protected-resource\n- https://www.flurra.io/connectors\n- https://www.flurra.io/connectors/guides\n- https://clerk.flurra.io/.well-known/oauth-authorization-server\ndocs: https://www.flurra.io/connectors\nsummary: >-\n  OAuth scopes advertised by the Flurra protected-resource document and\n  described on the /connectors page. flurra:read and flurra:write are the\n  two scopes the /connectors page asks a human to consent to; flurra:generate\n  and flurra:voice are also listed in scopes_supported on the protected\n  resource. The OpenID Connect scopes (openid, profile, email,\n  public_metadata, private_metadata, offline_access) are offered by the\n  Flurra authorization server at clerk.flurra.io.\nscopes:\n- name: flurra:read\n  description: >-\n    Read your workspaces, creator context, saved drafts, saved ideas,\n    content plans, and video projects, including downloading original\
  \ clips\n    and rendered videos. These may include private footage, notes, and\n    unpublished writing.\n  required: true\n  source: https://www.flurra.io/connectors\n- name: flurra:write\n  description: >-\n    Edit and render your video projects, save a hook to your Idea Bank,\n    create and edit video script drafts, upload edited videos as new\n    projects, and request reference-style edits using your Flurra\n    allowance. Read access is still required.\n  required: false\n  requires:\n  - flurra:read\n  source: https://www.flurra.io/connectors\n- name: flurra:generate\n  description: >-\n    Advertised in the Flurra protected-resource document alongside read and\n    write; consistent with the AI edit, AI first cut, and reference-style\n    edit capabilities that consume Flurra AI allowance.\n  source: https://www.flurra.io/.well-known/oauth-protected-resource\n- name: flurra:voice\n  description: >-\n    Advertised in the Flurra protected-resource document; consistent with\n\
  \    the creator-voice capability (read the saved creator voice, audience,\n    brand preferences, and recent content signals).\n  source: https://www.flurra.io/.well-known/oauth-protected-resource\n- name: openid\n  description: OpenID Connect sign-in scope issued by the Flurra authorization server.\n  source: https://clerk.flurra.io/.well-known/oauth-authorization-server\n- name: profile\n  description: End-user profile claims (name, picture, preferred_username).\n  source: https://clerk.flurra.io/.well-known/oauth-authorization-server\n- name: email\n  description: End-user email and email_verified claim.\n  source: https://clerk.flurra.io/.well-known/oauth-authorization-server\n- name: public_metadata\n  description: >-\n    Public account metadata exposed by the Flurra authorization server;\n    Grok's custom connector requests this alongside flurra:read/flurra:write.\n  source: https://www.flurra.io/connectors/guides\n- name: private_metadata\n  description: >-\n    Private account\
  \ metadata exposed by the Flurra authorization server;\n    Grok's custom connector requests this alongside flurra:read/flurra:write.\n  source: https://www.flurra.io/connectors/guides\n- name: offline_access\n  description: >-\n    OIDC offline access scope, which permits the client to receive a\n    refresh token and continue to call Flurra on the user's behalf.\n  source: https://clerk.flurra.io/.well-known/oauth-authorization-server\nnotes:\n- >-\n  The protected-resource document at https://www.flurra.io/.well-known/oauth-protected-resource\n  is the authoritative scopes list for the Flurra MCP endpoint. Any scope\n  the client asks for that is not in that list will be refused by the\n  authorization server.\n"
source_yaml_url: https://artifacts.apis.io/flurra-io/scopes/flurra-io-scopes.yml
summary_line: 10 scopes
tags:
- Company
- AI Content Intelligence
- Short-Form Video
- Video Editing
- Social Media
- Content Planning
- Creator Tools
- MCP
- Scripting
token_bound: false
token_urls: []
---
