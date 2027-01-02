---
api_specs:
- filename: scoutforschools-com-access-tokens-api-openapi.yml
  format: yaml
  label: Scout Access tokens API
  slug: scoutforschools-com-access-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-access-tokens-api-openapi.yml
- filename: scoutforschools-com-attendance-api-openapi.yml
  format: yaml
  label: Scout Attendance API
  slug: scoutforschools-com-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-attendance-api-openapi.yml
- filename: scoutforschools-com-enrollment-invitations-api-openapi.yml
  format: yaml
  label: Scout Enrollment invitations API
  slug: scoutforschools-com-enrollment-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-enrollment-invitations-api-openapi.yml
- filename: scoutforschools-com-enrollment-submissions-api-openapi.yml
  format: yaml
  label: Scout Enrollment submissions API
  slug: scoutforschools-com-enrollment-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-enrollment-submissions-api-openapi.yml
- filename: scoutforschools-com-master-agreements-api-openapi.yml
  format: yaml
  label: Scout Master agreements API
  slug: scoutforschools-com-master-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-master-agreements-api-openapi.yml
- filename: scoutforschools-com-oneroster-1-1-api-openapi.yml
  format: yaml
  label: Scout OneRoster 1.1 API
  slug: scoutforschools-com-oneroster-1-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-oneroster-1-1-api-openapi.yml
- filename: scoutforschools-com-oneroster-1-2-api-openapi.yml
  format: yaml
  label: Scout OneRoster 1.2 API
  slug: scoutforschools-com-oneroster-1-2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-oneroster-1-2-api-openapi.yml
- filename: scoutforschools-com-staff-associations-api-openapi.yml
  format: yaml
  label: Scout Staff associations API
  slug: scoutforschools-com-staff-associations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scoutforschools-com/openapi/scoutforschools-com-staff-associations-api-openapi.yml
authorization_urls: []
description: ''
docs: https://docs.scoutforschools.com/api-reference/authentication
flows:
- client_credentials
kind: oauth-scopes
layout: scope
method: searched
name: Scout Scopes
name_suffix: OAuth Scopes
note: The OpenAPI models auth as http bearer, not an oauth2 securityScheme; the scopes are documented on the Authentication page. Aliases are also accepted with the https://purl.imsglobal.org/spec/or/v1p2/scope/ prefix.
oauth_evidence: true
overview: 'Scout publishes 21 OAuth 2.0 scopes via the client_credentials flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Scout API on a user''s behalf.


  Tokens are issued from https://api.teachwithscout.com/v1/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Scout
provider_slug: scoutforschools-com
schemes: []
scope_count: 21
scope_names:
- oneroster-orgs
- oneroster-schools
- oneroster-academic-sessions
- oneroster-classes
- oneroster-courses
- oneroster-enrollments
- oneroster-students
- oneroster-teachers
- oneroster-users
- oneroster-parents
- oneroster-demographics
- attendance-daily
- enrollment-invitations
- enrollment-submissions
- master-agreements
- student-tags
- student-staff-associations
- roster-core.readonly
- roster.readonly
- roster-demographics.readonly
- resource.readonly, gradebook.readonly, gradebook.createput, gradebook.delete
scopes:
- description: /ims/oneroster/{v1p1,v1p2}/orgs
  flows: []
  scope: oneroster-orgs
- description: /ims/oneroster/{v1p1,v1p2}/schools
  flows: []
  scope: oneroster-schools
- description: /ims/oneroster/{v1p1,v1p2}/academicSessions and terms
  flows: []
  scope: oneroster-academic-sessions
- description: /ims/oneroster/{v1p1,v1p2}/classes
  flows: []
  scope: oneroster-classes
- description: /ims/oneroster/{v1p1,v1p2}/courses
  flows: []
  scope: oneroster-courses
- description: /ims/oneroster/{v1p1,v1p2}/enrollments
  flows: []
  scope: oneroster-enrollments
- description: /ims/oneroster/{v1p1,v1p2}/students
  flows: []
  scope: oneroster-students
- description: /ims/oneroster/{v1p1,v1p2}/teachers
  flows: []
  scope: oneroster-teachers
- description: /ims/oneroster/{v1p1,v1p2}/users
  flows: []
  scope: oneroster-users
