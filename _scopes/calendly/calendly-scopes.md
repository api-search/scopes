---
api_specs:
- filename: calendly-webhook-api-asyncapi.yml
  format: yaml
  label: Calendly Webhook API
  slug: webhook-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/calendly/asyncapi/calendly-webhook-api-asyncapi.yml
- filename: calendly-availability-api-openapi.yml
  format: yaml
  label: Calendly Availability API
  slug: calendly-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-availability-api-openapi.yml
- filename: calendly-groups-api-openapi.yml
  format: yaml
  label: Calendly Groups API
  slug: calendly-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-groups-api-openapi.yml
- filename: calendly-organizations-api-openapi.yml
  format: yaml
  label: Calendly Organizations API
  slug: calendly-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-organizations-api-openapi.yml
- filename: calendly-shares-api-openapi.yml
  format: yaml
  label: Calendly Shares API
  slug: calendly-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-shares-api-openapi.yml
- filename: calendly-users-api-openapi.yml
  format: yaml
  label: Calendly Users API
  slug: calendly-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-users-api-openapi.yml
- filename: calendly-activitylog-api-openapi.yml
  format: yaml
  label: Calendly Activity Log API
  slug: calendly-activitylog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-activitylog-api-openapi.yml
- filename: calendly-contacts-api-openapi.yml
  format: yaml
  label: Calendly Contacts API
  slug: calendly-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-contacts-api-openapi.yml
- filename: calendly-datacompliance-api-openapi.yml
  format: yaml
  label: Calendly Data Compliance API
  slug: calendly-datacompliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-datacompliance-api-openapi.yml
- filename: calendly-eventtypes-api-openapi.yml
  format: yaml
  label: Calendly Event Types API
  slug: calendly-eventtypes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-eventtypes-api-openapi.yml
- filename: calendly-locations-api-openapi.yml
  format: yaml
  label: Calendly Locations API
  slug: calendly-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-locations-api-openapi.yml
- filename: calendly-notetaker-api-openapi.yml
  format: yaml
  label: Calendly Notetaker API
  slug: calendly-notetaker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-notetaker-api-openapi.yml
- filename: calendly-outgoingcommunications-api-openapi.yml
  format: yaml
  label: Calendly Outgoing Communications API
  slug: calendly-outgoingcommunications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-outgoingcommunications-api-openapi.yml
- filename: calendly-routingforms-api-openapi.yml
  format: yaml
  label: Calendly Routing Forms API
  slug: calendly-routingforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-routingforms-api-openapi.yml
- filename: calendly-scheduledevents-api-openapi.yml
  format: yaml
  label: Calendly Scheduled Events API
  slug: calendly-scheduledevents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-scheduledevents-api-openapi.yml
- filename: calendly-webhooks-api-openapi.yml
  format: yaml
  label: Calendly Webhooks API
  slug: calendly-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-webhooks-api-openapi.yml
- filename: calendly-scheduling-links-api-openapi.yml
  format: yaml
  label: Calendly Scheduling Links API
  slug: calendly-scheduling-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/calendly/openapi/calendly-scheduling-links-api-openapi.yml
authorization_urls: []
description: ''
docs: ''
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Calendly Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Calendly publishes 10 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Calendly API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Calendly
provider_slug: calendly
schemes: []
scope_count: 10
scope_names:
- availability:read
- availability:write
- event_types:read
- event_types:write
- locations:read
- routing_forms:read
- shares:read
- shares:write
- scheduled_events:read
- scheduled_events:write
scopes:
- description: Retrieve user and event-type availability.
  flows: []
  scope: availability:read
- description: Create and update availability schedules for users and event types, and update user meeting limits.
  flows: []
  scope: availability:write
- description: Retrieve event type details and available times.
  flows: []
  scope: event_types:read
- description: Create or update event types.
  flows: []
  scope: event_types:write
- description: Retrieve configured meeting locations.
  flows: []
  scope: locations:read
- description: Retrieve routing forms and submissions.
  flows: []
  scope: routing_forms:read
- description: Retrieve single-use scheduling links (Shares).
  flows: []
  scope: shares:read
- description: Create, customize, update, and delete a single-use scheduling link.
  flows: []
  scope: shares:write
- description: Retrieve scheduled events and event invitee information.
  flows: []
  scope: scheduled_events:read
- description: Create event invitees, cancel events or mark invitees as no-show.
  flows: []
  scope: scheduled_events:write
slug: calendly-scopes
source_filename: calendly-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: searched\nsource: https://developer.calendly.com/docs/authentication/scopes\nscopes:\n  - name: availability:read\n    description: Retrieve user and event-type availability.\n    type: read\n  - name: availability:write\n    description: Create and update availability schedules for users and event types, and update user meeting limits.\n    type: write\n  - name: event_types:read\n    description: Retrieve event type details and available times.\n    type: read\n  - name: event_types:write\n    description: Create or update event types.\n    type: write\n  - name: locations:read\n    description: Retrieve configured meeting locations.\n    type: read\n  - name: routing_forms:read\n    description: Retrieve routing forms and submissions.\n    type: read\n  - name: shares:read\n    description: Retrieve single-use scheduling links (Shares).\n    type: read\n  - name: shares:write\n    description: Create, customize, update, and delete a single-use\
  \ scheduling link.\n    type: write\n  - name: scheduled_events:read\n    description: Retrieve scheduled events and event invitee information.\n    type: read\n  - name: scheduled_events:write\n    description: Create event invitees, cancel events or mark invitees as no-show.\n    type: write\n"
source_yaml_url: https://artifacts.apis.io/calendly/scopes/calendly-scopes.yml
summary_line: 10 scopes
tags:
- Appointments
- Automation
- Booking
- Calendar
- Meetings
- Scheduling
token_bound: false
token_urls: []
---
