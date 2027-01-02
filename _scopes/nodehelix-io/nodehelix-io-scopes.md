---
api_specs:
- filename: nodehelix-io-chat-api-openapi.yml
  format: yaml
  label: NodeHelix Chat API
  slug: nodehelix-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodehelix-io/openapi/nodehelix-io-chat-api-openapi.yml
- filename: nodehelix-io-images-api-openapi.yml
  format: yaml
  label: NodeHelix Images API
  slug: nodehelix-io-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodehelix-io/openapi/nodehelix-io-images-api-openapi.yml
- filename: nodehelix-io-models-api-openapi.yml
  format: yaml
  label: NodeHelix Models API
  slug: nodehelix-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodehelix-io/openapi/nodehelix-io-models-api-openapi.yml
- filename: nodehelix-io-videos-api-openapi.yml
  format: yaml
  label: NodeHelix Videos API
  slug: nodehelix-io-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodehelix-io/openapi/nodehelix-io-videos-api-openapi.yml
authorization_urls: []
description: ''
docs: https://nodehelix.io/skill.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: NodeHelix Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'NodeHelix publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the NodeHelix API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: NodeHelix
provider_slug: nodehelix-io
schemes: []
scope_count: 8
scope_names:
- read
- compute
- compute:destructive
- ssh
- images
- ai
- billing
- tickets
scopes:
- description: Inspect instances, metrics, SSH keys, custom images, AI catalog, wallet balance, and activity logs.
  flows: []
  scope: read
- description: Create, start, stop, reboot, rename, and renew VPS instances, and manage firewall rules and snapshots.
  flows: []
  scope: compute
- description: Terminate or isolate instances, reinstall operating systems, reset root passwords, and delete custom images.
  flows: []
  scope: compute:destructive
- description: Create, import, attach, detach, and delete SSH keys.
  flows: []
  scope: ssh
- description: Create, import, sync, export, and rename custom OS images.
  flows: []
  scope: images
- description: Run AI text, image, and video inference requests and manage AI API keys.
  flows: []
  scope: ai
- description: Create wallet top-up payment links and validate discount vouchers.
  flows: []
  scope: billing
- description: Open support tickets and post replies.
  flows: []
  scope: tickets
slug: nodehelix-io-scopes
source_filename: nodehelix-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: NodeHelix OAuth scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://nodehelix.io/.well-known/oauth-protected-resource; https://nodehelix.io/api/specs/catalog; https://nodehelix.io/skill.md\ndocs: https://nodehelix.io/skill.md\napplies_to: MCP server https://nodehelix.io/mcp and nh_ag_ agent tokens (the AI Gateway OpenAPI uses nh_sk_ bearer keys and declares no oauth2 scheme)\nscopes:\n- name: read\n  description: Inspect instances, metrics, SSH keys, custom images, AI catalog, wallet balance, and activity logs.\n- name: compute\n  description: Create, start, stop, reboot, rename, and renew VPS instances, and manage firewall rules and snapshots.\n- name: compute:destructive\n  description: Terminate or isolate instances, reinstall operating systems, reset root passwords, and delete custom images.\n- name: ssh\n  description: Create, import, attach, detach, and delete SSH keys.\n- name: images\n  description: Create, import, sync, export, and rename custom\
  \ OS images.\n- name: ai\n  description: Run AI text, image, and video inference requests and manage AI API keys.\n- name: billing\n  description: Create wallet top-up payment links and validate discount vouchers.\n- name: tickets\n  description: Open support tickets and post replies.\npresets:\n  observer:\n  - read\n  operator:\n  - read\n  - compute\n  - ssh\n  - images\n  - ai\n  - tickets\n  full:\n  - read\n  - compute\n  - compute:destructive\n  - ssh\n  - images\n  - ai\n  - billing\n  - tickets\n"
source_yaml_url: https://artifacts.apis.io/nodehelix-io/scopes/nodehelix-io-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Artificial Intelligence
- LLM
- Inference
- OpenAI-Compatible
- Cloud
- VPS
- MCP
- Image Generation
- Video Generation
- Indonesia
token_bound: false
token_urls: []
---
