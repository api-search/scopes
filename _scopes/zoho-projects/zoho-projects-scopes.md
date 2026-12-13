---
api_specs:
- filename: zoho-projects-openapi-generated.yml
  format: yaml
  label: Zoho Projects API
  slug: zoho-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-projects/openapi/_ae-authored/zoho-projects-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://projects.zoho.com/api-docs#scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Zoho Projects Scopes
name_suffix: OAuth Scopes
note: The V3 Scopes table lists these four as examples; it points to the Zoho OAuth Scopes page for the full format.
oauth_evidence: true
overview: 'Zoho Projects publishes 4 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Zoho Projects API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Zoho Projects
provider_slug: zoho-projects
schemes: []
scope_count: 4
scope_names:
- ZohoProjects.projects.READ
- ZohoProjects.projects.ALL
- ZohoProjects.tasks.ALL
- ZohoProjects.timesheets.ALL
scopes:
- description: Access project data (read-only)
  flows: []
  scope: ZohoProjects.projects.READ
- description: Full access to projects
  flows: []
  scope: ZohoProjects.projects.ALL
- description: Full access to tasks
  flows: []
  scope: ZohoProjects.tasks.ALL
- description: Full access to time logs
  flows: []
  scope: ZohoProjects.timesheets.ALL
slug: zoho-projects-scopes
source_filename: zoho-projects-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Zoho Projects OAuth scopes\ngenerated: '2026-11-25'\nmethod: searched\nsource: https://projects.zoho.com/api-docs#scopes\ndocs: https://projects.zoho.com/api-docs#scopes\nformat: ZohoProjects.<resource>.<operation>; multiple scopes comma-separated\nscopes:\n- name: ZohoProjects.projects.READ\n  description: Access project data (read-only)\n- name: ZohoProjects.projects.ALL\n  description: Full access to projects\n- name: ZohoProjects.tasks.ALL\n  description: Full access to tasks\n- name: ZohoProjects.timesheets.ALL\n  description: Full access to time logs\nnote: The V3 Scopes table lists these four as examples; it points to the Zoho OAuth Scopes page for the full format.\n"
source_yaml_url: https://artifacts.apis.io/zoho-projects/scopes/zoho-projects-scopes.yml
summary_line: 4 scopes
tags:
- Project Management
- Task
- Milestones
- Bug Tracking
- Time Tracking
- Team Collaboration
- Gantt Charts
- Timesheets
- Forums
- Documents
token_bound: false
token_urls: []
---
