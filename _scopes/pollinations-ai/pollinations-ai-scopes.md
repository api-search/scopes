---
api_specs:
- filename: pollinations-ai-account-api-openapi.yml
  format: yaml
  label: Pollinations.ai Account API
  slug: pollinations-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-account-api-openapi.yml
- filename: pollinations-ai-audio-api-openapi.yml
  format: yaml
  label: Pollinations.ai Audio API
  slug: pollinations-ai-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-audio-api-openapi.yml
- filename: pollinations-ai-community-agents-api-openapi.yml
  format: yaml
  label: Pollinations.ai Community Agents API
  slug: pollinations-ai-community-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-community-agents-api-openapi.yml
- filename: pollinations-ai-community-models-api-openapi.yml
  format: yaml
  label: Pollinations.ai Community Models API
  slug: pollinations-ai-community-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-community-models-api-openapi.yml
- filename: pollinations-ai-embeddings-api-openapi.yml
  format: yaml
  label: Pollinations.ai Embeddings API
  slug: pollinations-ai-embeddings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-embeddings-api-openapi.yml
- filename: pollinations-ai-image-api-openapi.yml
  format: yaml
  label: Pollinations.ai Image API
  slug: pollinations-ai-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-image-api-openapi.yml
- filename: pollinations-ai-jobs-api-openapi.yml
  format: yaml
  label: Pollinations.ai Jobs API
  slug: pollinations-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-jobs-api-openapi.yml
- filename: pollinations-ai-media-pollinations-ai-api-openapi.yml
  format: yaml
  label: Pollinations.ai Media.pollinations.ai API
  slug: pollinations-ai-media-pollinations-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-media-pollinations-ai-api-openapi.yml
- filename: pollinations-ai-media-storage-api-openapi.yml
  format: yaml
  label: Pollinations.ai Media Storage API
  slug: pollinations-ai-media-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-media-storage-api-openapi.yml
- filename: pollinations-ai-models-api-openapi.yml
  format: yaml
  label: Pollinations.ai Models API
  slug: pollinations-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-models-api-openapi.yml
- filename: pollinations-ai-quests-api-openapi.yml
  format: yaml
  label: Pollinations.ai Quests API
  slug: pollinations-ai-quests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-quests-api-openapi.yml
- filename: pollinations-ai-realtime-api-openapi.yml
  format: yaml
  label: Pollinations.ai Realtime API
  slug: pollinations-ai-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-realtime-api-openapi.yml
- filename: pollinations-ai-safety-api-openapi.yml
  format: yaml
  label: Pollinations.ai Safety API
  slug: pollinations-ai-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-safety-api-openapi.yml
- filename: pollinations-ai-sandboxes-api-api-openapi.yml
  format: yaml
  label: Pollinations.ai Sandboxes API
  slug: pollinations-ai-sandboxes-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-sandboxes-api-api-openapi.yml
- filename: pollinations-ai-text-api-openapi.yml
  format: yaml
  label: Pollinations.ai Text API
  slug: pollinations-ai-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-text-api-openapi.yml
- filename: pollinations-ai-video-api-openapi.yml
  format: yaml
  label: Pollinations.ai Video API
  slug: pollinations-ai-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-video-api-openapi.yml
- filename: pollinations-ai-x402-prepaid-keys-api-openapi.yml
  format: yaml
  label: Pollinations.ai x402 Prepaid Keys API
  slug: pollinations-ai-x402-prepaid-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-x402-prepaid-keys-api-openapi.yml
- filename: pollinations-ai-3-d-api-openapi.yml
  format: yaml
  label: Pollinations.ai 3 D API
  slug: pollinations-ai-3-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pollinations-ai/openapi/pollinations-ai-3-d-api-openapi.yml
authorization_urls: []
description: ''
docs: https://gen.pollinations.ai/docs/tag/pollinations-pay
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Pollinations.ai Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares only bearer auth; these scopes come from the Pollinations Pay OAuth docs and the Account section. Generation needs no scope; model access and budget are separate key restrictions.
oauth_evidence: true
overview: 'Pollinations.ai publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Pollinations.ai API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Pollinations.ai
provider_slug: pollinations-ai
schemes: []
scope_count: 4
scope_names:
- profile
- usage
- keys
- machines
scopes:
- description: Name and email (also adds name/email to /api/oauth/userinfo).
  flows: []
  scope: profile
- description: Account balance and usage. On API keys this is account:usage, the read-only account-state scope for balances, usage, quests and earnings.
  flows: []
  scope: usage
- description: 'Account admin: list keys, create, edit or revoke keys within the key own limits, give new keys budget from its own, and manage the user agents and models. Starts unticked on the consent screen.'
  flows: []
  scope: keys
- description: Linux sandboxes (the alpha /alpha/e2b API requires a key with account:machines). Starts unticked on the consent screen.
  flows: []
  scope: machines
slug: pollinations-ai-scopes
source_filename: pollinations-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://gen.pollinations.ai/llms-full.txt\n- https://gen.pollinations.ai/docs/tag/pollinations-pay\ndocs: https://gen.pollinations.ai/docs/tag/pollinations-pay\nnote: The OpenAPI declares only bearer auth; these scopes come from the Pollinations Pay OAuth docs and the Account\n  section. Generation needs no scope; model access and budget are separate key restrictions.\nscopes:\n- name: profile\n  description: Name and email (also adds name/email to /api/oauth/userinfo).\n- name: usage\n  description: Account balance and usage. On API keys this is account:usage, the read-only account-state scope for\n    balances, usage, quests and earnings.\n  key_permission: account:usage\n- name: keys\n  description: 'Account admin: list keys, create, edit or revoke keys within the key own limits, give new keys budget\n    from its own, and manage the user agents and models. Starts unticked on the consent screen.'\n  key_permission: account:keys\n\
  - name: machines\n  description: Linux sandboxes (the alpha /alpha/e2b API requires a key with account:machines). Starts unticked\n    on the consent screen.\n  key_permission: account:machines\n"
source_yaml_url: https://artifacts.apis.io/pollinations-ai/scopes/pollinations-ai-scopes.yml
summary_line: 4 scopes
tags:
- Company
- Artificial Intelligence
- Generative AI
- Image Generation
- Text Generation
- Audio
- Video
- Open Source
- MCP
token_bound: false
token_urls: []
---
