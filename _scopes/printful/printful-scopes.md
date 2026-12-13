---
api_specs:
- filename: printful-catalog-api-openapi.yml
  format: yaml
  label: Printful Catalog API
  slug: printful-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-catalog-api-openapi.yml
- filename: printful-files-api-openapi.yml
  format: yaml
  label: Printful Files API
  slug: printful-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-files-api-openapi.yml
- filename: printful-mockup-generator-api-openapi.yml
  format: yaml
  label: Printful Mockup Generator API
  slug: printful-mockup-generator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-mockup-generator-api-openapi.yml
- filename: printful-orders-api-openapi.yml
  format: yaml
  label: Printful Orders API
  slug: printful-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-orders-api-openapi.yml
- filename: printful-shipping-rates-api-openapi.yml
  format: yaml
  label: Printful Shipping Rates API
  slug: printful-shipping-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-shipping-rates-api-openapi.yml
- filename: printful-store-products-api-openapi.yml
  format: yaml
  label: Printful Store Products API
  slug: printful-store-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-store-products-api-openapi.yml
- filename: printful-warehouse-api-openapi.yml
  format: yaml
  label: Printful Warehouse API
  slug: printful-warehouse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-warehouse-api-openapi.yml
- filename: printful-webhooks-api-openapi.yml
  format: yaml
  label: Printful Webhooks API
  slug: printful-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-webhooks-api-openapi.yml
- filename: printful-approval-sheets-v2-api-openapi.yml
  format: yaml
  label: Printful Approval Sheets v2 API
  slug: printful-approval-sheets-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-approval-sheets-v2-api-openapi.yml
- filename: printful-catalog-v2-api-openapi.yml
  format: yaml
  label: Printful Catalog v2 API
  slug: printful-catalog-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-catalog-v2-api-openapi.yml
- filename: printful-countries-v2-api-openapi.yml
  format: yaml
  label: Printful Countries v2 API
  slug: printful-countries-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-countries-v2-api-openapi.yml
- filename: printful-files-v2-api-openapi.yml
  format: yaml
  label: Printful Files v2 API
  slug: printful-files-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-files-v2-api-openapi.yml
- filename: printful-mockup-generator-v2-api-openapi.yml
  format: yaml
  label: Printful Mockup Generator v2 API
  slug: printful-mockup-generator-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-mockup-generator-v2-api-openapi.yml
- filename: printful-oauth-scopes-v2-api-openapi.yml
  format: yaml
  label: Printful OAuth Scopes v2 API
  slug: printful-oauth-scopes-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-oauth-scopes-v2-api-openapi.yml
- filename: printful-orders-v2-api-openapi.yml
  format: yaml
  label: Printful Orders v2 API
  slug: printful-orders-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-orders-v2-api-openapi.yml
- filename: printful-shipping-rates-v2-api-openapi.yml
  format: yaml
  label: Printful Shipping Rates v2 API
  slug: printful-shipping-rates-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-shipping-rates-v2-api-openapi.yml
- filename: printful-stores-v2-api-openapi.yml
  format: yaml
  label: Printful Stores v2 API
  slug: printful-stores-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-stores-v2-api-openapi.yml
- filename: printful-warehouse-products-v2-api-openapi.yml
  format: yaml
  label: Printful Warehouse Products v2 API
  slug: printful-warehouse-products-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-warehouse-products-v2-api-openapi.yml
- filename: printful-webhook-v2-api-openapi.yml
  format: yaml
  label: Printful Webhook v2 API
  slug: printful-webhook-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/printful/openapi/printful-webhook-v2-api-openapi.yml
