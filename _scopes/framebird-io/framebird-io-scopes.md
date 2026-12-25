---
authorization_urls: []
description: ''
docs: https://framebird.io/help/general/ai-assistants
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Framebird Scopes
name_suffix: OAuth Scopes
note: Scope identifiers are taken verbatim from scopes_supported in the authorization-server metadata (17) and the protected-resource metadata (6, marked initial). The docs describe permissions in prose, not by scope name. The descriptions below repeat that prose; matching each prose permission to a scope name is our reading of the names, not something the docs state.
oauth_evidence: true
overview: 'Framebird publishes 17 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Framebird API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Framebird
provider_slug: framebird-io
schemes: []
scope_count: 17
scope_names:
- openid
- offline_access
- mcp
- content:read
- reviews:read
- content:write
- uploads:write
- shares:write
- content:delete
- requests:write
- team:create
- team:read
- team:invite
- team:write
- gallery-access:write
- originals:read
- activity:read
scopes:
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: Refresh tokens.
  flows: []
  scope: offline_access
- description: Access to the Framebird MCP server.
  flows: []
  scope: mcp
- description: Reading your content.
  flows: []
  scope: content:read
- description: Reading review summaries (aggregate review counts only).
  flows: []
  scope: reviews:read
- description: Creating and updating content.
  flows: []
  scope: content:write
- description: Uploading Media.
  flows: []
  scope: uploads:write
- description: Creating and updating public Shares.
  flows: []
  scope: shares:write
- description: Moving content to Trash (requested later, when first needed).
  flows: []
  scope: content:delete
- description: Creating Requests (requested later, when first needed).
  flows: []
  scope: requests:write
- description: Team management permission (asked for separately).
  flows: []
  scope: team:create
- description: Team management permission (asked for separately).
  flows: []
  scope: team:read
- description: Team management permission (asked for separately).
  flows: []
  scope: team:invite
- description: Team management permission (asked for separately).
  flows: []
  scope: team:write
- description: Managing Gallery access (asked for separately).
  flows: []
  scope: gallery-access:write
- description: Original downloads (asked for separately).
  flows: []
  scope: originals:read
- description: Activity history (asked for separately).
  flows: []
  scope: activity:read
slug: framebird-io-scopes
source_filename: framebird-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource:\n- https://api.framebird.io/.well-known/oauth-authorization-server/oauth\n- https://api.framebird.io/.well-known/oauth-protected-resource\ndocs: https://framebird.io/help/general/ai-assistants\nnote: >-\n  Scope identifiers are taken verbatim from scopes_supported in the authorization-server metadata (17) and the\n  protected-resource metadata (6, marked initial). The docs describe permissions in prose, not by scope name.\n  The descriptions below repeat that prose; matching each prose permission to a scope name is our reading of\n  the names, not something the docs state.\nscopes:\n- {name: openid, description: OpenID Connect sign-in., protected_resource: false}\n- {name: offline_access, description: Refresh tokens., protected_resource: false}\n- {name: mcp, description: Access to the Framebird MCP server., protected_resource: true}\n- {name: 'content:read', description: Reading your content., protected_resource: true, initial:\
  \ true}\n- {name: 'reviews:read', description: Reading review summaries (aggregate review counts only)., protected_resource: true, initial: true}\n- {name: 'content:write', description: Creating and updating content., protected_resource: true, initial: true}\n- {name: 'uploads:write', description: Uploading Media., protected_resource: true, initial: true}\n- {name: 'shares:write', description: Creating and updating public Shares., protected_resource: true, initial: true}\n- {name: 'content:delete', description: \"Moving content to Trash (requested later, when first needed).\", protected_resource: false}\n- {name: 'requests:write', description: \"Creating Requests (requested later, when first needed).\", protected_resource: false}\n- {name: 'team:create', description: Team management permission (asked for separately)., protected_resource: false}\n- {name: 'team:read', description: Team management permission (asked for separately)., protected_resource: false}\n- {name: 'team:invite', description:\
  \ Team management permission (asked for separately)., protected_resource: false}\n- {name: 'team:write', description: Team management permission (asked for separately)., protected_resource: false}\n- {name: 'gallery-access:write', description: Managing Gallery access (asked for separately)., protected_resource: false}\n- {name: 'originals:read', description: Original downloads (asked for separately)., protected_resource: false}\n- {name: 'activity:read', description: Activity history (asked for separately)., protected_resource: false}\n"
source_yaml_url: https://artifacts.apis.io/framebird-io/scopes/framebird-io-scopes.yml
summary_line: 17 scopes
tags:
- Company
- Creative Workflow
- Digital Asset Management
- Media Sharing
- Client Galleries
- Photography
- Cloud Storage
- Model Context Protocol
token_bound: false
token_urls: []
---
