---
authorization_urls: []
description: ''
docs: https://brandgene.io/brandgene-mcp
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: BrandGene Scopes
name_suffix: OAuth Scopes
note: Scopes from the served RFC 9728 protected-resource and RFC 8414 authorization-server metadata; tool-to-scope mapping from the provider README tool table.
oauth_evidence: true
overview: 'BrandGene publishes 3 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the BrandGene API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: BrandGene
provider_slug: brandgene-io
schemes: []
scope_count: 3
scope_names:
- brandgene.context.read
- brandgene.context.write
- brandgene.generate
scopes:
- description: Read brand, product, campaign context, the marketing brief and account credits.
  flows: []
  scope: brandgene.context.read
- description: Create or update brand and product context.
  flows: []
  scope: brandgene.context.write
- description: Generate branded ad images; consumes BrandGene credits (6c 1K / 9c 2K / 19c 4K).
  flows: []
  scope: brandgene.generate
slug: brandgene-io-scopes
source_filename: brandgene-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://brandgene.io/.well-known/oauth-protected-resource/api/mcp/brandgene\n- https://brandgene.io/.well-known/oauth-authorization-server\n- https://github.com/ameryzhu/brandgene-context-mcp#tools\ndocs: https://brandgene.io/brandgene-mcp\nscopes:\n- name: brandgene.context.read\n  description: Read brand, product, campaign context, the marketing brief and account credits.\n  tools:\n  - get_brand_context\n  - get_product_context\n  - get_campaign_context\n  - get_marketing_brief\n  - get_account_credits\n- name: brandgene.context.write\n  description: Create or update brand and product context.\n  tools:\n  - upsert_brand_context\n  - upsert_product_context\n- name: brandgene.generate\n  description: Generate branded ad images; consumes BrandGene credits (6c 1K / 9c 2K / 19c 4K).\n  tools:\n  - generate_ad_image\nnote: Scopes from the served RFC 9728 protected-resource and RFC 8414 authorization-server metadata; tool-to-scope\n\
  \  mapping from the provider README tool table.\n"
source_yaml_url: https://artifacts.apis.io/brandgene-io/scopes/brandgene-io-scopes.yml
summary_line: 3 scopes
tags:
- Company
- Advertising
- Artificial Intelligence
- Image Generation
- E-Commerce
- Marketing
- MCP
- Brand Management
token_bound: false
token_urls: []
---
