---
authorization_urls: []
description: ''
docs: https://docs.extenshi.io/developers/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Extenshi Scopes
name_suffix: OAuth Scopes
note: Scopes from the authorization server metadata (scopes_supported, HTTP 200 on 2026-12-25); descriptions from the MCP docs tool table, which names the scope each write tool requires. The protected-resource document advertises only catalog.read and scan.run.
oauth_evidence: true
overview: 'Extenshi publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Extenshi API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Extenshi
provider_slug: extenshi-io
schemes: []
scope_count: 8
scope_names:
- catalog.read
- scan.run
- project.read
- project.write
- evidence.write
- hosted.write
- pay.read
- pay.write
scopes:
- description: Read the catalog, security findings and market stats on the user's behalf.
  flows: []
  scope: catalog.read
- description: Run security scans (advertised in the protected-resource metadata).
  flows: []
  scope: scan.run
- description: Read project state, e.g. get_browser_matrix.
  flows: []
  scope: project.read
- description: Change project metadata, e.g. apply_project_patch, create_project, propose_decision, create_ci_ingest_secret.
  flows: []
  scope: project.write
- description: Record project evidence bound to an artifact (record_project_evidence).
  flows: []
  scope: evidence.write
- description: Publish, verify and remove hosted pages, domains and translations (upsert_hosted_page, publish_landing_page, set_custom_domain ...).
  flows: []
  scope: hosted.write
- description: Read Pay applications, offers and license terms.
  flows: []
  scope: pay.read
- description: Change Pay license terms and offers (save_license_terms_draft, rollback_license_terms ...).
  flows: []
  scope: pay.write
slug: extenshi-io-scopes
source_filename: extenshi-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://mcp.extenshi.io/.well-known/oauth-authorization-server\ndocs: https://docs.extenshi.io/developers/mcp\nnote: Scopes from the authorization server metadata (scopes_supported, HTTP 200 on 2026-12-25); descriptions from\n  the MCP docs tool table, which names the scope each write tool requires. The protected-resource document advertises\n  only catalog.read and scan.run.\nscopes:\n- name: catalog.read\n  description: Read the catalog, security findings and market stats on the user's behalf.\n- name: scan.run\n  description: Run security scans (advertised in the protected-resource metadata).\n- name: project.read\n  description: Read project state, e.g. get_browser_matrix.\n- name: project.write\n  description: Change project metadata, e.g. apply_project_patch, create_project, propose_decision, create_ci_ingest_secret.\n- name: evidence.write\n  description: Record project evidence bound to an artifact (record_project_evidence).\n\
  - name: hosted.write\n  description: Publish, verify and remove hosted pages, domains and translations (upsert_hosted_page, publish_landing_page,\n    set_custom_domain ...).\n- name: pay.read\n  description: Read Pay applications, offers and license terms.\n- name: pay.write\n  description: Change Pay license terms and offers (save_license_terms_draft, rollback_license_terms ...).\n"
source_yaml_url: https://artifacts.apis.io/extenshi-io/scopes/extenshi-io-scopes.yml
summary_line: 8 scopes
tags:
- Browser Extension
- Security
- Developer Tools
- MCP
- CLI
- Catalog
- Agent Skills
- Chrome Extensions
token_bound: false
token_urls: []
---
