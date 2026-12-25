---
api_specs:
- filename: kiwify-account-api-openapi.yml
  format: yaml
  label: Kiwify Account API
  slug: kiwify-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-account-api-openapi.yml
- filename: kiwify-affiliados-api-openapi.yml
  format: yaml
  label: Kiwify Affiliados API
  slug: kiwify-affiliados-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-affiliados-api-openapi.yml
- filename: kiwify-autenticacao-api-openapi.yml
  format: yaml
  label: Kiwify Autenticação API
  slug: kiwify-autenticacao-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-autenticacao-api-openapi.yml
- filename: kiwify-boleto-payments-api-openapi.yml
  format: yaml
  label: Kiwify Boleto Payments API
  slug: kiwify-boleto-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-boleto-payments-api-openapi.yml
- filename: kiwify-conta-api-openapi.yml
  format: yaml
  label: Kiwify Conta API
  slug: kiwify-conta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-conta-api-openapi.yml
- filename: kiwify-eventos-api-openapi.yml
  format: yaml
  label: Kiwify Eventos API
  slug: kiwify-eventos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-eventos-api-openapi.yml
- filename: kiwify-financeiro-api-openapi.yml
  format: yaml
  label: Kiwify Financeiro API
  slug: kiwify-financeiro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-financeiro-api-openapi.yml
- filename: kiwify-med-incoming-infractions-api-openapi.yml
  format: yaml
  label: Kiwify MED Incoming Infractions API
  slug: kiwify-med-incoming-infractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-med-incoming-infractions-api-openapi.yml
- filename: kiwify-med-outgoing-disputes-api-openapi.yml
  format: yaml
  label: Kiwify MED Outgoing Disputes API
  slug: kiwify-med-outgoing-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-med-outgoing-disputes-api-openapi.yml
- filename: kiwify-parcelado-api-openapi.yml
  format: yaml
  label: Kiwify Parcelado API
  slug: kiwify-parcelado-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-parcelado-api-openapi.yml
- filename: kiwify-pix-api-openapi.yml
  format: yaml
  label: Kiwify PIX API
  slug: kiwify-pix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-pix-api-openapi.yml
- filename: kiwify-pix-qr-codes-api-openapi.yml
  format: yaml
  label: Kiwify PIX QR Codes API
  slug: kiwify-pix-qr-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-pix-qr-codes-api-openapi.yml
- filename: kiwify-pix-refunds-api-openapi.yml
  format: yaml
  label: Kiwify PIX Refunds API
  slug: kiwify-pix-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-pix-refunds-api-openapi.yml
- filename: kiwify-produtos-api-openapi.yml
  format: yaml
  label: Kiwify Produtos API
  slug: kiwify-produtos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-produtos-api-openapi.yml
- filename: kiwify-transactions-api-openapi.yml
  format: yaml
  label: Kiwify Transactions API
  slug: kiwify-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-transactions-api-openapi.yml
- filename: kiwify-vendas-api-openapi.yml
  format: yaml
  label: Kiwify Vendas API
  slug: kiwify-vendas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-vendas-api-openapi.yml
- filename: kiwify-webhooks-api-openapi.yml
  format: yaml
  label: Kiwify Webhooks API
  slug: kiwify-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kiwify/openapi/kiwify-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.kiwify.com.br/api-reference/auth/oauth.md
flows:
- clientCredentials
kind: oauth-scopes
layout: scope
method: searched
name: Kiwify Scopes
name_suffix: OAuth Scopes
note: Public API scopes come from the OAuth token response example (scope "stats products events sales sales_refund financial affiliates webhooks") and the spec; the docs publish no per-scope description. The MCP server uses a separate, documented scope set (mcp_scopes).
oauth_evidence: true
overview: 'Kiwify publishes 9 OAuth 2.0 scopes via the clientCredentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Kiwify API on a user''s behalf.


  Tokens are issued from /oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Kiwify
provider_slug: kiwify
schemes:
- flows:
  - flow: clientCredentials
    tokenUrl: /oauth/token
  name: OAuth2
  source: openapi/kiwify-openapi.yml
scope_count: 9
scope_names:
- affiliates
- events
- financial
- products
- sales
- sales_refund
- scheduled_installments
- stats
- webhooks
scopes:
- description: affiliates
  flows:
  - clientCredentials
  scope: affiliates
- description: events
  flows:
  - clientCredentials
  scope: events
- description: financial
  flows:
  - clientCredentials
  scope: financial
- description: products
  flows:
  - clientCredentials
  scope: products
- description: sales
  flows:
  - clientCredentials
  scope: sales
- description: sales_refund
  flows:
  - clientCredentials
  scope: sales_refund
- description: scheduled_installments
  flows:
  - clientCredentials
  scope: scheduled_installments
- description: stats
  flows:
  - clientCredentials
  scope: stats
