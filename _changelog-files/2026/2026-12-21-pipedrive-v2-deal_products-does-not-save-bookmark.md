---
title: "Pipedrive (v2): Fix deal_products bookmark saving"
content-type: "changelog-entry"
date: 2026-12-21
entry-type: improvement
entry-category: integration
connection-id: pipedrive
connection-version: 2
pull-request: "https://github.com/singer-io/tap-pipedrive/pull/165"
---
{{ site.data.changelog.metadata.single-integration | flatify }}

We've fixed an issue that prevented the `deal_products` stream from saving its bookmark.