---
authorization_urls: []
description: ''
docs: https://help.simplify.jobs/articles/8107058-use-simplify-in-claude-chatgpt-codex-grok-and-gemini-mcp
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Simplify Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Simplify publishes 2 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Simplify API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Simplify
provider_slug: simplify
schemes: []
scope_count: 2
scope_names:
- mcp:read
- mcp:write
scopes:
- description: Search Simplify's job postings, and see your Simplify profile, job preferences, resumes, saved jobs and application tracker, job matches, and Autopilot settings, status and credits. Any use of Simplify's MCP server, including job search, needs this scope or mcp:write.
  flows: []
  scope: mcp:read
- description: 'Change your Simplify account: edit your profile, preferences, and resumes, save and update tracked jobs, and submit job applications through Autopilot, which spends Autopilot credits and can''t be undone. Also allows everything mcp:read allows.'
  flows: []
  scope: mcp:write
slug: simplify-scopes
source_filename: simplify-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://simplify.jobs/.well-known/poppy.json\ndocs: https://help.simplify.jobs/articles/8107058-use-simplify-in-claude-chatgpt-codex-grok-and-gemini-mcp\nissuer: https://api.simplify.jobs/v3/oauth\nscopes:\n- name: mcp:read\n  description: \"Search Simplify's job postings, and see your Simplify profile, job preferences, resumes, saved jobs and application tracker, job matches, and Autopilot settings, status and credits. Any use of Simplify's MCP server, including job search, needs this scope or mcp:write.\"\n  consent_label: Read your profile and job search (always on)\n  changes: none\n  personal_data: true\n- name: mcp:write\n  description: \"Change your Simplify account: edit your profile, preferences, and resumes, save and update tracked jobs, and submit job applications through Autopilot, which spends Autopilot credits and can't be undone. Also allows everything mcp:read allows.\"\n  consent_label: Apply and update your\
  \ profile\n  changes: irreversible\n  personal_data: true\n"
source_yaml_url: https://artifacts.apis.io/simplify/scopes/simplify-scopes.yml
summary_line: 2 scopes
tags:
- Company
- Job Search
- Careers
- Recruiting
- Artificial Intelligence
- Resume
- Browser Extension
- Human Resources
token_bound: false
token_urls: []
---
