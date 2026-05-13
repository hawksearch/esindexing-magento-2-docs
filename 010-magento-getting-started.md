---
title: Getting Started
slug: magento-getting-started
order: 10
parentDocSlug: magento-connector-overview
categorySlug: connectors
---

## General Setup and Usage

### Hawksearch Account

You do need an [account][1] with Hawksearch before you can get started. Please contact us at [<<hawksearchSignupContactEmail>>][2] to establish Hawksearch license.

### Magento Extension Installation

To see detailed installation instructions and all available commands, check out the [hawksearch/esindexing-magento-2 GitHub repository][3].

### Magento Configuration

Make sure [Message Queues][4] are configured on the <<glossary:Magento>> store. To have message queues processing in automatic mode [cron jobs][5] should be configured.

#### API Connection settings

In the Admin panel of your <<glossary:Magento>> project fill in _API Key_, _Client Guid_ settings and select _Hawksearch Environment_ on **Stores > Configuration > Hawksearch > Connection Settings** tab. Details to find the _API Key_ and _Client Guid_ are posted on [here][6].

Specify API URLs depending on _Hawksearch Environment_ selected. Find out all available domains [here][7].

### Tune-in Hawksearch Dashboard

#### Fields Configuration

Before you push Magento data to HawkSearch it requires some [Fields to be created][8] in Hawksearch Dashboard.

#### Indexing

Go to **Stores > Configuration > Hawksearch > Indexing** and enable indexing. You are ready to make your first data push to Hawksearch! To accomplish this run the following CLI command:

```shell
php bin/magento indexer:reindex hawksearch_entities
```

[1]: https://developerdocs.hawksearch.com/docs/quickstart-hawksearch-dev-account "Signup Hawksearch Account"
[2]: mailto:<<hawksearchSignupContactEmail>>
[3]: https://github.com/hawksearch/esindexing-magento-2 "Hawksearch for Magento Open Source and Adobe Commerce extension repository"
[4]: doc:magento-message-queues "Magento Message Queues"
[5]: https://experienceleague.adobe.com/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs.html?lang=en "Cron jobs configuration"
[6]: https://developerdocs.hawksearch.com/reference/authentication "Hawksearch Authentication"
[7]: https://developerdocs.hawksearch.com/docs/deployment "Hawksearch environments"
[8]: doc:magento-indexing#indexed-fields "Fields"
