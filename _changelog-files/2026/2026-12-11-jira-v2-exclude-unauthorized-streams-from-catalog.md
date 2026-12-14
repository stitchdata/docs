---
title: "JIRA (v2): Exclude unauthorized streams from catalog"
content-type: "changelog-entry"
date: 2026-12-11
entry-type: improvement
entry-category: integration
connection-id: jira
connection-version: 2
pull-request: "https://github.com/singer-io/tap-jira/pull/141"
---
{{ site.data.changelog.metadata.single-integration | flatify }}

We've improved our {{ this-connection.display_name }} (v{{ this-connection.this-version }}) integration to exclude unauthorized streams from catalog.