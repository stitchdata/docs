---
title: "Pendo (v1): Fix pagination data loss in non-event streams"
content-type: "changelog-entry"
date: 2026-12-02
entry-type: bug-fix
entry-category: integration
connection-id: pendo
connection-version: 1
pull-request: "https://github.com/singer-io/tap-pendo/pull/147"
---
{{ site.data.changelog.metadata.single-integration | flatify }}

We've improved our {{ this-connection.display_name }} (v{{ this-connection.this-version }}) integration to fix pagination data loss in non-event streams.