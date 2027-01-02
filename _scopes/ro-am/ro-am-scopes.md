---
api_specs:
- filename: ro-am-app-api-openapi.yml
  format: yaml
  label: Roam App API
  slug: ro-am-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-app-api-openapi.yml
- filename: ro-am-attendance-api-openapi.yml
  format: yaml
  label: Roam Attendance API
  slug: ro-am-attendance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-attendance-api-openapi.yml
- filename: ro-am-chat-api-openapi.yml
  format: yaml
  label: Roam Chat API
  slug: ro-am-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-chat-api-openapi.yml
- filename: ro-am-folders-api-openapi.yml
  format: yaml
  label: Roam Folders API
  slug: ro-am-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-folders-api-openapi.yml
- filename: ro-am-guest-badges-api-openapi.yml
  format: yaml
  label: Roam Guest Badges API
  slug: ro-am-guest-badges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-guest-badges-api-openapi.yml
- filename: ro-am-guests-api-openapi.yml
  format: yaml
  label: Roam Guests API
  slug: ro-am-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-guests-api-openapi.yml
- filename: ro-am-magicasts-api-openapi.yml
  format: yaml
  label: Roam Magicasts API
  slug: ro-am-magicasts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-magicasts-api-openapi.yml
- filename: ro-am-meetings-api-openapi.yml
  format: yaml
  label: Roam Meetings API
  slug: ro-am-meetings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-meetings-api-openapi.yml
- filename: ro-am-metadata-api-openapi.yml
  format: yaml
  label: Roam Metadata API
  slug: ro-am-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-metadata-api-openapi.yml
- filename: ro-am-ticker-api-openapi.yml
  format: yaml
  label: Roam Ticker API
  slug: ro-am-ticker-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-ticker-api-openapi.yml
- filename: ro-am-w-n-points-api-openapi.yml
  format: yaml
  label: Roam W!N Points API
  slug: ro-am-w-n-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-w-n-points-api-openapi.yml
- filename: ro-am-webhook-deliveries-api-openapi.yml
  format: yaml
  label: Roam Webhook.deliveries API
  slug: ro-am-webhook-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-deliveries-api-openapi.yml
- filename: ro-am-webhook-list-api-openapi.yml
  format: yaml
  label: Roam Webhook.list API
  slug: ro-am-webhook-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-list-api-openapi.yml
- filename: ro-am-webhook-subscribe-api-openapi.yml
  format: yaml
  label: Roam Webhook.subscribe API
  slug: ro-am-webhook-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-subscribe-api-openapi.yml
- filename: ro-am-webhook-unsubscribe-api-openapi.yml
  format: yaml
  label: Roam Webhook.unsubscribe API
  slug: ro-am-webhook-unsubscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-webhook-unsubscribe-api-openapi.yml
- filename: ro-am-events-api-openapi.yml
  format: yaml
  label: Roam Events API
  slug: ro-am-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-events-api-openapi.yml
- filename: ro-am-groups-api-openapi.yml
  format: yaml
  label: Roam Groups API
  slug: ro-am-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-groups-api-openapi.yml
- filename: ro-am-users-api-openapi.yml
  format: yaml
  label: Roam Users API
  slug: ro-am-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ro-am/openapi/ro-am-users-api-openapi.yml
authorization_urls: []
description: ''
docs: https://developer.ro.am/docs/guides/scopes
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Roam Scopes
name_suffix: OAuth Scopes
note: The published OpenAPI declares only a bearer scheme; scopes are documented in the Scopes catalog and listed in scopes_supported of the protected-resource metadata.
oauth_evidence: true
overview: 'Roam publishes 47 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Roam API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Roam
provider_slug: ro-am
schemes: []
scope_count: 47
scope_names:
- addr:info
- admin:compliance:read
- admin:meetings:read
- calendar:read
- calendar:write
- chat:history
- chat:join
- chat:read
- chat:send_message
- commands
- folders:read
- folders:write
- group:read
- group:write
- guest:read
- guest:write
- item:read
- item:write
- links:read
- links:write
- lobby:read
- magicast:read
- magicast:read.shareLink
- meetinglink:read
- meetinglink:write
- meetings:read
- meetings:read.shareLink
- onair:read
- onair:write
- points:read
- points:write
- recordings:read
- ticker:read
- ticker:write
- transcript:read
- user:read
- user:read.activity
- user:read.email
- user:read.status
- user:read.statusBubble
- user:write
- user:write.activity
- user:write.status
- user:write.statusBubble
- userauditlog:read
- webhook:read
- webhook:write
scopes:
- description: Read information about a chat participant (historical spelling; public resolution is `user.info` / `group.info`)
  flows: []
  scope: addr:info
