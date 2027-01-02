---
api_specs:
- filename: avatrix-io-arquivos-api-openapi.yml
  format: yaml
  label: Avatrix Arquivos API
  slug: avatrix-io-arquivos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-arquivos-api-openapi.yml
- filename: avatrix-io-audio-api-openapi.yml
  format: yaml
  label: Avatrix Áudio API
  slug: avatrix-io-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-audio-api-openapi.yml
- filename: avatrix-io-catalogo-api-openapi.yml
  format: yaml
  label: Avatrix Catálogo API
  slug: avatrix-io-catalogo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-catalogo-api-openapi.yml
- filename: avatrix-io-chat-api-openapi.yml
  format: yaml
  label: Avatrix Chat API
  slug: avatrix-io-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-chat-api-openapi.yml
- filename: avatrix-io-imagem-api-openapi.yml
  format: yaml
  label: Avatrix Imagem API
  slug: avatrix-io-imagem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-imagem-api-openapi.yml
- filename: avatrix-io-influencers-api-openapi.yml
  format: yaml
  label: Avatrix Influencers API
  slug: avatrix-io-influencers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-influencers-api-openapi.yml
- filename: avatrix-io-leitura-api-openapi.yml
  format: yaml
  label: Avatrix Leitura API
  slug: avatrix-io-leitura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-leitura-api-openapi.yml
- filename: avatrix-io-pagamentos-api-openapi.yml
  format: yaml
  label: Avatrix Pagamentos API
  slug: avatrix-io-pagamentos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-pagamentos-api-openapi.yml
- filename: avatrix-io-paginas-api-openapi.yml
  format: yaml
  label: Avatrix Páginas API
  slug: avatrix-io-paginas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-paginas-api-openapi.yml
- filename: avatrix-io-piloto-api-openapi.yml
  format: yaml
  label: Avatrix Piloto API
  slug: avatrix-io-piloto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-piloto-api-openapi.yml
- filename: avatrix-io-social-api-openapi.yml
  format: yaml
  label: Avatrix Social API
  slug: avatrix-io-social-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-social-api-openapi.yml
- filename: avatrix-io-studio-api-openapi.yml
  format: yaml
  label: Avatrix Studio API
  slug: avatrix-io-studio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-studio-api-openapi.yml
- filename: avatrix-io-tokens-api-openapi.yml
  format: yaml
  label: Avatrix Tokens API
  slug: avatrix-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-tokens-api-openapi.yml
- filename: avatrix-io-util-api-openapi.yml
  format: yaml
  label: Avatrix Util API
  slug: avatrix-io-util-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-util-api-openapi.yml
- filename: avatrix-io-video-api-openapi.yml
  format: yaml
  label: Avatrix Vídeo API
  slug: avatrix-io-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-video-api-openapi.yml
- filename: avatrix-io-vozes-api-openapi.yml
  format: yaml
  label: Avatrix Vozes API
  slug: avatrix-io-vozes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/avatrix-io/openapi/avatrix-io-vozes-api-openapi.yml
authorization_urls: []
description: ''
docs: https://avatrix.io/api/docs/scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Avatrix Scopes
name_suffix: OAuth Scopes
note: Scopes are attached to personal av_ tokens created in the dashboard (/account/tokens), not OAuth scopes. The MCP server separately advertises OAuth scopes mcp and offline_access in /.well-known/oauth-protected-resource.
oauth_evidence: true
overview: 'Avatrix publishes 14 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Avatrix API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Avatrix
provider_slug: avatrix-io
schemes: []
scope_count: 14
scope_names:
- read:profile
- read:usage
- read:tasks
- read:subscriptions
- read:orders
- generate:image
- generate:video
- generate:audio
- create:credits
- create:subscriptions
- read:piloto
- write:piloto
- mcp
- offline_access
scopes:
- description: Dados do perfil do usuário
  flows: []
  scope: read:profile
- description: Saldo e uso de créditos
  flows: []
  scope: read:usage
- description: Tasks de geração e seus resultados
  flows: []
  scope: read:tasks
- description: Assinatura atual
  flows: []
  scope: read:subscriptions
