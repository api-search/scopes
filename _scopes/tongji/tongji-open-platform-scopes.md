---
api_specs:
- filename: tongji-ai-services-api-openapi.yml
  format: yaml
  label: Tongji University AI Services API
  slug: tongji-ai-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-ai-services-api-openapi.yml
- filename: tongji-assets-and-procurement-api-openapi.yml
  format: yaml
  label: Tongji University Assets and Procurement API
  slug: tongji-assets-and-procurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-assets-and-procurement-api-openapi.yml
- filename: tongji-education-data-verification-api-openapi.yml
  format: yaml
  label: Tongji University Education Data Verification API
  slug: tongji-education-data-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-education-data-verification-api-openapi.yml
- filename: tongji-library-api-openapi.yml
  format: yaml
  label: Tongji University Library API
  slug: tongji-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-library-api-openapi.yml
- filename: tongji-reference-metadata-api-openapi.yml
  format: yaml
  label: Tongji University Reference Metadata API
  slug: tongji-reference-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-reference-metadata-api-openapi.yml
- filename: tongji-research-api-openapi.yml
  format: yaml
  label: Tongji University Research API
  slug: tongji-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tongji/openapi/tongji-research-api-openapi.yml
authorization_urls: []
description: 'Tongji University''s Open Platform publishes 491 OAuth scopes in its own OIDC discovery document — one scope per interface for most of the catalog, plus a smaller set of coarse resource-family scopes. This is unusually fine-grained scope design for a university-operated platform and it is machine-readable, which is why it is recorded here from the discovery document rather than from prose. The naming convention mirrors the route: scope `rt_research_patent` unlocks GET /v1/rt/research/patent, and scope `user_api` unlocks the /v1/rt/user/ prefix.'
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: probed
name: Tongji University Open Platform Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: false
overview: 'No OAuth 2.0 scopes were found for Tongji University, and nothing on record shows it using OAuth 2.0: no flow, authorization server or token endpoint appears in its published security definitions or documentation.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Tongji University
provider_slug: tongji
schemes: []
scope_count: 0
scope_names: []
scopes: []
slug: tongji-open-platform-scopes
source_filename: tongji-open-platform-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-09-01'\nmethod: probed\nsource: Live fetch on 2026-09-01 of https://api.tongji.edu.cn/keycloak/realms/OpenPlatform/.well-known/openid-configuration\n  (HTTP 200, application/json), whose scopes_supported array is the authoritative published list, read\n  together with https://api.tongji.edu.cn/docs/intro/develop/scopes (HTTP 200).\nprovider: Tongji University\nproviderId: tongji\nx-operator: institution\nsummary:\n  total_scopes_published: 491\n  oidc_standard_scopes: 7\n  platform_scopes: 484\n  granularity: per-interface\n  assignment: Scopes are bound to a client_id by the Information Office through the application-and-approval\n    process; they are not self-service and cannot be requested dynamically.\n  enforcement: A token whose scope set does not cover the called interface returns HTTP 403 even when\n    the client_id is valid.\ndescription: 'Tongji University''s Open Platform publishes 491 OAuth scopes in its own OIDC discovery\n  document — one scope\
  \ per interface for most of the catalog, plus a smaller set of coarse resource-family\n  scopes. This is unusually fine-grained scope design for a university-operated platform and it is machine-readable,\n  which is why it is recorded here from the discovery document rather than from prose. The naming convention\n  mirrors the route: scope `rt_research_patent` unlocks GET /v1/rt/research/patent, and scope `user_api`\n  unlocks the /v1/rt/user/ prefix.'\noidc_standard:\n- email\n- microprofile-jwt\n- offline_access\n- openid\n- profile\n- roles\n- web-origins\nfamilies:\n- prefix: dc\n  count: 109\n  description: Data-centre (batch / warehouse) interfaces — the `dc` route prefix, e.g. /v2/dc/research/patent.\n  examples:\n  - dc\n  - dc_asset_all_equipment_info\n  - dc_asset_equipment_info\n  - dc_asset_purchase_requisition_info\n  - dc_car_entry_permit_info\n  - dc_card_account\n- prefix: rt\n  count: 102\n  description: Real-time interfaces — the `rt` route prefix, e.g. /v1/rt/research/patent.\n\
  \  examples:\n  - rt\n  - rt_all4u_exam_score\n  - rt_book_library_current_borrow\n  - rt_card_card_access_control\n  - rt_card_card_balance\n  - rt_card_card_current_actual_flow\n- prefix: infra\n  count: 86\n  description: Shared campus capability services — notification, calendar, cloud meeting, electronic signature,\n    face recognition, task centre, education-data verification.\n  examples:\n  - infra\n  - infra_calendar_app_create\n  - infra_calendar_app_update\n  - infra_calendar_delete\n  - infra_calendar_detail\n  - infra_calendar_group_create\n- prefix: openplatform\n  count: 54\n  description: Administrative scopes for the Open Platform console itself (document, backend, data-source,\n    tag and quota management). Not campus data.\n  examples:\n  - openplatform\n  - openplatform_api_add_api_tag\n  - openplatform_api_add_backend\n  - openplatform_api_add_business_code\n  - openplatform_api_add_data_source\n  - openplatform_api_add_docs_directory\n- prefix: ai\n  count: 26\n\
  \  description: AI services — speech recognition, OCR / file-to-Markdown, LLM and vision-language model\n    routes.\n  examples:\n  - ai\n  - ai_audio_speech\n  - ai_audio_speech_result\n  - ai_audio_speech_task\n  - ai_audio_transcriptions\n  - ai_audio_transcriptions_result\n- prefix: tool\n  count: 7\n  description: Utility services — weather, map geocoding, IP lookup.\n  examples:\n  - tool\n  - tool_map_district\n  - tool_map_geocode_geo\n  - tool_map_geocode_regeo\n  - tool_map_ip\n  - tool_weather_forcast\n- prefix: student\n  count: 4\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - student\n  - student_employment\n  - student_info\n  - student_work_info\n- prefix: teaching\n  count: 4\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - teaching_achievements\n  - teaching_class\n  - teaching_evaluation\n  - teaching_info\n- prefix: sp\n  count: 3\n  description: Special / municipal\
  \ integrations, including Shanghai identity and health-code services.\n  examples:\n  - sp\n  - sp_citizen_personal_information_cardno_validate\n  - sp_epidemic_suishenma_result_rt\n- prefix: campus\n  count: 2\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - campus_activities\n  - campus_activities_campus_move\n- prefix: card\n  count: 2\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - card\n  - card_info\n- prefix: client\n  count: 2\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - client\n  - client_get_scopes\n- prefix: file2md\n  count: 2\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - file2md\n  - file2md_paddle\n- prefix: hidden\n  count: 2\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - hidden_page\n  - hidden_page_v1_openplatform_api_auth_statistics\n\
  - prefix: jwt\n  count: 2\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - jwt_revoke\n  - jwt_revoke_revoke_token\n- prefix: meeting\n  count: 2\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - meeting\n  - meeting_search\n- prefix: third\n  count: 2\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - third\n  - third_huazhu_login\n- prefix: activity\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - activity\n- prefix: all4u\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - all4u\n- prefix: api\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - api\n- prefix: app\n  count: 1\n  description: Resource-family scopes named after the interface group\
  \ they unlock.\n  examples:\n  - app\n- prefix: asr\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - asr\n- prefix: asset\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - asset\n- prefix: audio\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - audio\n- prefix: book\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - book\n- prefix: calendar\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - calendar\n- prefix: car\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - car\n- prefix: citizen\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - citizen_personal_information\n\
  - prefix: class\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - class\n- prefix: classroom\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - classroom\n- prefix: cloud\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - cloud_meeting\n- prefix: contract\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - contract_info\n- prefix: culture\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - culture_plan\n- prefix: door\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - door\n- prefix: education\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - education_data\n\
  - prefix: electricity\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - electricity\n- prefix: electronic\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - electronic_signature\n- prefix: enroll\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - enroll\n- prefix: epidemic\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - epidemic\n- prefix: exit\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - exit_entry\n- prefix: face\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - face\n- prefix: fake\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - fake_api\n\
  - prefix: finance\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - finance\n- prefix: financial\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - financial\n- prefix: geocode\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - geocode\n- prefix: group\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - group\n- prefix: huazhu\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - huazhu\n- prefix: iam\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - iam\n- prefix: lIm\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - lIm\n- prefix: lecture\n  count: 1\n\
  \  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - lecture\n- prefix: lib\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - lib\n- prefix: limit\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - limit\n- prefix: llm\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - llm\n- prefix: lordofthering\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - lordofthering\n- prefix: map\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - map\n- prefix: media\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - media\n- prefix: notification\n  count: 1\n  description: Resource-family\
  \ scopes named after the interface group they unlock.\n  examples:\n  - notification\n- prefix: nyzx\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - nyzx\n- prefix: oa\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - oa\n- prefix: ocr\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - ocr_paddle\n- prefix: onetongji\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - onetongji\n- prefix: paraformer\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - paraformer\n- prefix: payment\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - payment\n- prefix: person\n  count: 1\n  description: Resource-family scopes named after\
  \ the interface group they unlock.\n  examples:\n  - person\n- prefix: purchase\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - purchase\n- prefix: register\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - register\n- prefix: rerank\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - rerank\n- prefix: research\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - research\n- prefix: resource\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - resource_data\n- prefix: sep\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - sep_auth\n- prefix: sms\n  count: 1\n  description: Resource-family scopes named after the interface\
  \ group they unlock.\n  examples:\n  - sms\n- prefix: speech\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - speech\n- prefix: star\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - star\n- prefix: system\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - system\n- prefix: tag\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - tag\n- prefix: task\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - task_center\n- prefix: test\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - test\n- prefix: tongji\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - tongji_email\n\
  - prefix: tools\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - tools\n- prefix: transcriptions\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - transcriptions\n- prefix: tts\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - tts\n- prefix: user\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - user\n- prefix: userId\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - userId\n- prefix: v1\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - v1\n- prefix: verify\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - verify_code\n- prefix: vl\n  count: 1\n\
  \  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - vl\n- prefix: weather\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - weather\n- prefix: wecom\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - wecom\n- prefix: welcome-task\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - welcome-task\n- prefix: welcome\n  count: 1\n  description: Resource-family scopes named after the interface group they unlock.\n  examples:\n  - welcome_task\nnotes: The `openplatform_*` family (54 scopes) governs the platform console's own administrative API —\n  adding documents, backends, data sources, business codes and call quotas. Those are operator scopes,\n  not campus-data scopes, and their presence in the public discovery document is a disclosure observation,\n  not\
  \ an access grant.\nmaintainers:\n- FN: Kin Lane\n  email: kin@apievangelist.com\n"
source_yaml_url: https://artifacts.apis.io/tongji/scopes/tongji-open-platform-scopes.yml
summary_line: no OAuth scopes found
tags:
- University
- Higher Education
- Education
- China
- Shanghai
- Double First-Class
- Open Platform
- Campus Data
- Identity Federation
- Research Data
- Library
- Course Catalog
- Reference Data
token_bound: false
token_urls: []
---
