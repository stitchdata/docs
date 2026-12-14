---
title: "Workday RaaS (v1): Keep the report connection alive while Workday builds the report"
content-type: "changelog-entry"
date: 2026-12-10
entry-type: improvement
entry-category: integration
connection-id: workday-raas
connection-version: 1
pull-request: "https://github.com/singer-io/tap-workday-raas/pull/42"
---
{{ site.data.changelog.metadata.single-integration | flatify }}

We've improved our {{ this-connection.display_name }} (v{{ this-connection.this-version }}) integration to keep the report connection alive while Workday builds the report.