- description: Histórico e status de cobranças
  flows: []
  scope: read:orders
- description: Geração e edição de imagens
  flows: []
  scope: generate:image
- description: Geração de vídeos
  flows: []
  scope: generate:video
- description: Síntese e conversão de voz
  flows: []
  scope: generate:audio
- description: Compra de créditos avulsos (PIX)
  flows: []
  scope: create:credits
- description: Criação de assinatura
  flows: []
  scope: create:subscriptions
- description: 'Piloto Automático: contas, publicações, resultados e caixa de entrada'
  flows: []
  scope: read:piloto
- description: 'Piloto Automático: responder DMs e comentários, ocultar, curtir, marcar lida'
  flows: []
  scope: write:piloto
- description: MCP server access (OAuth, from oauth-protected-resource)
  flows: []
  scope: mcp
- description: Refresh tokens for the MCP OAuth grant
  flows: []
  scope: offline_access
slug: avatrix-io-scopes
source_filename: avatrix-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Avatrix API token scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://avatrix.io/api/docs/scopes\ndocs: https://avatrix.io/api/docs/scopes\nnote: Scopes are attached to personal av_ tokens created in the dashboard (/account/tokens), not OAuth scopes. The MCP server separately advertises OAuth scopes mcp and offline_access in /.well-known/oauth-protected-resource.\nscopes:\n- name: read:profile\n  description: Dados do perfil do usuário\n  endpoints:\n  - GET /api/v1/profile\n- name: read:usage\n  description: Saldo e uso de créditos\n  endpoints:\n  - GET /api/v1/credits\n- name: read:tasks\n  description: Tasks de geração e seus resultados\n  endpoints:\n  - GET /api/v1/tasks\n  - GET /api/v1/tasks/:id\n- name: read:subscriptions\n  description: Assinatura atual\n  endpoints:\n  - GET /api/v1/subscriptions\n- name: read:orders\n  description: Histórico e status de cobranças\n  endpoints:\n  - GET /api/v1/orders\n  - GET /api/v1/orders/:id\n- name: generate:image\n\
  \  description: Geração e edição de imagens\n  endpoints:\n  - POST /api/v1/generate/image\n  - image-edit\n  - character-replace\n  - background-remove\n  - skin-enhance\n  - image-upscale\n  - influencer\n- name: generate:video\n  description: Geração de vídeos\n  endpoints:\n  - POST /api/v1/generate/video-creative\n  - video-ugc\n  - video-imitate\n- name: generate:audio\n  description: Síntese e conversão de voz\n  endpoints:\n  - POST /api/v1/generate/voice\n  - voice-change\n- name: create:credits\n  description: Compra de créditos avulsos (PIX)\n  endpoints:\n  - POST /api/v1/credits\n- name: create:subscriptions\n  description: Criação de assinatura\n  endpoints:\n  - POST /api/v1/subscriptions\n- name: read:piloto\n  description: 'Piloto Automático: contas, publicações, resultados e caixa de entrada'\n  endpoints:\n  - GET /api/v1/piloto/inbox/conversations\n  - GET /api/v1/piloto/inbox/comments\n- name: write:piloto\n  description: 'Piloto Automático: responder DMs e comentários,\
  \ ocultar, curtir, marcar lida'\n  endpoints:\n  - POST /api/v1/piloto/inbox/conversations/:conversationId/messages\n  - POST /api/v1/piloto/inbox/comments/:postId\n- name: mcp\n  description: MCP server access (OAuth, from oauth-protected-resource)\n  endpoints:\n  - https://avatrix.io/mcp\n- name: offline_access\n  description: Refresh tokens for the MCP OAuth grant\n  endpoints:\n  - https://avatrix.io/mcp\n"
source_yaml_url: https://artifacts.apis.io/avatrix-io/scopes/avatrix-io-scopes.yml
summary_line: 14 scopes
tags:
- Company
- Artificial Intelligence
- Generative AI
- AI Influencers
- Image Generation
- Video Generation
- Voice
- Text-to-Speech
- UGC
- Social Media
- MCP
- Brazil
token_bound: false
token_urls: []
---
