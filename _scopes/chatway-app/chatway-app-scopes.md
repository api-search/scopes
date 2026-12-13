---
api_specs:
- filename: chatway-app-openapi-generated.yml
  format: yaml
  label: Chatway API
  slug: chatway-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chatway-app/openapi/_ae-authored/chatway-app-openapi-generated.yml
authorization_urls: []
description: ''
docs: https://developers.chatway.app/mcp/guides.mcp_permissions_and_access
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: Chatway Scopes
name_suffix: OAuth Scopes
note: The REST API uses workspace API keys with no scopes. OAuth applies to the MCP server only, with the single OAuth scope mcp:use; per-connection capability permissions (below) are granted in the Chatway consent screen and gate which MCP tools are offered.
oauth_evidence: true
overview: 'Chatway publishes 19 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the Chatway API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Chatway
provider_slug: chatway-app
schemes: []
scope_count: 19
scope_names:
- mcp:use
- read_conversations
- read_conversation_messages
- read_visitor_details
- search_contacts
- search_knowledge_base
- view_tags
- view_custom_fields
- send_replies
- resolve_conversations
- unresolve_conversations
- assign_conversations
- add_notes
- add_tags
- remove_tags
- add_custom_data
- update_custom_data
- remove_custom_data
- request_human_handoff
scopes:
- description: Access the Chatway MCP server on behalf of the authorizing user's workspace
  flows: []
  scope: mcp:use
- description: View conversations and conversation lists.
  flows: []
  scope: read_conversations
- description: View conversations and all messages.
  flows: []
  scope: read_conversation_messages
- description: View visitor contact and profile details.
  flows: []
  scope: read_visitor_details
- description: Search and view contact information.
  flows: []
  scope: search_contacts
- description: Search FAQs and Help Center content.
  flows: []
  scope: search_knowledge_base
- description: View tags and their details.
  flows: []
  scope: view_tags
- description: View custom-field names and IDs.
  flows: []
  scope: view_custom_fields
- description: Send messages as an agent.
  flows: []
  scope: send_replies
- description: Mark conversations as resolved.
  flows: []
  scope: resolve_conversations
- description: Reopen conversations.
  flows: []
  scope: unresolve_conversations
- description: Assign conversations to agents.
  flows: []
  scope: assign_conversations
- description: Add private notes to conversations.
  flows: []
  scope: add_notes
- description: Add tags to conversations or contacts.
  flows: []
  scope: add_tags
- description: Remove tags from conversations or contacts.
  flows: []
  scope: remove_tags
- description: Add custom field values.
  flows: []
  scope: add_custom_data
- description: Update custom field values.
  flows: []
  scope: update_custom_data
- description: Remove custom field values.
  flows: []
  scope: remove_custom_data
- description: Trigger handover to a human agent on conversations handled by a Chatway AI assistant.
  flows: []
  scope: request_human_handoff
slug: chatway-app-scopes
source_filename: chatway-app-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: 'generated: ''2026-11-03''

  method: searched

  source: https://developers.chatway.app/mcp/guides.mcp_permissions_and_access

  docs: https://developers.chatway.app/mcp/guides.mcp_permissions_and_access

  note: The REST API uses workspace API keys with no scopes. OAuth applies to the MCP server only, with the single OAuth scope mcp:use; per-connection capability permissions (below) are granted in the Chatway consent screen and gate which MCP tools are offered.

  scopes:

  - {name: ''mcp:use'', kind: oauth-scope, description: Access the Chatway MCP server on behalf of the authorizing user''s workspace, source: ''https://developers.chatway.app/auth.md''}

  - {name: read_conversations, kind: permission, access: read, description: View conversations and conversation lists., tools: [list-conversations, get-conversation, search-conversations]}

  - {name: read_conversation_messages, kind: permission, access: read, description: View conversations and all messages., tools: [list-conversation-messages]}

  - {name: read_visitor_details, kind: permission, access: read, description: View visitor contact and profile details., tools: [get-visitor]}

  - {name: search_contacts, kind: permission, access: read, description: Search and view contact information., tools: [search-contacts]}

  - {name: search_knowledge_base, kind: permission, access: read, description: Search FAQs and Help Center content., tools: [search-knowledge-base]}

  - {name: view_tags, kind: permission, access: read, description: View tags and their details., tools: [list-tags]}

  - {name: view_custom_fields, kind: permission, access: read, description: View custom-field names and IDs., tools: [list-custom-fields]}

  - {name: send_replies, kind: permission, access: write, description: Send messages as an agent., tools: [send-message]}

  - {name: resolve_conversations, kind: permission, access: write, description: Mark conversations as resolved., tools: [resolve-conversation]}

  - {name: unresolve_conversations, kind: permission, access: write, description: Reopen conversations., tools: [unresolve-conversation]}

  - {name: assign_conversations, kind: permission, access: write, description: Assign conversations to agents., tools: [list-agents, assign-conversation]}

  - {name: add_notes, kind: permission, access: write, description: Add private notes to conversations., tools: [add-note]}

  - {name: add_tags, kind: permission, access: write, description: Add tags to conversations or contacts., tools: [add-tag]}

  - {name: remove_tags, kind: permission, access: write, description: Remove tags from conversations or contacts., tools: [remove-tag]}

  - {name: add_custom_data, kind: permission, access: write, description: Add custom field values., tools: [add-custom-data]}

  - {name: update_custom_data, kind: permission, access: write, description: Update custom field values., tools: [update-custom-data]}

  - {name: remove_custom_data, kind: permission, access: write, description: Remove custom field values., tools: [remove-custom-data]}

  - {name: request_human_handoff, kind: permission, access: write, description: Trigger handover to a human agent on conversations handled by a Chatway AI assistant., tools: [handoff-to-human]}

  '
source_yaml_url: https://artifacts.apis.io/chatway-app/scopes/chatway-app-scopes.yml
summary_line: 19 scopes
tags:
- Live Chat
- Artificial Intelligence
- Customer Service
- MCP
- Chatbots
- Company
token_bound: false
token_urls: []
---
