---
title: "Pendo (v1): Use a hash of immutable fields for streams without IDs"
content-type: "changelog-entry"
date: 2026-11-23
entry-type: improvement
entry-category: integration
connection-id: pendo
connection-version: 1
pull-request: "https://github.com/singer-io/tap-pendo/pull/149"
---
{{ site.data.changelog.metadata.single-integration | flatify }}

We've improved our {{ this-connection.display_name }} (v{{ this-connection.this-version }}) integration to use a hash of immutable fields for streams without IDs.