---
title: "JIRA (v2): Fix duplicate primary keys in the users stream across Jira groups"
content-type: "changelog-entry"
date: 2026-12-11
entry-type: bug-fix
entry-category: integration
connection-id: jira
connection-version: 2
pull-request: "https://github.com/singer-io/tap-jira/pull/142"
---
{{ site.data.changelog.metadata.single-integration | flatify }}

We've improved our {{ this-connection.display_name }} (v{{ this-connection.this-version }}) integration to fix duplicate primary keys in the users stream across Jira groups.