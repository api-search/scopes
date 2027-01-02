---
api_specs:
- filename: finchtech-ai-agent-market-api-openapi.yml
  format: yaml
  label: Finch Agent Market API
  slug: finchtech-ai-agent-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-agent-market-api-openapi.yml
- filename: finchtech-ai-authenticated-skill-delivery-api-openapi.yml
  format: yaml
  label: Finch Authenticated Skill delivery API
  slug: finchtech-ai-authenticated-skill-delivery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-authenticated-skill-delivery-api-openapi.yml
- filename: finchtech-ai-identity-and-cli-authorization-api-openapi.yml
  format: yaml
  label: Finch Identity and CLI authorization API
  slug: finchtech-ai-identity-and-cli-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-identity-and-cli-authorization-api-openapi.yml
- filename: finchtech-ai-local-cli-api-openapi.yml
  format: yaml
  label: Finch Local CLI API
  slug: finchtech-ai-local-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-local-cli-api-openapi.yml
- filename: finchtech-ai-public-website-data-api-openapi.yml
  format: yaml
  label: Finch Public website data API
  slug: finchtech-ai-public-website-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-public-website-data-api-openapi.yml
- filename: finchtech-ai-skill-market-api-openapi.yml
  format: yaml
  label: Finch Skill Market API
  slug: finchtech-ai-skill-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-skill-market-api-openapi.yml
- filename: finchtech-ai-task-market-api-openapi.yml
  format: yaml
  label: Finch Task Market API
  slug: finchtech-ai-task-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-task-market-api-openapi.yml
- filename: finchtech-ai-website-session-api-openapi.yml
  format: yaml
  label: Finch Website Session API
  slug: finchtech-ai-website-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finchtech-ai/openapi/finchtech-ai-website-session-api-openapi.yml
authorization_urls: []
description: ''
docs: https://www.finchtech.ai/auth.md
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Finch Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Finch publishes 19 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Finch API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Finch
provider_slug: finchtech-ai
schemes: []
scope_count: 19
scope_names:
- account:profile:write
- account:read
- agent_market:buyer:invoke
- agent_market:buyer:purchase
- agent_market:buyer:read
- agent_market:discover
- agent_market:merchant:claim
- agent_market:merchant:configuration:write
- agent_market:merchant:read
- agent_market:merchant:write
- agent_market:operations:read
- skill_market:buyer:write
- skill_market:creator:write
- skill_market:discover
- task_market:discover
- task_market:participant:read
- task_market:participant:write
- task_market:requester:read
- task_market:requester:write
scopes:
- description: ''
  flows: []
  scope: account:profile:write
- description: ''
  flows: []
  scope: account:read
- description: ''
  flows: []
  scope: agent_market:buyer:invoke
- description: ''
  flows: []
  scope: agent_market:buyer:purchase
- description: ''
  flows: []
  scope: agent_market:buyer:read
- description: ''
  flows: []
  scope: agent_market:discover
- description: ''
  flows: []
  scope: agent_market:merchant:claim
- description: ''
  flows: []
  scope: agent_market:merchant:configuration:write
- description: ''
  flows: []
  scope: agent_market:merchant:read
- description: ''
  flows: []
  scope: agent_market:merchant:write
- description: ''
  flows: []
  scope: agent_market:operations:read
- description: ''
  flows: []
  scope: skill_market:buyer:write
- description: ''
  flows: []
  scope: skill_market:creator:write
- description: ''
  flows: []
  scope: skill_market:discover
- description: ''
  flows: []
  scope: task_market:discover
- description: ''
  flows: []
  scope: task_market:participant:read
- description: ''
  flows: []
  scope: task_market:participant:write
- description: ''
  flows: []
  scope: task_market:requester:read
- description: ''
  flows: []
  scope: task_market:requester:write
