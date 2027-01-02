---
api_specs:
- filename: fullclass-io-bookings-api-openapi.yml
  format: yaml
  label: FullClass Bookings API
  slug: fullclass-io-bookings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-bookings-api-openapi.yml
- filename: fullclass-io-configuration-api-openapi.yml
  format: yaml
  label: FullClass Configuration API
  slug: fullclass-io-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-configuration-api-openapi.yml
- filename: fullclass-io-courses-api-openapi.yml
  format: yaml
  label: FullClass Courses API
  slug: fullclass-io-courses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-courses-api-openapi.yml
- filename: fullclass-io-customers-api-openapi.yml
  format: yaml
  label: FullClass Customers API
  slug: fullclass-io-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-customers-api-openapi.yml
- filename: fullclass-io-diagnostics-api-openapi.yml
  format: yaml
  label: FullClass Diagnostics API
  slug: fullclass-io-diagnostics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-diagnostics-api-openapi.yml
- filename: fullclass-io-events-api-openapi.yml
  format: yaml
  label: FullClass Events API
  slug: fullclass-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-events-api-openapi.yml
- filename: fullclass-io-gift-cards-api-openapi.yml
  format: yaml
  label: FullClass Gift Cards API
  slug: fullclass-io-gift-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-gift-cards-api-openapi.yml
- filename: fullclass-io-memberships-api-openapi.yml
  format: yaml
  label: FullClass Memberships API
  slug: fullclass-io-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-memberships-api-openapi.yml
- filename: fullclass-io-promo-codes-api-openapi.yml
  format: yaml
  label: FullClass Promo Codes API
  slug: fullclass-io-promo-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-promo-codes-api-openapi.yml
- filename: fullclass-io-referrals-api-openapi.yml
  format: yaml
  label: FullClass Referrals API
  slug: fullclass-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-referrals-api-openapi.yml
- filename: fullclass-io-waitlists-api-openapi.yml
  format: yaml
  label: FullClass Waitlists API
  slug: fullclass-io-waitlists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-waitlists-api-openapi.yml
- filename: fullclass-io-webhooks-api-openapi.yml
  format: yaml
  label: FullClass Webhooks API
  slug: fullclass-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fullclass-io/openapi/fullclass-io-webhooks-api-openapi.yml
authorization_urls: []
description: ''
docs: https://app.fullclass.io/help/api-widget.html
flows: []
kind: oauth-scopes
layout: scope
method: searched
name: FullClass Scopes
name_suffix: OAuth Scopes
note: API key scopes are enforced per operation on pk_ keys and Restricted sk_ keys (403 insufficient_scope); an unrestricted sk_ key holds every scope. reports:read is the OAuth scope of the MCP server.
oauth_evidence: true
overview: 'FullClass publishes 11 OAuth 2.0 scopes. Scopes are the fine-grained permissions an application requests at authorization time to act against the FullClass API on a user''s behalf.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: FullClass
provider_slug: fullclass-io
schemes: []
scope_count: 11
scope_names:
- events:read
- bookings:write
- bookings:read
- bookings:cancel
- giftcards:write
- giftcards:read
- customers:read
- customers:write
- waitlist:read
- webhooks:manage
- reports:read
scopes:
- description: List events and read event details.
  flows: []
  scope: events:read
- description: 'Create new bookings. Booking in an existing customer''s name (`purchaser_type: account`) also needs a secret key.'
  flows: []
  scope: bookings:write
- description: Read the details of existing bookings (from server code).
  flows: []
  scope: bookings:read
- description: Cancel a booking. With a public key, the request must also send the booking's `cancellation_token`.
  flows: []
  scope: bookings:cancel
- description: Buy gift cards.
  flows: []
  scope: giftcards:write
- description: Look up a gift card's balance or remaining classes.
  flows: []
  scope: giftcards:read
- description: ''
  flows: []
  scope: customers:read
- description: Register customer records.
  flows: []
  scope: customers:write
- description: ''
  flows: []
  scope: waitlist:read
- description: ''
  flows: []
  scope: webhooks:manage
- description: Read-only studio reporting through the MCP endpoint (OAuth).
  flows: []
  scope: reports:read
