---
title: "Workday RaaS (v1): Nested objects include unknown fields not in schema"
content-type: "changelog-entry"
date: 2026-12-16
entry-type: improvement
entry-category: integration
connection-id: workday-raas
connection-version: 1
pull-request: "https://github.com/singer-io/tap-workday-raas/pull/47"
---
{{ site.data.changelog.metadata.single-integration | flatify }}

We've improved our {{ this-connection.display_name }} (v{{ this-connection.this-version }}) integration to nested objects include unknown fields not in schema.