---
title: "Taboola (v2): Accept --properties by switching CLI parsing to singer.utils.parse_args"
content-type: "changelog-entry"
date: 2026-12-11
entry-type: improvement
entry-category: integration
connection-id: taboola
connection-version: 2
pull-request: "https://github.com/singer-io/tap-taboola/pull/31"
---
{{ site.data.changelog.metadata.single-integration | flatify }}

We've improved our {{ this-connection.display_name }} (v{{ this-connection.this-version }}) integration to accept --properties by switching CLI parsing to singer.utils.parse_args.