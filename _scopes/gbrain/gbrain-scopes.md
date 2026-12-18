---
authorization_urls: []
description: ''
docs: https://gbrain.io/docs/tools/permissions
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: GBrain Scopes
name_suffix: OAuth Scopes
note: scopes_supported as advertised by the RFC 9728 protected-resource metadata (also in the authorization-server metadata). Descriptions are not published per scope; the docs describe levels (Off, Read, Draft, Read & Write) per connector.
oauth_evidence: true
overview: 'GBrain publishes 52 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the GBrain API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: GBrain
provider_slug: gbrain
schemes: []
scope_count: 52
scope_names:
- agents:read
- agents:run
- app:full
- app:read
- calendar:full
- calendar:read
- captain:on
- contacts:read
- crustdata:on
- databricks:read
- drive:full
- drive:read
- fax:on
- gmail:draft
- gmail:full
- gmail:manage
- gmail:read
- happenstance:on
- icloud:read
- linkedin:full
- linkedin:read
- memory:full
- memory:read
- omni:read
- onedrive:full
- onedrive:read
- outlook:draft
- outlook:full
- outlook:manage
- outlook:read
- outlookcal:full
- outlookcal:read
- perplexity:on
- plausible:read
- schedule:full
- schedule:read
- scrape:on
- search:on
- sharepoint:full
- sharepoint:read
- sharepoint:write
- teams:full
- teams:read
- teams:write
- video:on
- x:on
- xaccount:full
- xaccount:read
- zendesk:full
- zendesk:manage
- zendesk:note
- zendesk:read
scopes:
- description: ''
  flows: []
  scope: agents:read
- description: ''
  flows: []
  scope: agents:run
- description: ''
  flows: []
  scope: app:full
- description: ''
  flows: []
  scope: app:read
- description: ''
  flows: []
  scope: calendar:full
- description: ''
  flows: []
  scope: calendar:read
- description: ''
  flows: []
  scope: captain:on
- description: ''
  flows: []
  scope: contacts:read
- description: ''
  flows: []
  scope: crustdata:on
- description: ''
  flows: []
  scope: databricks:read
- description: ''
  flows: []
  scope: drive:full
- description: ''
  flows: []
  scope: drive:read
- description: ''
  flows: []
  scope: fax:on
- description: ''
  flows: []
  scope: gmail:draft
- description: ''
  flows: []
  scope: gmail:full
- description: ''
  flows: []
  scope: gmail:manage
- description: ''
  flows: []
  scope: gmail:read
- description: ''
  flows: []
  scope: happenstance:on
- description: ''
  flows: []
  scope: icloud:read
- description: ''
  flows: []
  scope: linkedin:full
- description: ''
  flows: []
  scope: linkedin:read
- description: ''
  flows: []
  scope: memory:full
- description: ''
  flows: []
  scope: memory:read
- description: ''
  flows: []
  scope: omni:read
- description: ''
  flows: []
  scope: onedrive:full
- description: ''
  flows: []
  scope: onedrive:read
- description: ''
  flows: []
  scope: outlook:draft
- description: ''
  flows: []
  scope: outlook:full
- description: ''
  flows: []
  scope: outlook:manage
- description: ''
  flows: []
  scope: outlook:read
- description: ''
  flows: []
  scope: outlookcal:full
- description: ''
  flows: []
  scope: outlookcal:read
- description: ''
  flows: []
  scope: perplexity:on
- description: ''
  flows: []
  scope: plausible:read
- description: ''
  flows: []
  scope: schedule:full
- description: ''
  flows: []
  scope: schedule:read
- description: ''
  flows: []
  scope: scrape:on
- description: ''
  flows: []
  scope: search:on
- description: ''
  flows: []
  scope: sharepoint:full
- description: ''
  flows: []
  scope: sharepoint:read
- description: ''
  flows: []
  scope: sharepoint:write
- description: ''
  flows: []
  scope: teams:full
- description: ''
  flows: []
  scope: teams:read
- description: ''
  flows: []
  scope: teams:write
- description: ''
  flows: []
  scope: video:on
- description: ''
  flows: []
  scope: x:on
- description: ''
  flows: []
  scope: xaccount:full
- description: ''
  flows: []
  scope: xaccount:read
- description: ''
  flows: []
  scope: zendesk:full
- description: ''
  flows: []
  scope: zendesk:manage