- description: webhooks
  flows:
  - clientCredentials
  scope: webhooks
slug: kiwify-scopes
source_filename: kiwify-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://docs.kiwify.com.br/api-reference/auth/oauth.md\nschemes:\n- name: OAuth2\n  source: openapi/kiwify-openapi.yml\n  flows:\n  - flow: clientCredentials\n    tokenUrl: /oauth/token\nscopes:\n- scope: affiliates\n  description: affiliates\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/kiwify-openapi.yml\n- scope: events\n  description: events\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/kiwify-openapi.yml\n- scope: financial\n  description: financial\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/kiwify-openapi.yml\n- scope: products\n  description: products\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/kiwify-openapi.yml\n- scope: sales\n  description: sales\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/kiwify-openapi.yml\n- scope: sales_refund\n  description: sales_refund\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/kiwify-openapi.yml\n- scope: scheduled_installments\n\
  \  description: scheduled_installments\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/kiwify-openapi.yml\n- scope: stats\n  description: stats\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/kiwify-openapi.yml\n- scope: webhooks\n  description: webhooks\n  flows:\n  - clientCredentials\n  sources:\n  - openapi/kiwify-openapi.yml\nderived_from: openapi/kiwify-openapi.yml\ndocs: https://docs.kiwify.com.br/api-reference/auth/oauth.md\nnote: Public API scopes come from the OAuth token response example (scope \"stats products events sales sales_refund\n  financial affiliates webhooks\") and the spec; the docs publish no per-scope description. The MCP server uses a\n  separate, documented scope set (mcp_scopes).\nmcp_scopes:\n  docs: https://docs.kiwify.com.br/mcp/permissoes.md\n  unchecked_by_default:\n  - products:delete\n  - students:delete\n  - members_area:delete\n  - subscriptions:delete\n  - sales:refund\n  - coproductions:delete\n  scopes:\n  - scope: store:read\n\
  \    description: Ver os dados da conta\n    collaborator_permission: Dashboard\n  - scope: products:read\n    description: Ver seus produtos\n    collaborator_permission: Produtos\n  - scope: products:write\n    description: Criar e editar produtos\n    collaborator_permission: Produtos\n  - scope: events:read\n    description: Ver os participantes dos eventos\n    collaborator_permission: Produtos ou Gerenciar ingressos\n  - scope: events:write\n    description: Inscrever participantes e reenviar ingressos\n    collaborator_permission: Produtos ou Gerenciar ingressos\n  - scope: members_area:read\n    description: Ver as áreas de membros, turmas e alunos\n    collaborator_permission: Área de Membros\n  - scope: members_area:write\n    description: Criar e editar áreas de membros, cursos e turmas, e matricular alunos\n    collaborator_permission: Área de Membros\n  - scope: sales:read\n    description: Ver vendas e assinaturas\n    collaborator_permission: Vendas\n  - scope: refunds:read\n\
  \    description: Ver pedidos de reembolso\n    collaborator_permission: Reembolsar vendas\n  - scope: reports:read\n    description: Ver relatórios\n    collaborator_permission: Relatórios\n  - scope: finance:read\n    description: Ver saldo e transferências\n    collaborator_permission: Financeiro\n  - scope: affiliates:read\n    description: Ver afiliados\n    collaborator_permission: Meus Afiliados\n  - scope: affiliates:write\n    description: Aprovar, bloquear e mudar a comissão de afiliados\n    collaborator_permission: Meus Afiliados\n  - scope: coproductions:read\n    description: Ver coproduções\n    collaborator_permission: Produtos\n  - scope: coproductions:write\n    description: Convidar coprodutores e aceitar convites\n    collaborator_permission: Produtos\n  - scope: products:delete\n    description: Excluir produtos, lotes, ofertas, planos, bumps e cupons, e pausar produtos\n    collaborator_permission: Produtos\n  - scope: students:delete\n    description: Remover alunos\
  \ das áreas de membros\n    collaborator_permission: Área de Membros\n  - scope: members_area:delete\n    description: Remover cursos e apagar áreas de membros\n    collaborator_permission: Área de Membros\n  - scope: subscriptions:delete\n    description: Cancelar assinaturas\n    collaborator_permission: Vendas\n  - scope: sales:refund\n    description: Reembolsar vendas\n    collaborator_permission: Reembolsar vendas\n  - scope: coproductions:delete\n    description: Cancelar coproduções e recusar convites\n    collaborator_permission: Produtos\n"
source_yaml_url: https://artifacts.apis.io/kiwify/scopes/kiwify-scopes.yml
summary_line: 9 scopes · clientCredentials
tags:
- Company
- Creator Economy
- Online Courses
- Digital Products
- Payments
- Checkout
- E-Commerce
- Brazil
- MCP
- Webhooks
token_bound: false
token_urls:
- /oauth/token
---
