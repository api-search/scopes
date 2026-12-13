---
api_specs:
- filename: simplyprint-io-openapi-generated.yml
  format: yaml
  label: SimplyPrint API
  slug: simplyprint-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplyprint-io/openapi/_ae-authored/simplyprint-io-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://apidocs.simplyprint.io/#permissions-and-scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: SimplyPrint Scopes
name_suffix: OAuth Scopes
note: 'OAuth2 scopes for partner/third-party apps (authorization URL https://simplyprint.io/panel/oauth2/authorize). The pipeline OpenAPI (_ae-authored) declares only the X-API-KEY scheme, so these come from the docs. Separately, every endpoint also checks a user PERMISSION key (170 listed under ## Permissions in llms.txt); a missing scope returns HTTP 403 code scope_required, a missing permission HTTP 400 code permission_required.'
oauth_evidence: true
overview: 'SimplyPrint publishes 28 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the SimplyPrint API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: SimplyPrint
provider_slug: simplyprint-io
schemes: []
scope_count: 28
scope_names:
- balance.read
- balance.write
- custom_fields.read
- custom_fields.write
- display_screens.read
- display_screens.write
- files.read
- files.temp_upload
- files.write
- print_history.read
- print_history.write
- printers.actions
- printers.read
- printers.write
- queue.read
- queue.write
- quota.read
- quota.write
- slicer.read
- slicer.write
- spools.read
- spools.write
- statistics.read
- tags.read
- tags.write
- user.read
- webhooks.read
- webhooks.write
scopes:
- description: View your balance history
  flows: []
  scope: balance.read
- description: Manage your balance
  flows: []
  scope: balance.write
- description: View your custom fields
  flows: []
  scope: custom_fields.read
- description: Manage your custom fields and their values
  flows: []
  scope: custom_fields.write
- description: View your display screens
  flows: []
  scope: display_screens.read
- description: Manage your display screens
  flows: []
  scope: display_screens.write
- description: View your files and folders
  flows: []
  scope: files.read
- description: Upload temporary files
  flows: []
  scope: files.temp_upload
- description: Manage your files and folders
  flows: []
  scope: files.write
- description: View your print history
  flows: []
  scope: print_history.read
- description: Manage your print history (archive, restore)
  flows: []
  scope: print_history.write
- description: Operate your printers
  flows: []
  scope: printers.actions
- description: View your printers' details
  flows: []
  scope: printers.read
- description: Manage your printers' details
  flows: []
  scope: printers.write
- description: View your print queue
  flows: []
  scope: queue.read
- description: Manage your print queue
  flows: []
  scope: queue.write
- description: View your quota
  flows: []
  scope: quota.read
- description: Manage your quota
  flows: []
  scope: quota.write
- description: View your slicer profiles
  flows: []
  scope: slicer.read
- description: Manage your slicer profiles
  flows: []
  scope: slicer.write
- description: View filament spools
  flows: []
  scope: spools.read
- description: Manage filament spools
  flows: []
  scope: spools.write
- description: View your print statistics
  flows: []
  scope: statistics.read
- description: View your custom tags
  flows: []
  scope: tags.read
- description: Manage your custom tags
  flows: []
  scope: tags.write
- description: View your user details
  flows: []
  scope: user.read
- description: View your webhooks
  flows: []
  scope: webhooks.read
- description: Manage your webhooks
  flows: []
  scope: webhooks.write
slug: simplyprint-io-scopes
source_filename: simplyprint-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://apidocs.simplyprint.io/llms.txt\ndocs: https://apidocs.simplyprint.io/#permissions-and-scopes\nname: SimplyPrint OAuth2 scopes\nnote: 'OAuth2 scopes for partner/third-party apps (authorization URL https://simplyprint.io/panel/oauth2/authorize). The pipeline OpenAPI (_ae-authored) declares only the X-API-KEY scheme, so these come\n  from the docs. Separately, every endpoint also checks a user PERMISSION key (170 listed under ## Permissions in llms.txt); a missing scope returns HTTP 403 code scope_required, a missing permission HTTP\n  400 code permission_required.'\nscopes:\n- name: balance.read\n  description: View your balance history\n- name: balance.write\n  description: Manage your balance\n- name: custom_fields.read\n  description: View your custom fields\n- name: custom_fields.write\n  description: Manage your custom fields and their values\n- name: display_screens.read\n  description: View your display screens\n\
  - name: display_screens.write\n  description: Manage your display screens\n- name: files.read\n  description: View your files and folders\n- name: files.temp_upload\n  description: Upload temporary files\n- name: files.write\n  description: Manage your files and folders\n- name: print_history.read\n  description: View your print history\n- name: print_history.write\n  description: Manage your print history (archive, restore)\n- name: printers.actions\n  description: Operate your printers\n- name: printers.read\n  description: View your printers' details\n- name: printers.write\n  description: Manage your printers' details\n- name: queue.read\n  description: View your print queue\n- name: queue.write\n  description: Manage your print queue\n- name: quota.read\n  description: View your quota\n- name: quota.write\n  description: Manage your quota\n- name: slicer.read\n  description: View your slicer profiles\n- name: slicer.write\n  description: Manage your slicer profiles\n- name: spools.read\n\
  \  description: View filament spools\n- name: spools.write\n  description: Manage filament spools\n- name: statistics.read\n  description: View your print statistics\n- name: tags.read\n  description: View your custom tags\n- name: tags.write\n  description: Manage your custom tags\n- name: user.read\n  description: View your user details\n- name: webhooks.read\n  description: View your webhooks\n- name: webhooks.write\n  description: Manage your webhooks\npermission_count: 170\n"
source_yaml_url: https://artifacts.apis.io/simplyprint-io/scopes/simplyprint-io-scopes.yml
summary_line: 28 scopes
tags:
- Company
- 3D Printing
- Printer Management
- Fleet Management
- Manufacturing
- Cloud
- Webhook
- MCP
token_bound: false
token_urls: []
---
