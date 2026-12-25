---
authorization_urls: []
description: ''
docs: https://developers.cafe24.com/app/front/app/develop/api/scope
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: The PlantEat Scopes
name_suffix: OAuth Scopes
note: Two scope sets are advertised. The MCP resource's protected-resource metadata lists three scopes; the authorization server's metadata lists a different set of Universal Commerce Protocol (dev.ucp.*) scopes. Descriptions are inferred from the names only, because neither document describes them and Cafe24's scope page is client-rendered and was not read.
oauth_evidence: true
overview: 'The PlantEat publishes 8 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the The PlantEat API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: The PlantEat
provider_slug: theplanteat
schemes: []
scope_count: 8
scope_names:
- openid
- mall.read_customer_order
- mall.write_customer_order
- dev.ucp.shopping.checkout:manage
- dev.ucp.shopping.cart:manage
- dev.ucp.shopping.order:read
- dev.ucp.shopping.catalog.search:read
- dev.ucp.shopping.catalog.lookup:read
scopes:
- description: OpenID Connect sign-in.
  flows: []
  scope: openid
- description: Read the signed-in customer's orders (the name matches the search-customer-orders and search-customer-order-detail tools).
  flows: []
  scope: mall.read_customer_order
- description: Change the signed-in customer's orders (the name matches the cancel-unpaid-order tool).
  flows: []
  scope: mall.write_customer_order
- description: ''
  flows: []
  scope: dev.ucp.shopping.checkout:manage
- description: ''
  flows: []
  scope: dev.ucp.shopping.cart:manage
- description: ''
  flows: []
  scope: dev.ucp.shopping.order:read
- description: ''
  flows: []
  scope: dev.ucp.shopping.catalog.search:read
- description: ''
  flows: []
  scope: dev.ucp.shopping.catalog.lookup:read
slug: theplanteat-scopes
source_filename: theplanteat-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://www.planteatshop.com/.well-known/oauth-protected-resource\n- https://planteat.cafe24api.com/.well-known/oauth-authorization-server\ndocs: https://developers.cafe24.com/app/front/app/develop/api/scope\nnote: Two scope sets are advertised. The MCP resource's protected-resource metadata lists three scopes; the authorization\n  server's metadata lists a different set of Universal Commerce Protocol (dev.ucp.*) scopes. Descriptions are inferred from\n  the names only, because neither document describes them and Cafe24's scope page is client-rendered and was not read.\nscopes:\n- name: openid\n  advertised_by: [protected-resource, authorization-server]\n  description: OpenID Connect sign-in.\n- name: mall.read_customer_order\n  advertised_by: [protected-resource]\n  description: Read the signed-in customer's orders (the name matches the search-customer-orders and search-customer-order-detail tools).\n- name: mall.write_customer_order\n\
  \  advertised_by: [protected-resource]\n  description: Change the signed-in customer's orders (the name matches the cancel-unpaid-order tool).\n- name: dev.ucp.shopping.checkout:manage\n  advertised_by: [authorization-server]\n- name: dev.ucp.shopping.cart:manage\n  advertised_by: [authorization-server]\n- name: dev.ucp.shopping.order:read\n  advertised_by: [authorization-server]\n- name: dev.ucp.shopping.catalog.search:read\n  advertised_by: [authorization-server]\n- name: dev.ucp.shopping.catalog.lookup:read\n  advertised_by: [authorization-server]\n"
source_yaml_url: https://artifacts.apis.io/theplanteat/scopes/theplanteat-scopes.yml
summary_line: 8 scopes
tags:
- Company
- Food Technology
- Plant-Based Food
- Alternative Protein
- Consumer Goods
- South Korea
token_bound: false
token_urls: []
---
