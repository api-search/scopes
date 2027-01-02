---
api_specs:
- filename: wesing-default-api-openapi.yml
  format: yaml
  label: WeSing 基础类 API
  slug: wesing-default-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wesing/openapi/wesing-default-api-openapi.yml
authorization_urls: []
description: ''
docs: https://1ylpbhz7xq.apifox.cn/2354770m0
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: WeSing Scopes
name_suffix: OAuth Scopes
note: The OpenAPI declares no oauth2 scheme; the docs name a single OAuth scope used in the QR, web and H5 authorization flows.
oauth_evidence: true
overview: 'WeSing publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the WeSing API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: WeSing
provider_slug: wesing
schemes: []
scope_count: 2
scope_names:
- snsapi_login
- snsapi_userinfo
scopes:
- description: 网页应用/h5 授权登录范围 - the fixed scope for QR-code (light_qr_code) and kg.qq.com/node/openoauth authorization requests.
  flows: []
  scope: snsapi_login
- description: WeChat authorization scope (wx_scope) used as the default when the H5 flow goes through WeChat - 微信授权范围，不填默认为snsapi_userinfo.
  flows: []
  scope: snsapi_userinfo
slug: wesing-scopes
source_filename: wesing-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://1ylpbhz7xq.apifox.cn/2354770m0\ndocs: https://1ylpbhz7xq.apifox.cn/2354770m0\nnote: The OpenAPI declares no oauth2 scheme; the docs name a single OAuth scope used in the QR, web and H5 authorization flows.\nscopes:\n- name: snsapi_login\n  description: 网页应用/h5 授权登录范围 - the fixed scope for QR-code (light_qr_code) and kg.qq.com/node/openoauth authorization requests.\n- name: snsapi_userinfo\n  description: WeChat authorization scope (wx_scope) used as the default when the H5 flow goes through WeChat - 微信授权范围，不填默认为snsapi_userinfo.\n  provider: WeChat\n"
source_yaml_url: https://artifacts.apis.io/wesing/scopes/wesing-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Karaoke
- Music
- Social Media
- Live Streaming
- Mobile App
- Consumer
- Tencent Music
token_bound: false
token_urls: []
---