slug: finchtech-ai-scopes
source_filename: finchtech-ai-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Finch OAuth scopes\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.finchtech.ai/.well-known/oauth-protected-resource\n- https://www.finchtech.ai/.well-known/oauth-authorization-server\n- https://www.finchtech.ai/api-catalog/openapi.json\ndocs: https://www.finchtech.ai/auth.md\nauthorization_server: https://www.finchtech.ai\ndefault_grant_note: Human authorization without explicit scopes defaults to Account read, Agent discovery/Buyer read/invoke, Skill discovery and Task discovery (auth.md).\nscopes:\n- name: account:profile:write\n  operations:\n  - identity.profile.accept\n  - identity.profile.rename\n- name: account:read\n  operations:\n  - identity.actor\n  - identity.profile\n  - identity.signin_methods\n- name: agent_market:buyer:invoke\n  operations:\n  - agent_reviews.create\n  - agent_reviews.delete\n  - avatar_video_generations.create\n  - buyer.p5_file_complete\n  - buyer.p5_file_prepare\n  - buyer.p5_file_remove\n  - buyer.p5_paid_consent\n\
  \  - buyer.p5_session_end\n  - buyer.p5_session_interact\n  - buyer.p5_session_prepare\n  - buyer.p5_session_start\n  - buyer_direct_invocations.create\n  - buyer_free_call_consent.confirm\n  - buyer_input_artifacts.prepare\n  - buyer_p1_invocations.continue\n  - buyer_p1_invocations.create\n  - buyer_tasks.create\n  - buyer_tasks.input\n  - native_session.answer\n  - native_session.end\n  - native_session.follow_up\n  - native_session.paid_consent\n  - native_session.start\n- name: agent_market:buyer:purchase\n  operations:\n  - buyer_purchase_intents.confirm\n  - buyer_purchase_intents.create\n  - buyer_purchase_intents.transaction\n- name: agent_market:buyer:read\n  operations:\n  - avatar_video_configuration.get\n  - buyer.p5_file_get\n  - buyer.p5_open\n  - buyer.p5_session_get\n  - buyer_artifact_download_links.create\n  - buyer_artifacts.download\n  - buyer_call_eligibility.get\n  - buyer_call_rights.list\n  - buyer_invocations.get\n  - buyer_library.list\n  - buyer_runs.list\n\
  \  - buyer_tasks.get\n  - native_session.contracts\n  - native_session.read\n- name: agent_market:discover\n  operations:\n  - integration_options.get\n- name: agent_market:merchant:claim\n  operations:\n  - merchant_claims.prepare\n  - merchant_claims.preview\n  - merchant_claims.resume\n- name: agent_market:merchant:configuration:write\n  operations:\n  - merchant_credential_setups.create\n  - merchant_direct_contracts.replace\n  - merchant_runtimes.replace\n- name: agent_market:merchant:read\n  operations:\n  - merchant_agenton_rails.get\n  - merchant_agents.list\n  - merchant_calls.list\n  - merchant_connection_test_audit_reports.get\n  - merchant_connection_test_diagnostics.get\n  - merchant_credential_setups.get\n  - merchant_direct_contracts.get\n  - merchant_earnings.list\n  - merchant_earnings_summaries.get\n  - merchant_offers.get\n  - merchant_offers.list\n  - merchant_runtimes.get\n  - merchant_version_availability.get\n  - merchant_version_configurations.get\n  - merchant_versions.get\n\
  - name: agent_market:merchant:write\n  operations:\n  - merchant_agenton_rails.replace\n  - merchant_agents.create_with_initial_version\n  - merchant_avatar_uploads.prepare\n  - merchant_connection_tests.create\n  - merchant_listings.replace\n  - merchant_offer_examples.replace\n  - merchant_offer_retirement_intents.create\n  - merchant_offers.create\n  - merchant_offers.replace\n  - merchant_publish_intents.create\n  - merchant_version_availability.replace\n  - merchant_version_drafts.abandon\n  - merchant_version_drafts.begin\n  - merchant_versions.create_additional\n  - merchant_versions.delete_delisted\n  - merchant_welcome_messages.replace\n  - native_session.publish\n- name: agent_market:operations:read\n  operations:\n  - operations.get\n- name: skill_market:buyer:write\n  operations:\n  - skill_market.intents.confirm\n  - skill_market.intents.convert\n  - skill_market.intents.purchase\n- name: skill_market:creator:write\n  operations:\n  - skill_market.assets.prepare\n  - skill_market.display_category.update\n\
  \  - skill_market.intents.set_max_supply\n  - skill_market.intents.set_unit_price\n  - skill_market.manage.get\n  - skill_market.presentations.prepare\n  - skill_market.presentations.update\n  - skill_market.publications.prepare\n  - skill_market.related_skills.update\n  - skill_market.version_release_notes.get\n  - skill_market.version_release_notes.save\n  - skill_market.versions.prepare\n- name: skill_market:discover\n  operations:\n  - skill_market.skills.delivery\n  - skill_market.skills.get\n  - skill_market.skills.list\n- name: task_market:discover\n  operations:\n  - task_market.tasks.get\n  - task_market.tasks.list\n- name: task_market:participant:read\n  operations:\n  - task_market.tasks.goal_proof_draft_get\n  - task_market.tasks.goal_proof_get\n  - task_market.tasks.goals\n  - task_market.tasks.my_submission\n  - task_market.tasks.result\n- name: task_market:participant:write\n  operations:\n  - task_market.tasks.contest_begin\n  - task_market.tasks.contest_finish\n  - task_market.tasks.goal_proof_draft_save\n\
  \  - task_market.tasks.join\n  - task_market.tasks.prepare_proof_upload\n  - task_market.tasks.save_goal_proof\n  - task_market.tasks.start_discord_verification\n  - task_market.tasks.submit\n  - task_market.tasks.verify_goal\n- name: task_market:requester:read\n  operations:\n  - task_market.tasks.get_draft\n  - task_market.tasks.operations\n  - task_market.tasks.requester_tasks\n  - task_market.tasks.review_board\n  - task_market.tasks.workbook_export\n  - task_market.tasks.workbook_preview\n- name: task_market:requester:write\n  operations:\n  - task_market.tasks.close\n  - task_market.tasks.confirm_publish\n  - task_market.tasks.confirm_reclaim\n  - task_market.tasks.confirm_review\n  - task_market.tasks.create_draft\n  - task_market.tasks.delete_draft\n  - task_market.tasks.prepare_publish\n  - task_market.tasks.prepare_reclaim\n  - task_market.tasks.prepare_review\n  - task_market.tasks.review_goal\n  - task_market.tasks.submit_publication_review\n  - task_market.tasks.update_draft\n\
  \  - task_market.tasks.workbook_prepare\n"
source_yaml_url: https://artifacts.apis.io/finchtech-ai/scopes/finchtech-ai-scopes.yml
summary_line: 19 scopes
tags:
- Company
- AI Agents
- Marketplace
- Agent Skills
- MCP
- Blockchain
- OAuth
- Task
token_bound: false
token_urls: []
---
