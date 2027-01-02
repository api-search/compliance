---
api_specs:
- filename: tracepass-eu-openapi.yml
  format: yaml
  label: TracePass API
  slug: tracepass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tracepass-eu/openapi/tracepass-eu-openapi.yml
claim_count: 2
description: ''
doc:
  attestations:
  - framework: ISO27001
    issuer: null
    period: null
    report_access: unstated
    scope: null
    text: Not yet held. The controls above (encryption, access control, backups, audit logging) are the substance an ISO 27001 ISMS formalises, but no certificate has been issued and no audit is in progress.
    type: certification
  - framework: SOC2
    issuer: null
    period: null
    report_access: unstated
    scope: null
    text: Not yet held, no audit window scheduled.
    type: report
  trust_center:
    url: https://www.tracepass.eu/trust
frameworks:
- ISO27001
- SOC2
layer: compliance
layer_version: 0.1.0
layout: compliance
method: harvested
model: claude-haiku-5-5
name: tracepass-eu
provenance_date: '2026-11-10'
provider_name: TracePass
provider_slug: tracepass-eu
slug: tracepass-eu-compliance
source_date: '2026-11-10'
source_filename: tracepass-eu-compliance.yml
source_heading: Compliance
source_page: https://www.tracepass.eu/trust
source_url: ''
source_yaml: "# Read from the provider's own page by engine/business/harvest-business.py. Every `text` is quoted verbatim from `url` (or the row's `source`); `unstated` means the page did not say.\ncompliance: 0.1.0\nprovider: tracepass-eu\naid: tracepass-eu\nurl: https://www.tracepass.eu/trust\nsource_date: '2026-11-10'\nx-apis-io-derivation:\n  synthetic: false\n  method: harvested\n  read: '2026-11-10'\n  tool: engine/business/harvest-business.py\n  model: claude-haiku-5-5\ntrust_center:\n  url: https://www.tracepass.eu/trust\nattestations:\n- framework: ISO27001\n  type: certification\n  scope: null\n  period: null\n  issuer: null\n  report_access: unstated\n  text: Not yet held. The controls above (encryption, access control, backups, audit logging) are the substance\n    an ISO 27001 ISMS formalises, but no certificate has been issued and no audit is in progress.\n- framework: SOC2\n  type: report\n  scope: null\n  period: null\n  issuer: null\n  report_access: unstated\n  text: Not\
  \ yet held, no audit window scheduled.\n"
source_yaml_url: https://artifacts.apis.io/tracepass-eu/compliance/tracepass-eu-compliance.yml
stated_fields:
- attestations
summary_line: 2 quoted statements, read from tracepass-eu's own page on 2026-11-10.
synthetic: false
tags:
- Company
- Artificial Intelligence
- Digital Product Passport
- EU-Regulation
- Sustainability
---
