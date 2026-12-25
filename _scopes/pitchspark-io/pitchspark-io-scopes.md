---
authorization_urls: []
description: ''
docs: https://pitchspark.io/llms-full.txt
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: PitchSpark Scopes
name_suffix: OAuth Scopes
note: Docs state there are no "read" or "write" scopes. The scopes_supported list in the live protected resource metadata (GET 200, 2026-12-25) matches these five exactly.
oauth_evidence: true
overview: 'PitchSpark publishes 5 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the PitchSpark API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: PitchSpark
provider_slug: pitchspark-io
schemes: []
scope_count: 5
scope_names:
- pitches:read
- pitches:submit
- intros:write
- watchlist:write
- searches:write
scopes:
- description: search and get_pitch (pitchspark_search_pitches_v3, pitchspark_get_pitch_v2)
  flows: []
  scope: pitches:read
- description: submit (pitchspark_submit_pitch_v1)
  flows: []
  scope: pitches:submit
- description: request_intro (pitchspark_request_intro_v1)
  flows: []
  scope: intros:write
- description: watch_pitch (pitchspark_watch_pitch_v1); also required by pitchspark_unwatch_pitch_v1
  flows: []
  scope: watchlist:write
- description: save_search (pitchspark_save_search_v1); also required by pitchspark_delete_saved_search_v1
  flows: []
  scope: searches:write
slug: pitchspark-io-scopes
source_filename: pitchspark-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://pitchspark.io/llms-full.txt\ndocs: https://pitchspark.io/llms-full.txt\nobserved: 'https://pitchspark.io/api/functions/pitchsparkMcp?oauth-protected-resource'\nscopes:\n- name: pitches:read\n  description: search and get_pitch (pitchspark_search_pitches_v3, pitchspark_get_pitch_v2)\n- name: pitches:submit\n  description: submit (pitchspark_submit_pitch_v1)\n- name: intros:write\n  description: request_intro (pitchspark_request_intro_v1)\n- name: watchlist:write\n  description: watch_pitch (pitchspark_watch_pitch_v1); also required by pitchspark_unwatch_pitch_v1\n- name: searches:write\n  description: save_search (pitchspark_save_search_v1); also required by pitchspark_delete_saved_search_v1\nnote: Docs state there are no \"read\" or \"write\" scopes. The scopes_supported list in the live protected resource metadata (GET 200, 2026-12-25) matches these five exactly.\n"
source_yaml_url: https://artifacts.apis.io/pitchspark-io/scopes/pitchspark-io-scopes.yml
summary_line: 5 scopes
tags:
- Company
- Startups
- Venture Capital
- Deal Flow
- Pitch Decks
- Fundraising
- Investors
- MCP
- Artificial Intelligence
token_bound: false
token_urls: []
---