- description: ''
  flows: []
  scope: zendesk:note
- description: ''
  flows: []
  scope: zendesk:read
slug: gbrain-scopes
source_filename: gbrain-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: GBrain OAuth scopes\ngenerated: '2026-12-16'\nmethod: probed\nsource: https://gbrain.io/.well-known/oauth-protected-resource\ndocs: https://gbrain.io/docs/tools/permissions\nresource: https://gbrain.io/mcp\nnote: scopes_supported as advertised by the RFC 9728 protected-resource metadata (also\n  in the authorization-server metadata). Descriptions are not published per scope;\n  the docs describe levels (Off, Read, Draft, Read & Write) per connector.\nscopes:\n- name: agents:read\n  connector: agents\n  level: read\n- name: agents:run\n  connector: agents\n  level: run\n- name: app:full\n  connector: app\n  level: full\n- name: app:read\n  connector: app\n  level: read\n- name: calendar:full\n  connector: calendar\n  level: full\n- name: calendar:read\n  connector: calendar\n  level: read\n- name: captain:on\n  connector: captain\n  level: 'on'\n- name: contacts:read\n  connector: contacts\n  level: read\n- name: crustdata:on\n  connector: crustdata\n  level: 'on'\n- name:\
  \ databricks:read\n  connector: databricks\n  level: read\n- name: drive:full\n  connector: drive\n  level: full\n- name: drive:read\n  connector: drive\n  level: read\n- name: fax:on\n  connector: fax\n  level: 'on'\n- name: gmail:draft\n  connector: gmail\n  level: draft\n- name: gmail:full\n  connector: gmail\n  level: full\n- name: gmail:manage\n  connector: gmail\n  level: manage\n- name: gmail:read\n  connector: gmail\n  level: read\n- name: happenstance:on\n  connector: happenstance\n  level: 'on'\n- name: icloud:read\n  connector: icloud\n  level: read\n- name: linkedin:full\n  connector: linkedin\n  level: full\n- name: linkedin:read\n  connector: linkedin\n  level: read\n- name: memory:full\n  connector: memory\n  level: full\n- name: memory:read\n  connector: memory\n  level: read\n- name: omni:read\n  connector: omni\n  level: read\n- name: onedrive:full\n  connector: onedrive\n  level: full\n- name: onedrive:read\n  connector: onedrive\n  level: read\n- name: outlook:draft\n\
  \  connector: outlook\n  level: draft\n- name: outlook:full\n  connector: outlook\n  level: full\n- name: outlook:manage\n  connector: outlook\n  level: manage\n- name: outlook:read\n  connector: outlook\n  level: read\n- name: outlookcal:full\n  connector: outlookcal\n  level: full\n- name: outlookcal:read\n  connector: outlookcal\n  level: read\n- name: perplexity:on\n  connector: perplexity\n  level: 'on'\n- name: plausible:read\n  connector: plausible\n  level: read\n- name: schedule:full\n  connector: schedule\n  level: full\n- name: schedule:read\n  connector: schedule\n  level: read\n- name: scrape:on\n  connector: scrape\n  level: 'on'\n- name: search:on\n  connector: search\n  level: 'on'\n- name: sharepoint:full\n  connector: sharepoint\n  level: full\n- name: sharepoint:read\n  connector: sharepoint\n  level: read\n- name: sharepoint:write\n  connector: sharepoint\n  level: write\n- name: teams:full\n  connector: teams\n  level: full\n- name: teams:read\n  connector: teams\n\
  \  level: read\n- name: teams:write\n  connector: teams\n  level: write\n- name: video:on\n  connector: video\n  level: 'on'\n- name: x:on\n  connector: x\n  level: 'on'\n- name: xaccount:full\n  connector: xaccount\n  level: full\n- name: xaccount:read\n  connector: xaccount\n  level: read\n- name: zendesk:full\n  connector: zendesk\n  level: full\n- name: zendesk:manage\n  connector: zendesk\n  level: manage\n- name: zendesk:note\n  connector: zendesk\n  level: note\n- name: zendesk:read\n  connector: zendesk\n  level: read\n"
source_yaml_url: https://artifacts.apis.io/gbrain/scopes/gbrain-scopes.yml
summary_line: 52 scopes
tags:
- Company
- Artificial Intelligence
- Knowledge Management
- Memory
- Model Context Protocol
- Collaboration
- Command Line
token_bound: false
token_urls: []
---