- description: Org only. Read certain compliance data exports
  flows: []
  scope: admin:compliance:read
- description: Org only. View all meetings, recordings, and transcripts in this Roam (see [Meeting width](#meeting-width-adminmeetingsread))
  flows: []
  scope: admin:meetings:read
- description: Read events from a user's connected calendars (`calendar.list`)
  flows: []
  scope: calendar:read
- description: Create and update calendar events
  flows: []
  scope: calendar:write
- description: Read messages from public chats, or chats the app has been added to
  flows: []
  scope: chat:history
- description: Join public chats
  flows: []
  scope: chat:join
- description: List public chats, or ones the bot has been added to
  flows: []
  scope: chat:read
- description: Send chat messages, and with a personal token mark chats read or unread via `chat.markRead` and `chat.markUnread` and follow threads via `chat.thread.subscribe` and `chat.thread.unsubscribe` (also accepted as `chat:write` on write endpoints)
  flows: []
  scope: chat:send_message
- description: Register [app actions](/docs/guides/app-actions) — slash commands and message context menu actions. Gates both listing and execution. Not available for personal access; OAuth apps need an Organization-access install.
  flows: []
  scope: commands
- description: View folders, their members, and the meetings and Magicasts filed in them (`folder.list` / `.info` / `.contents` / `.members`)
  flows: []
  scope: folders:read
- description: Create, rename, and delete folders, file meetings and Magicasts into them, and manage their members (`folder.create` / `.rename` / `.delete` / `.addContents` / `.removeContents` / `.addMembers` / `.removeMembers`)
  flows: []
  scope: folders:write
- description: View public groups (`groups:read` is a legacy alias). Personal tokens also see private groups the owner belongs to
  flows: []
  scope: group:read
- description: Create and manage groups; `group.join` (self-join a public group). Personal access can create groups and join public groups
  flows: []
  scope: group:write
- description: List issued Guest Badges (`guest.badge.list`)
  flows: []
  scope: guest:read
- description: Grant, update, and revoke Guest Badges (`guest.badge.create` / `.update` / `.revoke`)
  flows: []
  scope: guest:write
- description: View item / attachment details
  flows: []
  scope: item:read
- description: Create items / uploads
  flows: []
  scope: item:write
- description: Receive links shared in chats the app can see (`chat.link.shared`)
  flows: []
  scope: links:read
- description: Attach rich previews via `chat.unfurl`
  flows: []
  scope: links:write
- description: View lobbies and lobby bookings
  flows: []
  scope: lobby:read
- description: View Magicasts
  flows: []
  scope: magicast:read
- description: Get share links for Magicasts the app can access (`magicast.shareLink`; see [Share links](#share-links))
  flows: []
  scope: magicast:read.shareLink
- description: View meeting links
  flows: []
  scope: meetinglink:read
- description: Create / update meeting links
  flows: []
  scope: meetinglink:write
- description: View meetings the app has access to (see [Meeting width](#meeting-width-adminmeetingsread); [`calendar:read`](#calendarread-and-meetingsread) for calendars)
  flows: []
  scope: meetings:read
- description: Get share links for meetings the app can access (`meeting.shareLink`; see [Share links](#share-links))
  flows: []
  scope: meetings:read.shareLink
- description: View On-Air events, guests, and hosts
  flows: []
  scope: onair:read
- description: Create and manage On-Air events, guests, and hosts
  flows: []
  scope: onair:write
- description: Personal only. Read your W!N points balance, giving allowance, and reset time
  flows: []
  scope: points:read
- description: Personal only. Send W!N points to an active teammate using your giving allowance
  flows: []
  scope: points:write
- description: View meeting recordings the app has access to (legacy [`recording.list`](/docs/api/recording-list), organization only). Personal access receives [`recording:saved`](/docs/webhooks-v0-dev/recording-saved) webhooks
  flows: []
  scope: recordings:read
- description: Org only. View ticker posts (`ticker.list`)
  flows: []
  scope: ticker:read
- description: Org only. Post to the ticker and delete the integration's own posts (`ticker.post` / `.delete`)
  flows: []
  scope: ticker:write
- description: View meeting transcripts the app has access to (prefer `meetings:read` on v1)
  flows: []
  scope: transcript:read
- description: List / resolve users
  flows: []
  scope: user:read
- description: Read active external activity indicators for users
  flows: []
  scope: user:read.activity
- description: Include user email addresses
  flows: []
  scope: user:read.email
- description: View member check-in status and will-return times; required for `user.status.update` webhooks
  flows: []
  scope: user:read.status
- description: Read status bubbles
  flows: []
  scope: user:read.statusBubble
- description: Org only. Create and update users
  flows: []
  scope: user:write
- description: Set or clear external activity indicators on the map (e.g. on a call, in a meeting)
  flows: []
  scope: user:write.activity
- description: Set or clear member Will Return / Out of Roam times
  flows: []
  scope: user:write.status
- description: Set or clear status bubbles
  flows: []
  scope: user:write.statusBubble
- description: Org only. Read user audit logs
  flows: []
  scope: userauditlog:read
- description: List webhook subscriptions and failed deliveries
  flows: []
  scope: webhook:read
- description: Subscribe / unsubscribe webhooks; lifecycle events
  flows: []
  scope: webhook:write
slug: ro-am-scopes
source_filename: ro-am-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: Roam OAuth scopes\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://developer.ro.am/docs/guides/scopes\ndocs: https://developer.ro.am/docs/guides/scopes\nauthorization_server: https://ro.am/.well-known/oauth-authorization-server\nnote: The published OpenAPI declares only a bearer scheme; scopes are documented in the Scopes catalog and listed in scopes_supported of the protected-resource metadata.\nscopes:\n- name: addr:info\n  description: Read information about a chat participant (historical spelling; public resolution is `user.info` / `group.info`)\n- name: admin:compliance:read\n  description: Org only. Read certain compliance data exports\n- name: admin:meetings:read\n  description: Org only. View all meetings, recordings, and transcripts in this Roam (see [Meeting width](#meeting-width-adminmeetingsread))\n- name: calendar:read\n  description: Read events from a user's connected calendars (`calendar.list`)\n- name: calendar:write\n  description: Create\
  \ and update calendar events\n- name: chat:history\n  description: Read messages from public chats, or chats the app has been added to\n- name: chat:join\n  description: Join public chats\n- name: chat:read\n  description: List public chats, or ones the bot has been added to\n- name: chat:send_message\n  description: Send chat messages, and with a personal token mark chats read or unread via `chat.markRead` and `chat.markUnread` and follow threads via `chat.thread.subscribe` and `chat.thread.unsubscribe` (also accepted as `chat:write` on write endpoints)\n- name: commands\n  description: Register [app actions](/docs/guides/app-actions) — slash commands and message context menu actions. Gates both listing and execution. Not available for personal access; OAuth apps need an Organization-access install.\n- name: folders:read\n  description: View folders, their members, and the meetings and Magicasts filed in them (`folder.list` / `.info` / `.contents` / `.members`)\n- name: folders:write\n\
  \  description: Create, rename, and delete folders, file meetings and Magicasts into them, and manage their members (`folder.create` / `.rename` / `.delete` / `.addContents` / `.removeContents` / `.addMembers` / `.removeMembers`)\n- name: group:read\n  description: View public groups (`groups:read` is a legacy alias). Personal tokens also see private groups the owner belongs to\n- name: group:write\n  description: Create and manage groups; `group.join` (self-join a public group). Personal access can create groups and join public groups\n- name: guest:read\n  description: List issued Guest Badges (`guest.badge.list`)\n- name: guest:write\n  description: Grant, update, and revoke Guest Badges (`guest.badge.create` / `.update` / `.revoke`)\n- name: item:read\n  description: View item / attachment details\n- name: item:write\n  description: Create items / uploads\n- name: links:read\n  description: Receive links shared in chats the app can see (`chat.link.shared`)\n- name: links:write\n  description:\
  \ Attach rich previews via `chat.unfurl`\n- name: lobby:read\n  description: View lobbies and lobby bookings\n- name: magicast:read\n  description: View Magicasts\n- name: magicast:read.shareLink\n  description: Get share links for Magicasts the app can access (`magicast.shareLink`; see [Share links](#share-links))\n- name: meetinglink:read\n  description: View meeting links\n- name: meetinglink:write\n  description: Create / update meeting links\n- name: meetings:read\n  description: View meetings the app has access to (see [Meeting width](#meeting-width-adminmeetingsread); [`calendar:read`](#calendarread-and-meetingsread) for calendars)\n- name: meetings:read.shareLink\n  description: Get share links for meetings the app can access (`meeting.shareLink`; see [Share links](#share-links))\n- name: onair:read\n  description: View On-Air events, guests, and hosts\n- name: onair:write\n  description: Create and manage On-Air events, guests, and hosts\n- name: points:read\n  description: Personal\
  \ only. Read your W!N points balance, giving allowance, and reset time\n- name: points:write\n  description: Personal only. Send W!N points to an active teammate using your giving allowance\n- name: recordings:read\n  description: View meeting recordings the app has access to (legacy [`recording.list`](/docs/api/recording-list), organization only). Personal access receives [`recording:saved`](/docs/webhooks-v0-dev/recording-saved) webhooks\n- name: ticker:read\n  description: Org only. View ticker posts (`ticker.list`)\n- name: ticker:write\n  description: Org only. Post to the ticker and delete the integration's own posts (`ticker.post` / `.delete`)\n- name: transcript:read\n  description: View meeting transcripts the app has access to (prefer `meetings:read` on v1)\n- name: user:read\n  description: List / resolve users\n- name: user:read.activity\n  description: Read active external activity indicators for users\n- name: user:read.email\n  description: Include user email addresses\n\
  - name: user:read.status\n  description: View member check-in status and will-return times; required for `user.status.update` webhooks\n- name: user:read.statusBubble\n  description: Read status bubbles\n- name: user:write\n  description: Org only. Create and update users\n- name: user:write.activity\n  description: Set or clear external activity indicators on the map (e.g. on a call, in a meeting)\n- name: user:write.status\n  description: Set or clear member Will Return / Out of Roam times\n- name: user:write.statusBubble\n  description: Set or clear status bubbles\n- name: userauditlog:read\n  description: Org only. Read user audit logs\n- name: webhook:read\n  description: List webhook subscriptions and failed deliveries\n- name: webhook:write\n  description: Subscribe / unsubscribe webhooks; lifecycle events\npersonal_access_token_bundles:\n- name: pat:chat:read\n  grants:\n  - chat:read\n  - chat:history\n  - item:read\n  - addr:info\n  - user:read\n  - user:read.email\n  - group:read\n\
  \  - webhook:read\n  - webhook:write\n- name: pat:chat:write\n  grants:\n  - chat:send_message\n  - item:write\n  - user:read\n  - user:read.email\n  - group:read\n  - webhook:read\n  - webhook:write\n- name: pat:meetings:read\n  grants:\n  - meetings:read\n  - calendar:read\n  - recordings:read\n  - transcript:read\n  - meetinglink:read\n  - lobby:read\n  - user:read\n  - user:read.email\n  - webhook:read\n  - webhook:write\n- name: pat:magicast:read\n  grants:\n  - magicast:read\n  - user:read\n  - user:read.email\n  - webhook:read\n  - webhook:write\n- name: pat:folders:read\n  grants:\n  - folders:read\n  - user:read\n  - user:read.email\n  - webhook:read\n  - webhook:write\n- name: pat:folders:write\n  grants:\n  - folders:write\n  - folders:read\n  - user:read\n  - user:read.email\n  - webhook:read\n  - webhook:write\n- name: pat:calendar:write\n  grants:\n  - calendar:write\n  - user:read\n  - user:read.email\n  - webhook:read\n  - webhook:write\n- name: pat:groups:write\n  grants:\n\
  \  - group:write\n  - group:read\n  - user:read\n  - user:read.email\n  - webhook:read\n  - webhook:write\n- name: pat:guests:write\n  grants:\n  - guest:write\n  - guest:read\n  - user:read\n  - user:read.email\n  - webhook:read\n  - webhook:write\n- name: pat:points:read\n  grants:\n  - points:read\n  - user:read\n  - user:read.email\n  - webhook:read\n  - webhook:write\n- name: pat:points:write\n  grants:\n  - points:write\n  - user:read\n  - user:read.email\n  - webhook:read\n  - webhook:write\n"
source_yaml_url: https://artifacts.apis.io/ro-am/scopes/ro-am-scopes.yml
summary_line: 47 scopes
tags:
- Company
- Virtual Office
- Remote Work
- Video Conferencing
- Messaging
- Meetings
- Collaboration
- Artificial Intelligence
- MCP
- SCIM
- Webhook
token_bound: false
token_urls: []
---
