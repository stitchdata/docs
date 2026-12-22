---
title: "JIRA (v2): Fix SCHEMA emission for streams missing from the catalog during sync"
content-type: "changelog-entry"
date: 2026-12-16
entry-type: bug-fix
entry-category: integration
connection-id: jira
connection-version: 2
pull-request: "https://github.com/singer-io/tap-jira/pull/143"
---
{{ site.data.changelog.metadata.single-integration | flatify }}

We've improved our {{ this-connection.display_name }} (v{{ this-connection.this-version }}) integration to fix SCHEMA emission for streams missing from the catalog during sync.