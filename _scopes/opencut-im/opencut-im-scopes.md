---
authorization_urls: []
description: ''
docs: https://opencut.im/mcp-server
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: OpenCut.im Scopes
name_suffix: OAuth Scopes
note: OpenCut.im declares four OAuth scopes in its OAuth 2.0 Authorization Server metadata document. They are the OpenID Connect sign-in scopes plus offline_access; the MCP server does not publish resource-specific scopes beyond these. The protected-resource metadata at /.well-known/oauth-protected-resource lists the same four as supported for the MCP endpoint.
oauth_evidence: true
overview: 'OpenCut.im publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the OpenCut.im API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: OpenCut.im
provider_slug: opencut-im
schemes: []
scope_count: 4
scope_names:
- openid
- profile
- email
- offline_access
scopes:
- description: OpenID Connect sign-in; required to receive an ID token identifying the signed-in OpenCut.im user.
  flows: []
  scope: openid
- description: Basic profile claims about the signed-in user (e.g. name).
  flows: []
  scope: profile
- description: The signed-in user's email address and email_verified claim.
  flows: []
  scope: email
- description: Issues a refresh token so the client can keep calling the MCP server after the access token expires (used by long-lived agents such as Claude Code, Cursor, ChatGPT, VS Code and Windsurf).
  flows: []
  scope: offline_access
slug: opencut-im-scopes
source_filename: opencut-im-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://opencut.im/.well-known/oauth-authorization-server\ndocs: https://opencut.im/mcp-server\nnote: |\n  OpenCut.im declares four OAuth scopes in its OAuth 2.0 Authorization Server metadata document.\n  They are the OpenID Connect sign-in scopes plus offline_access; the MCP server does not publish\n  resource-specific scopes beyond these. The protected-resource metadata at\n  /.well-known/oauth-protected-resource lists the same four as supported for the MCP endpoint.\nscopes:\n- name: openid\n  description: OpenID Connect sign-in; required to receive an ID token identifying the signed-in\n    OpenCut.im user.\n- name: profile\n  description: Basic profile claims about the signed-in user (e.g. name).\n- name: email\n  description: The signed-in user's email address and email_verified claim.\n- name: offline_access\n  description: Issues a refresh token so the client can keep calling the MCP server after the access\n    token\
  \ expires (used by long-lived agents such as Claude Code, Cursor, ChatGPT, VS Code and\n    Windsurf).\n"
source_yaml_url: https://artifacts.apis.io/opencut-im/scopes/opencut-im-scopes.yml
summary_line: 4 scopes
tags:
- Video Editing
- Browser-based Video Editor
- Timeline Editor
- AI Captions
- Caption Translation
- Text-to-Speech Voiceover
- MP4 Export
- Silence Remover
- MCP Server
token_bound: false
token_urls: []
---
