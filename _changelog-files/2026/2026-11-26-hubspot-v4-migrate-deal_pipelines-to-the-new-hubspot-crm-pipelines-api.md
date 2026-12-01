---
title: "HubSpot (v4): Migrate deal_pipelines to the new HubSpot CRM Pipelines API"
content-type: "changelog-entry"
date: 2026-11-26
entry-type: improvement
entry-category: integration
connection-id: hubspot
connection-version: 4
pull-request: "https://github.com/singer-io/tap-hubspot/pull/312"
---
{{ site.data.changelog.metadata.single-integration | flatify }}

We've improved our {{ this-connection.display_name }} (v{{ this-connection.this-version }}) integration to migrate the `deal_pipelines` stream to the new HubSpot CRM Pipelines API.