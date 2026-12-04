---
layout: default
title: Installation
nav_order: 4
---
# Installation


## Install the Via Verde App for Splunk

- Get the Via Verde App for Splunk by downloading it from [Splunkbase](https://splunkbase.splunk.com/app/4149/) or browsing to it using the app browser within Splunk Web.
- Determine where and how to install this app in your deployment, using the tables on this page.
- Install the app on the search heads.
- Perform any prerequisite steps before installing, if required and specified in the tables below.
- Complete your installation. Then set the index and the sourcetype as described in [Configuration](configuration.md).


## Distributed deployments

Reference the tables below to determine where and how to install this app in a distributed deployment of Splunk Enterprise or any deployment for which you are using forwarders to get your data in. Depending on your environment, your preferences, and the requirements of the app, you may need to install the app in multiple places.

### Where to install this app

Unless otherwise noted, all supported apps can be safely installed to all tiers of a distributed Splunk platform deployment. See [Where to install Splunk add-ons](https://docs.splunk.com/Documentation/AddOns/released/Overview/Wheretoinstall) in Splunk Add-ons for more information.

This table provides a reference for installing this specific app to a distributed deployment of Splunk Enterprise.

| Splunk platform component | Supported | Required | Comments |
| ------------------------- | --------- | -------- | -------- |
| Search Heads              | Yes       | Yes      | Install this app on all search heads. Dashboards, the data model, the `via_verde_index` macro, and search-time lookups run here. |
| Indexers                  | Yes       | Optional | Required for indexed CSV extractions when the file is not parsed on a heavy forwarder. |
| Heavy Forwarders          | Yes       | Optional | Required for indexed CSV extractions when the monitor runs on the heavy forwarder. |
| Universal Forwarders      | No        | No       | This app does not run on universal forwarders. A universal forwarder can still monitor the CSV and forward it. |


### Distributed deployment compatibility

This table provides a quick reference for the compatibility of this app with Splunk distributed deployment features.

| Distributed deployment feature | Supported | Comments |
| ------------------------------ | --------- | -------- |
| Search Head Clusters           | Yes       | You can install this app on a search head cluster for all search-time functionality. Set `via_verde_index` in an app the deployer pushes, so every member uses the same index. |
| Indexer Clusters               | Yes       | |
| Deployment Server              | Yes       | Supported for deploying via Deployment server |


## Installation walkthroughs

The Splunk Add-Ons manual includes an [Installing add-ons](https://docs.splunk.com/Documentation/AddOns/released/Overview/Installingadd-ons) guide that helps you successfully install any app to your Splunk platform.
For a walkthrough of the installation procedure, follow the link that matches your deployment scenario:

- [Single-instance Splunk Enterprise](https://docs.splunk.com/Documentation/AddOns/released/Overview/Singleserverinstall)
- [Distributed Splunk Enterprise](https://docs.splunk.com/Documentation/AddOns/released/Overview/Distributedinstall)
- [Splunk Cloud](https://docs.splunk.com/Documentation/AddOns/released/Overview/SplunkCloudinstall)
