---
api_specs:
- filename: paketsoft-com-katalog-api-openapi.yml
  format: yaml
  label: PaketSoft Katalog API
  slug: paketsoft-com-katalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-katalog-api-openapi.yml
- filename: paketsoft-com-kuponlar-api-openapi.yml
  format: yaml
  label: PaketSoft Kuponlar API
  slug: paketsoft-com-kuponlar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-kuponlar-api-openapi.yml
- filename: paketsoft-com-m-teriler-api-openapi.yml
  format: yaml
  label: PaketSoft Müşteriler API
  slug: paketsoft-com-m-teriler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-m-teriler-api-openapi.yml
- filename: paketsoft-com-r-nler-api-openapi.yml
  format: yaml
  label: PaketSoft Ürünler API
  slug: paketsoft-com-r-nler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-r-nler-api-openapi.yml
- filename: paketsoft-com-rapor-api-openapi.yml
  format: yaml
  label: PaketSoft Rapor API
  slug: paketsoft-com-rapor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-rapor-api-openapi.yml
- filename: paketsoft-com-sipari-ler-api-openapi.yml
  format: yaml
  label: PaketSoft Siparişler API
  slug: paketsoft-com-sipari-ler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-sipari-ler-api-openapi.yml
- filename: paketsoft-com-webhooklar-api-openapi.yml
  format: yaml
  label: PaketSoft Webhooklar API
  slug: paketsoft-com-webhooklar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paketsoft-com/openapi/paketsoft-com-webhooklar-api-openapi.yml
authorization_urls: []
description: ''
docs: https://developer.paketsoft.com/mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: PaketSoft Scopes
name_suffix: OAuth Scopes
note: Scopes apply to the MCP OAuth 2.1 + PKCE flow; REST keys carry okuma or yazma scope (yazma opens all but eposta).
oauth_evidence: true
overview: 'PaketSoft publishes 7 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PaketSoft API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PaketSoft
provider_slug: paketsoft-com
schemes: []
scope_count: 7
scope_names:
- okuma
- katalog
- siparis
- musteri
- pazarlama
- tasarim
- eposta
scopes:
- description: Genel mağaza, ürün, stok, sipariş, tasarım ve kampanya okuma
  flows: []
  scope: okuma
- description: Ürün ve kategori yazma/silme
  flows: []
  scope: katalog
- description: Durum ve takip yazma
  flows: []
  scope: siparis
- description: Müşteri verisine erişim ve düzenleme
  flows: []
  scope: musteri
- description: Kampanya ve kupon yazma
  flows: []
  scope: pazarlama
- description: Tasarım, görsel, önizleme ve yayın
  flows: []
  scope: tasarim
- description: Kurumsal posta; yalnız OAuth ile açılabilir
  flows: []
  scope: eposta
slug: paketsoft-com-scopes
source_filename: paketsoft-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: PaketSoft MCP OAuth scopes\ngenerated: '2026-12-03'\nmethod: searched\nsource: https://developer.paketsoft.com/mcp\ndocs: https://developer.paketsoft.com/mcp\nnote: Scopes apply to the MCP OAuth 2.1 + PKCE flow; REST keys carry okuma or yazma scope (yazma opens all but eposta).\nscopes:\n- name: okuma\n  description: Genel mağaza, ürün, stok, sipariş, tasarım ve kampanya okuma\n- name: katalog\n  description: Ürün ve kategori yazma/silme\n- name: siparis\n  description: Durum ve takip yazma\n- name: musteri\n  description: Müşteri verisine erişim ve düzenleme\n- name: pazarlama\n  description: Kampanya ve kupon yazma\n- name: tasarim\n  description: Tasarım, görsel, önizleme ve yayın\n- name: eposta\n  description: Kurumsal posta; yalnız OAuth ile açılabilir\n"
source_yaml_url: https://artifacts.apis.io/paketsoft-com/scopes/paketsoft-com-scopes.yml
summary_line: 7 scopes
tags:
- E-Commerce
- Turkish
- Store
- Webhook
- MCP
- Order
- Inventory
token_bound: false
token_urls: []
---
