---
api_specs:
- filename: strapi-webhooks-asyncapi.yml
  format: yaml
  label: Strapi Webhooks
  slug: strapi-webhooks
  spec_type: AsyncAPI
  url: https://raw.githubusercontent.com/api-evangelist/strapi/refs/heads/main/asyncapi/strapi-webhooks-asyncapi.yml
- filename: strapi-admin-authentication-api-openapi.yml
  format: yaml
  label: Strapi Admin Authentication API
  slug: strapi-admin-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-admin-authentication-api-openapi.yml
- filename: strapi-admin-roles-api-openapi.yml
  format: yaml
  label: Strapi Admin Roles API
  slug: strapi-admin-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-admin-roles-api-openapi.yml
- filename: strapi-admin-users-api-openapi.yml
  format: yaml
  label: Strapi Admin Users API
  slug: strapi-admin-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-admin-users-api-openapi.yml
- filename: strapi-api-tokens-api-openapi.yml
  format: yaml
  label: Strapi API Tokens API
  slug: strapi-api-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-api-tokens-api-openapi.yml
- filename: strapi-authentication-api-openapi.yml
  format: yaml
  label: Strapi Authentication API
  slug: strapi-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-authentication-api-openapi.yml
- filename: strapi-content-entries-api-openapi.yml
  format: yaml
  label: Strapi Content Entries API
  slug: strapi-content-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-content-entries-api-openapi.yml
- filename: strapi-content-manager-api-openapi.yml
  format: yaml
  label: Strapi Content Manager API
  slug: strapi-content-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-content-manager-api-openapi.yml
- filename: strapi-content-types-api-openapi.yml
  format: yaml
  label: Strapi Content Types API
  slug: strapi-content-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-content-types-api-openapi.yml
- filename: strapi-permissions-api-openapi.yml
  format: yaml
  label: Strapi Permissions API
  slug: strapi-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-permissions-api-openapi.yml
- filename: strapi-roles-api-openapi.yml
  format: yaml
  label: Strapi Roles API
  slug: strapi-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-roles-api-openapi.yml
- filename: strapi-transfer-tokens-api-openapi.yml
  format: yaml
  label: Strapi Transfer Tokens API
  slug: strapi-transfer-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-transfer-tokens-api-openapi.yml
- filename: strapi-upload-api-openapi.yml
  format: yaml
  label: Strapi Upload API
  slug: strapi-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-upload-api-openapi.yml
- filename: strapi-users-api-openapi.yml
  format: yaml
  label: Strapi Users API
  slug: strapi-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-users-api-openapi.yml
- filename: strapi-webhooks-api-openapi.yml
  format: yaml
  label: Strapi Webhooks API
  slug: strapi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strapi/openapi/strapi-webhooks-api-openapi.yml
claim_count: 2
description: ''
doc:
  attestations:
  - framework: SOC2
    issuer: null
    period: null
    report_access: unstated
    scope: null
    text: SOC 2 certified
    type: certification
  - framework: GDPR
    issuer: null
    period: null
    report_access: unstated
    scope: null
    text: GDPR compliant
    type: compliance
  trust_center:
    url: https://strapi.io/security
frameworks:
- GDPR
- SOC2
layer: compliance
layer_version: 0.1.0
layout: compliance
method: harvested
model: claude-haiku-5-5
name: Strapi
provenance_date: '2026-11-10'
provider_name: Strapi
provider_slug: strapi
slug: strapi-compliance
source_date: '2026-11-10'
source_filename: strapi-compliance.yml
source_heading: Compliance
source_page: https://strapi.io/security
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ncompliance: 0.1.0\nprovider: Strapi\naid: strapi\nurl: https://strapi.io/security\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\n  discovered_via:\n  - security/strapi-trust-center.yml\ntrust_center:\n  url: https://strapi.io/security\nattestations:\n- framework: SOC2\n  type: certification\n  scope: null\n  period: null\n  issuer: null\n  report_access: unstated\n  text: SOC 2 certified\n- framework: GDPR\n  type: compliance\n  scope: null\n  period: null\n  issuer: null\n  report_access: unstated\n  text: GDPR compliant\n"
source_yaml_url: https://artifacts.apis.io/strapi/compliance/strapi-compliance.yml
stated_fields:
- attestations
summary_line: 2 quoted statements, read from Strapi's own page on 2026-11-10.
synthetic: false
tags:
- Strapi
- CMS
- Content Management
- Headless CMS
- Node.js
- Open Source
---