- description: /ims/oneroster/{v1p1,v1p2}/parents
  flows: []
  scope: oneroster-parents
- description: /ims/oneroster/{v1p1,v1p2}/demographics
  flows: []
  scope: oneroster-demographics
- description: /attendance/daily, /attendance/daily/bulk, /students/{studentId}/attendance
  flows: []
  scope: attendance-daily
- description: /enrollment/invitations
  flows: []
  scope: enrollment-invitations
- description: /enrollment/submissions and everything under it
  flows: []
  scope: enrollment-submissions
- description: /student/{studentId}/master-agreements/upload
  flows: []
  scope: master-agreements
- description: GET /student/{studentId}/tags (read only)
  flows: []
  scope: student-tags
- description: POST /student/{studentId}/staff-associations
  flows: []
  scope: student-staff-associations
- description: Every oneroster-* scope except oneroster-demographics
  flows: []
  scope: roster-core.readonly
- description: Every oneroster-* scope
  flows: []
  scope: roster.readonly
- description: oneroster-demographics
  flows: []
  scope: roster-demographics.readonly
- description: Nothing — accepted for compatibility, but Scout does not serve these endpoints
  flows: []
  scope: resource.readonly, gradebook.readonly, gradebook.createput, gradebook.delete
slug: scoutforschools-com-scopes
source_filename: scoutforschools-com-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.scoutforschools.com/api-reference/authentication.md\ndocs: https://docs.scoutforschools.com/api-reference/authentication\nflow: client_credentials\ntoken_url: https://api.teachwithscout.com/v1/oauth/token\nnote: The OpenAPI models auth as http bearer, not an oauth2 securityScheme; the scopes are documented on the Authentication page. Aliases are also accepted with the https://purl.imsglobal.org/spec/or/v1p2/scope/ prefix.\nscopes:\n- name: oneroster-orgs\n  description: /ims/oneroster/{v1p1,v1p2}/orgs\n- name: oneroster-schools\n  description: /ims/oneroster/{v1p1,v1p2}/schools\n- name: oneroster-academic-sessions\n  description: /ims/oneroster/{v1p1,v1p2}/academicSessions and terms\n- name: oneroster-classes\n  description: /ims/oneroster/{v1p1,v1p2}/classes\n- name: oneroster-courses\n  description: /ims/oneroster/{v1p1,v1p2}/courses\n- name: oneroster-enrollments\n  description: /ims/oneroster/{v1p1,v1p2}/enrollments\n\
  - name: oneroster-students\n  description: /ims/oneroster/{v1p1,v1p2}/students\n- name: oneroster-teachers\n  description: /ims/oneroster/{v1p1,v1p2}/teachers\n- name: oneroster-users\n  description: /ims/oneroster/{v1p1,v1p2}/users\n- name: oneroster-parents\n  description: /ims/oneroster/{v1p1,v1p2}/parents\n- name: oneroster-demographics\n  description: /ims/oneroster/{v1p1,v1p2}/demographics\n- name: attendance-daily\n  description: /attendance/daily, /attendance/daily/bulk, /students/{studentId}/attendance\n- name: enrollment-invitations\n  description: /enrollment/invitations\n- name: enrollment-submissions\n  description: /enrollment/submissions and everything under it\n- name: master-agreements\n  description: /student/{studentId}/master-agreements/upload\n- name: student-tags\n  description: GET /student/{studentId}/tags (read only)\n- name: student-staff-associations\n  description: POST /student/{studentId}/staff-associations\n- name: roster-core.readonly\n  alias: true\n  description:\
  \ Every oneroster-* scope except oneroster-demographics\n- name: roster.readonly\n  alias: true\n  description: Every oneroster-* scope\n- name: roster-demographics.readonly\n  alias: true\n  description: oneroster-demographics\n- name: resource.readonly, gradebook.readonly, gradebook.createput, gradebook.delete\n  alias: true\n  description: Nothing — accepted for compatibility, but Scout does not serve these endpoints\n"
source_yaml_url: https://artifacts.apis.io/scoutforschools-com/scopes/scoutforschools-com-scopes.yml
summary_line: 21 scopes · client_credentials
tags:
- Company
- Education
- K-12
- Student Information System
- OneRoster
- Rostering
- Enrollment
- Attendance
token_bound: false
token_urls:
- https://api.teachwithscout.com/v1/oauth/token
---
