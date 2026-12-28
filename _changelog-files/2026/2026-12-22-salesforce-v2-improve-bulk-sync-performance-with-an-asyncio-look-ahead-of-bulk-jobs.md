---
title: "Salesforce (v2): Improve Bulk sync performance with an asyncio look-ahead of Bulk jobs"
content-type: "changelog-entry"
date: 2026-12-22
entry-type: improvement
entry-category: integration
connection-id: salesforce
connection-version: 2
pull-request: "https://github.com/singer-io/tap-salesforce/pull/230"
---
{{ site.data.changelog.metadata.single-integration | flatify }}

We've improved our {{ this-connection.display_name }} (v{{ this-connection.this-version }}) integration to improve Bulk sync performance with an asyncio look-ahead of Bulk jobs.