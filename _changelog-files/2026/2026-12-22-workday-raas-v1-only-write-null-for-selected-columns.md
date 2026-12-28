---
title: "Workday RaaS (v1): Only write null for selected columns"
content-type: "changelog-entry"
date: 2026-12-22
entry-type: improvement
entry-category: integration
connection-id: workday-raas
connection-version: 1
pull-request: "https://github.com/singer-io/tap-workday-raas/pull/48"
---
{{ site.data.changelog.metadata.single-integration | flatify }}

We've improved our {{ this-connection.display_name }} (v{{ this-connection.this-version }}) integration to only write null for selected columns.