slug: fullclass-io-scopes
source_filename: fullclass-io-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "name: FullClass scopes\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://app.fullclass.io/help/api-widget.html\n- openapi/fullclass-io-openapi.yml\n- https://app.fullclass.io/.well-known/oauth-protected-resource\ndocs: https://app.fullclass.io/help/api-widget.html\nnote: API key scopes are enforced per operation on pk_ keys and Restricted sk_ keys (403 insufficient_scope); an unrestricted sk_ key holds every scope. reports:read is the OAuth scope of the MCP server.\nscopes:\n- name: events:read\n  description: List events and read event details.\n  operations:\n  - listEvents\n  - listCategories\n  - listInstructors\n  - listAppointmentClasses\n  - listAppointmentSlots\n  - holdAppointment\n  - getTenantConfig\n  - exchangePrefillToken\n  - suggestVisitAddress\n  - resolveVisitAddress\n  - getEvent\n  - getEventWaivers\n  - checkEventWaiversOnFile\n  - checkEventApproval\n  - getEventTerms\n  - getEventAddons\n  - acquireSeatHold\n  - extendSeatHold\n  - releaseSeatHold\n\
  \  - joinEventWaitlist\n  - recordEventCheckoutAttempt\n  - listCourses\n  - getCourse\n  - getCourseWaivers\n  - getCourseTerms\n  - listMembershipPlans\n  source: help\n- name: bookings:write\n  description: 'Create new bookings. Booking in an existing customer''s name (`purchaser_type: account`) also needs a secret key.'\n  operations:\n  - holdAppointment\n  - checkEventWaiversOnFile\n  - checkEventApproval\n  - acquireSeatHold\n  - extendSeatHold\n  - releaseSeatHold\n  - joinEventWaitlist\n  - recordEventCheckoutAttempt\n  - quoteCourse\n  - checkCourseApproval\n  - recordCourseCheckoutAttempt\n  - createCourseBooking\n  - settleCourseIdealPurchase\n  - joinCourseWaitlist\n  - createBooking\n  - settleBookingIdealPurchase\n  - getGiftCardPricing\n  - getClassPassProduct\n  - validateGiftCard\n  - purchaseMembership\n  - startMembershipVerify\n  - confirmMembershipVerify\n  - confirmMembershipLink\n  - resumeMembershipDevice\n  - coverMembership\n  - validatePromoCode\n  - validateReferralLink\n\
  \  source: help\n- name: bookings:read\n  description: Read the details of existing bookings (from server code).\n  operations:\n  - getCoursePurchase\n  - listCoursePurchases\n  - listBookings\n  - getBooking\n  source: help\n- name: bookings:cancel\n  description: Cancel a booking. With a public key, the request must also send the booking's `cancellation_token`.\n  operations:\n  - cancelBooking\n  source: help\n- name: giftcards:write\n  description: Buy gift cards.\n  operations:\n  - createGiftCard\n  - settleGiftCardIdealPurchase\n  source: help\n- name: giftcards:read\n  description: Look up a gift card's balance or remaining classes.\n  operations:\n  - getGiftCard\n  - getGiftCardById\n  source: help\n- name: customers:read\n  description: null\n  operations:\n  - listCustomers\n  - getCustomer\n  source: openapi\n- name: customers:write\n  description: Register customer records.\n  operations:\n  - registerCustomer\n  source: help\n- name: waitlist:read\n  description: null\n\
  \  operations:\n  - listWaitlistOffers\n  source: openapi\n- name: webhooks:manage\n  description: null\n  operations:\n  - listWebhookSubscriptions\n  - createWebhookSubscription\n  - listWebhookEventTypes\n  - deleteWebhookSubscription\n  source: openapi\n- name: reports:read\n  description: Read-only studio reporting through the MCP endpoint (OAuth).\n  operations: []\n  source: https://app.fullclass.io/.well-known/oauth-protected-resource\n  surface: mcp\n"
source_yaml_url: https://artifacts.apis.io/fullclass-io/scopes/fullclass-io-scopes.yml
summary_line: 11 scopes
tags:
- Company
- Booking
- Scheduling
- Classes
- Studio
- Event
- Payments
- Gift Cards
- Membership
- MCP
- Webhook
token_bound: false
token_urls: []
---