authorization_urls:
- https://www.printful.com/oauth/token
description: ''
docs: ''
flows:
- authorizationCode
kind: oauth-scopes
layout: scope
method: derived
name: Printful Scopes
name_suffix: OAuth Scopes
note: ''
oauth_evidence: true
overview: 'Printful publishes 11 OAuth 2.0 scopes via the authorizationCode flow. Scopes are the fine-grained permissions an application requests at authorization time to act against the Printful API on a user''s behalf.


  Tokens are issued from https://www.printful.com/oauth/token.


  This index is generated from the provider''s OpenAPI security definitions (and, where available, its documented scope reference) and refreshes on every APIs.io network build. Browse every provider''s scopes at [scopes.apis.io](https://apis.io/scopes/).'
provider_name: Printful
provider_slug: printful
schemes:
- description: '### Making authorized API calls


    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.


    ```

    # Authorized CURL request example with OAuth

    curl -X GET ''https://api.printful.com/v2/orders'' \

    -H ''Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS''

    ```'
  flows:
  - authorizationUrl: https://www.printful.com/oauth/token
    flow: authorizationCode
    tokenUrl: https://www.printful.com/oauth/token
  name: OAuth
  source: openapi/printful-catalog-api-openapi.yml
- description: '### Making authorized API calls


    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.


    ```

    # Authorized CURL request example with OAuth

    curl -X GET ''https://api.printful.com/v2/orders'' \

    -H ''Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS''

    ```'
  flows:
  - authorizationUrl: https://www.printful.com/oauth/token
    flow: authorizationCode
    tokenUrl: https://www.printful.com/oauth/token
  name: OAuth
  source: openapi/printful-files-api-openapi.yml
- description: '### Making authorized API calls


    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.


    ```

    # Authorized CURL request example with OAuth

    curl -X GET ''https://api.printful.com/v2/orders'' \

    -H ''Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS''

    ```'
  flows:
  - authorizationUrl: https://www.printful.com/oauth/token
    flow: authorizationCode
    tokenUrl: https://www.printful.com/oauth/token
  name: OAuth
  source: openapi/printful-mockup-generator-api-openapi.yml
- description: '### Making authorized API calls


    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.


    ```

    # Authorized CURL request example with OAuth

    curl -X GET ''https://api.printful.com/v2/orders'' \

    -H ''Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS''

    ```'
  flows:
  - authorizationUrl: https://www.printful.com/oauth/token
    flow: authorizationCode
    tokenUrl: https://www.printful.com/oauth/token
  name: OAuth
  source: openapi/printful-openapi.json
- description: '### Making authorized API calls


    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.


    ```

    # Authorized CURL request example with OAuth

    curl -X GET ''https://api.printful.com/v2/orders'' \

    -H ''Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS''

    ```'
  flows:
  - authorizationUrl: https://www.printful.com/oauth/token
    flow: authorizationCode
    tokenUrl: https://www.printful.com/oauth/token
  name: OAuth
  source: openapi/printful-orders-api-openapi.yml
- description: '### Making authorized API calls


    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.


    ```

    # Authorized CURL request example with OAuth

    curl -X GET ''https://api.printful.com/v2/orders'' \

    -H ''Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS''

    ```'
  flows:
  - authorizationUrl: https://www.printful.com/oauth/token
    flow: authorizationCode
    tokenUrl: https://www.printful.com/oauth/token
  name: OAuth
  source: openapi/printful-shipping-rates-api-openapi.yml
- description: '### Making authorized API calls


    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.


    ```

    # Authorized CURL request example with OAuth

    curl -X GET ''https://api.printful.com/v2/orders'' \

    -H ''Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS''

    ```'
  flows:
  - authorizationUrl: https://www.printful.com/oauth/token
    flow: authorizationCode
    tokenUrl: https://www.printful.com/oauth/token
  name: OAuth
  source: openapi/printful-store-products-api-openapi.yml
- description: '### Making authorized API calls


    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.


    ```

    # Authorized CURL request example with OAuth

    curl -X GET ''https://api.printful.com/v2/orders'' \

    -H ''Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS''

    ```'
  flows:
  - authorizationUrl: https://www.printful.com/oauth/token
    flow: authorizationCode
    tokenUrl: https://www.printful.com/oauth/token
  name: OAuth
  source: openapi/printful-warehouse-api-openapi.yml
- description: '### Making authorized API calls


    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.


    ```

    # Authorized CURL request example with OAuth

    curl -X GET ''https://api.printful.com/v2/orders'' \

    -H ''Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS''

    ```'
  flows:
  - authorizationUrl: https://www.printful.com/oauth/token
    flow: authorizationCode
    tokenUrl: https://www.printful.com/oauth/token
  name: OAuth
  source: openapi/printful-webhooks-api-openapi.yml
scope_count: 11
scope_names:
- file-library
- file-library/read
- file_library
- file_library/read
- files
- orders
- orders/read
- stores_list
- stores_list/read
- webhooks
- webhooks/read
scopes:
- description: ''
  flows: []
  scope: file-library
- description: ''
  flows: []
  scope: file-library/read
- description: Read and Write access to File library
  flows:
  - authorizationCode
  scope: file_library
- description: Read access to File library
  flows:
  - authorizationCode
  scope: file_library/read
- description: ''
  flows: []
  scope: files
- description: Read and Write access to Orders
  flows:
  - authorizationCode
  scope: orders
- description: Read access to Orders
  flows:
  - authorizationCode
  scope: orders/read
- description: Read and Write access to Stores
  flows:
  - authorizationCode
  scope: stores_list
- description: Read access to Stores
  flows:
  - authorizationCode
  scope: stores_list/read
- description: Read and Write access to Webhooks
  flows:
  - authorizationCode
  scope: webhooks
- description: Read access to Webhooks
  flows:
  - authorizationCode
  scope: webhooks/read
slug: printful-scopes
source_filename: printful-scopes.yml
source_heading: OAuth Scopes
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/printful-catalog-api-openapi.yml, openapi/printful-files-api-openapi.yml, openapi/printful-mockup-generator-api-openapi.yml,\n  openapi/printful-openapi.json, openapi/printful-orders-api-openapi.yml, openapi/printful-shipping-rates-api-openapi.yml,\n  openapi/printful-store-products-api-openapi.yml, openapi/printful-warehouse-api-openapi.yml,\n  openapi/printful-webhooks-api-openapi.yml\nschemes:\n- name: OAuth\n  source: openapi/printful-catalog-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.printful.com/oauth/token\n    tokenUrl: https://www.printful.com/oauth/token\n  description: |-\n    ### Making authorized API calls\n\n    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.\n\n    ```\n    # Authorized CURL request example with OAuth\n    curl -X GET 'https://api.printful.com/v2/orders' \\\
  \n    -H 'Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS'\n    ```\n- name: OAuth\n  source: openapi/printful-files-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.printful.com/oauth/token\n    tokenUrl: https://www.printful.com/oauth/token\n  description: |-\n    ### Making authorized API calls\n\n    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.\n\n    ```\n    # Authorized CURL request example with OAuth\n    curl -X GET 'https://api.printful.com/v2/orders' \\\n    -H 'Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS'\n    ```\n- name: OAuth\n  source: openapi/printful-mockup-generator-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.printful.com/oauth/token\n    tokenUrl: https://www.printful.com/oauth/token\n  description: |-\n    ### Making authorized API calls\n\n    To make OAuth requests\
  \ to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.\n\n    ```\n    # Authorized CURL request example with OAuth\n    curl -X GET 'https://api.printful.com/v2/orders' \\\n    -H 'Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS'\n    ```\n- name: OAuth\n  source: openapi/printful-openapi.json\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.printful.com/oauth/token\n    tokenUrl: https://www.printful.com/oauth/token\n  description: |-\n    ### Making authorized API calls\n\n    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.\n\n    ```\n    # Authorized CURL request example with OAuth\n    curl -X GET 'https://api.printful.com/v2/orders' \\\n    -H 'Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS'\n    ```\n- name: OAuth\n  source: openapi/printful-orders-api-openapi.yml\n  flows:\n  - flow:\
  \ authorizationCode\n    authorizationUrl: https://www.printful.com/oauth/token\n    tokenUrl: https://www.printful.com/oauth/token\n  description: |-\n    ### Making authorized API calls\n\n    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.\n\n    ```\n    # Authorized CURL request example with OAuth\n    curl -X GET 'https://api.printful.com/v2/orders' \\\n    -H 'Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS'\n    ```\n- name: OAuth\n  source: openapi/printful-shipping-rates-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.printful.com/oauth/token\n    tokenUrl: https://www.printful.com/oauth/token\n  description: |-\n    ### Making authorized API calls\n\n    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.\n\n    ```\n    # Authorized CURL request example with\
  \ OAuth\n    curl -X GET 'https://api.printful.com/v2/orders' \\\n    -H 'Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS'\n    ```\n- name: OAuth\n  source: openapi/printful-store-products-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.printful.com/oauth/token\n    tokenUrl: https://www.printful.com/oauth/token\n  description: |-\n    ### Making authorized API calls\n\n    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.\n\n    ```\n    # Authorized CURL request example with OAuth\n    curl -X GET 'https://api.printful.com/v2/orders' \\\n    -H 'Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS'\n    ```\n- name: OAuth\n  source: openapi/printful-warehouse-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.printful.com/oauth/token\n    tokenUrl: https://www.printful.com/oauth/token\n  description:\
  \ |-\n    ### Making authorized API calls\n\n    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.\n\n    ```\n    # Authorized CURL request example with OAuth\n    curl -X GET 'https://api.printful.com/v2/orders' \\\n    -H 'Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS'\n    ```\n- name: OAuth\n  source: openapi/printful-webhooks-api-openapi.yml\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://www.printful.com/oauth/token\n    tokenUrl: https://www.printful.com/oauth/token\n  description: |-\n    ### Making authorized API calls\n\n    To make OAuth requests to the Printful API, `access_token` and `token_type` must be included in the request `Authorization` header.\n\n    ```\n    # Authorized CURL request example with OAuth\n    curl -X GET 'https://api.printful.com/v2/orders' \\\n    -H 'Authorization: Bearer smk_GN0I1Os3OdfqzjJnTOWn1wlbqqq2Y2Pc10TS'\n    ```\nscopes:\n\
  - scope: file-library\n  sources:\n  - openapi/printful-catalog-api-openapi.yml\n  - openapi/printful-files-api-openapi.yml\n  - openapi/printful-mockup-generator-api-openapi.yml\n  - openapi/printful-openapi.json\n  - openapi/printful-orders-api-openapi.yml\n  - openapi/printful-shipping-rates-api-openapi.yml\n  - openapi/printful-store-products-api-openapi.yml\n  - openapi/printful-warehouse-api-openapi.yml\n  - openapi/printful-webhooks-api-openapi.yml\n- scope: file-library/read\n  sources:\n  - openapi/printful-catalog-api-openapi.yml\n  - openapi/printful-files-api-openapi.yml\n  - openapi/printful-mockup-generator-api-openapi.yml\n  - openapi/printful-openapi.json\n  - openapi/printful-orders-api-openapi.yml\n  - openapi/printful-shipping-rates-api-openapi.yml\n  - openapi/printful-store-products-api-openapi.yml\n  - openapi/printful-warehouse-api-openapi.yml\n  - openapi/printful-webhooks-api-openapi.yml\n- scope: file_library\n  description: Read and Write access to File library\n\
  \  flows:\n  - authorizationCode\n  sources:\n  - openapi/printful-catalog-api-openapi.yml\n  - openapi/printful-files-api-openapi.yml\n  - openapi/printful-mockup-generator-api-openapi.yml\n  - openapi/printful-openapi.json\n  - openapi/printful-orders-api-openapi.yml\n  - openapi/printful-shipping-rates-api-openapi.yml\n  - openapi/printful-store-products-api-openapi.yml\n  - openapi/printful-warehouse-api-openapi.yml\n  - openapi/printful-webhooks-api-openapi.yml\n- scope: file_library/read\n  description: Read access to File library\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/printful-catalog-api-openapi.yml\n  - openapi/printful-files-api-openapi.yml\n  - openapi/printful-mockup-generator-api-openapi.yml\n  - openapi/printful-openapi.json\n  - openapi/printful-orders-api-openapi.yml\n  - openapi/printful-shipping-rates-api-openapi.yml\n  - openapi/printful-store-products-api-openapi.yml\n  - openapi/printful-warehouse-api-openapi.yml\n  - openapi/printful-webhooks-api-openapi.yml\n\
  - scope: files\n  sources:\n  - openapi/printful-catalog-api-openapi.yml\n  - openapi/printful-files-api-openapi.yml\n  - openapi/printful-mockup-generator-api-openapi.yml\n  - openapi/printful-openapi.json\n  - openapi/printful-orders-api-openapi.yml\n  - openapi/printful-shipping-rates-api-openapi.yml\n  - openapi/printful-store-products-api-openapi.yml\n  - openapi/printful-warehouse-api-openapi.yml\n  - openapi/printful-webhooks-api-openapi.yml\n- scope: orders\n  description: Read and Write access to Orders\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/printful-catalog-api-openapi.yml\n  - openapi/printful-files-api-openapi.yml\n  - openapi/printful-mockup-generator-api-openapi.yml\n  - openapi/printful-openapi.json\n  - openapi/printful-orders-api-openapi.yml\n  - openapi/printful-shipping-rates-api-openapi.yml\n  - openapi/printful-store-products-api-openapi.yml\n  - openapi/printful-warehouse-api-openapi.yml\n  - openapi/printful-webhooks-api-openapi.yml\n- scope: orders/read\n\
  \  description: Read access to Orders\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/printful-catalog-api-openapi.yml\n  - openapi/printful-files-api-openapi.yml\n  - openapi/printful-mockup-generator-api-openapi.yml\n  - openapi/printful-openapi.json\n  - openapi/printful-orders-api-openapi.yml\n  - openapi/printful-shipping-rates-api-openapi.yml\n  - openapi/printful-store-products-api-openapi.yml\n  - openapi/printful-warehouse-api-openapi.yml\n  - openapi/printful-webhooks-api-openapi.yml\n- scope: stores_list\n  description: Read and Write access to Stores\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/printful-catalog-api-openapi.yml\n  - openapi/printful-files-api-openapi.yml\n  - openapi/printful-mockup-generator-api-openapi.yml\n  - openapi/printful-openapi.json\n  - openapi/printful-orders-api-openapi.yml\n  - openapi/printful-shipping-rates-api-openapi.yml\n  - openapi/printful-store-products-api-openapi.yml\n  - openapi/printful-warehouse-api-openapi.yml\n\
  \  - openapi/printful-webhooks-api-openapi.yml\n- scope: stores_list/read\n  description: Read access to Stores\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/printful-catalog-api-openapi.yml\n  - openapi/printful-files-api-openapi.yml\n  - openapi/printful-mockup-generator-api-openapi.yml\n  - openapi/printful-openapi.json\n  - openapi/printful-orders-api-openapi.yml\n  - openapi/printful-shipping-rates-api-openapi.yml\n  - openapi/printful-store-products-api-openapi.yml\n  - openapi/printful-warehouse-api-openapi.yml\n  - openapi/printful-webhooks-api-openapi.yml\n- scope: webhooks\n  description: Read and Write access to Webhooks\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/printful-catalog-api-openapi.yml\n  - openapi/printful-files-api-openapi.yml\n  - openapi/printful-mockup-generator-api-openapi.yml\n  - openapi/printful-openapi.json\n  - openapi/printful-orders-api-openapi.yml\n  - openapi/printful-shipping-rates-api-openapi.yml\n  - openapi/printful-store-products-api-openapi.yml\n\
  \  - openapi/printful-warehouse-api-openapi.yml\n  - openapi/printful-webhooks-api-openapi.yml\n- scope: webhooks/read\n  description: Read access to Webhooks\n  flows:\n  - authorizationCode\n  sources:\n  - openapi/printful-catalog-api-openapi.yml\n  - openapi/printful-files-api-openapi.yml\n  - openapi/printful-mockup-generator-api-openapi.yml\n  - openapi/printful-openapi.json\n  - openapi/printful-orders-api-openapi.yml\n  - openapi/printful-shipping-rates-api-openapi.yml\n  - openapi/printful-store-products-api-openapi.yml\n  - openapi/printful-warehouse-api-openapi.yml\n  - openapi/printful-webhooks-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/printful/scopes/printful-scopes.yml
summary_line: 11 scopes · authorizationCode
tags:
- Print on Demand
- Fulfillment
- E-Commerce
- Dropshipping
- Merchandise
token_bound: false
token_urls:
- https://www.printful.com/oauth/token
---
