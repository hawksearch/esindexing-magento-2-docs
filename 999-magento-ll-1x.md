---
title: Magento LL 1.x
slug: magento-ll-1x
order: 999
parentDocSlug: magento-connector-overview
categorySlug: connectors
---

# Data Feed Plugin

## Overview

This document describes the process of installing the Magento Plugin on community or Enterprise version of Magento. The plugin will help you get your site up and running with Hawksearch. Hawksearch is a SaaS application that offers advanced search capabilities to e-commerce and publishing websites. Hawksearch has been installed on a number of e-commerce websites that are built on Magento Platform (Community & Enterprise).

The document will describe in detail the process of installing the plugin on your Magento (community or enterprise version) instance and get Hawksearch up and running on your ecommerce site.

_**NOTE: These plugins work with the following versions of the Magento Platform.**_

- Magento Community (1.6 CE – 1.9 CE)
- Magento Enterprise (1.11 EE – 1.14 EE)

There are currently two separate Magento Extensions available for Hawk. These two extensions can be installed separately and can work independently.

1. Hawksearch Data Export: This plugin will allow you to set up the data feeds for Hawksearch export. These feeds will conform to the guidelines provided in the Hawksearch Data Feed Guidelines.  
   _**NOTE: For additional details regarding the files and file formats please reference the Data Feed Guidelines document**_
2. Hawksearch Proxy Hybrid Integration (front end): This plugin will allow you to set up the search page on your Magento site using the Proxy Hybrid integration method. This will cover installation of the search ahead feature on the search textbox as well as the search page.  
   _**NOTE: Please reference the Hawksearch- Hybrid Proxy Integration guide for additional details regarding the Hybrid Proxy implementation**_

## Installing the Plugin

NOTE: The plugin is not currently available in the Magento market place. Please talk to your sales representative on Hawksearch for receiving the code for the plugin.  
There are two ways of installing the Magento plugin

1. Using the "Magento Connect Manager"
2. Manual Installation – Copying the files directly on your Magento Server

## Using the "Magento Connect Manager"

### Step 1

Login to your Magento Backend and click on the System tab on the top navigation. You should see the Magento Connect link on the menu. Mouse over it and click on the Magento Connect Manager as shown in screenshot below.

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/3245812-worddavb1e5912dfafd97e16b51e14d07150305.png",
        "",
        ""
      ],
      "align": "center"
    }
  ]
}
[/block]


### Step 2

You will be required to login again. Please enter your admin credentials for the "Magento Connect Manager" login.  
_**NOTE: You will be required to have full administration privileges for your Magento account to download this plugin.**_

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/6145881-worddav9a43a0e3f6aa3b57faacc41db0183779.png",
        "",
        ""
      ],
      "align": "center"
    }
  ]
}
[/block]


### Step 3

Once authorized you will then be taken to the Magento Connect Manager page as shown in screenshot below. This is where you will need to upload the compressed file (with .tgz extension) provided to you by your Hawksearch Project Manager.

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/f9697f1-worddav94078ecaff312dd7a794b83ef5b6cb34.png",
        "",
        ""
      ],
      "align": "center"
    }
  ]
}
[/block]


For installing the Data Feed Generation plugin please use the "Hawksearch_Datafeed-..\*.tgz" file.

### Step 4

If everything has been installed successfully and you do not run into any issues you should see a message clarifying that the package was installed successfully on the Magento Instance

```
Package installed:  community Hawksearch_Datafeed 0.1.0Cleaning cache..
Cache cleaned successfully
```

_**NOTE: If you see any errors installing the plugin please reach out to your Hawksearch Project Manager or email** [customerservice@hawksearch.com](mailto:customerservice@hawksearch.com)_

## Manual installation

If you do not wish to use the Magento Connect Manager, you can install the module manually with the following steps:

- Backup your store database and web directory
- Disable compilation if enabled.
- Unzip the data feed plugin on your computer. Your Hawksearch account manager will provide you with the Hawksearch_Datafeed-[version].tgz file.
- Use your FTP client to upload the "app" and "hawksearch" directories from the unzipped module to your store root.
- Logout and Login again from the Magento admin (to clear the ACL).
- Refresh your magneto cache.
- Re-enable compilation if desired.

## Configuration

This section allows you to initialize and control the settings of how the data feed plugin is configured in your Magento environment. In this section you will control the following settings:

- Error Handling Settings
- Data Feed Attribute Settings
- Cron Settings for generating feeds on a schedule

## General

On landing on the default configuration page you should now see the Hawksearch Configuration options on the Left Navigation area. Depending on plugins installed (Data Export, Hybrid Proxy or both) you will see one or both of the options under the Hawksearch area.

1. **Activation**: The enabled field indicates if the plugin has been enabled on the site.
2. **Logging**: This setting controlled by the "Enable Logging" field indicates if the error logging has been currently enabled on the plugin.
3. **Version number**: The version number indicates the current version number of the plugin you are using.

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/6be8b9c-worddav4ad70366505d3e1dc3c3baab90458b9d.png",
        "",
        ""
      ],
      "align": "center"
    }
  ]
}
[/block]


## Feed Settings

For accessing the data feed configuration section please click on the Data Feed Settings link as shown above. You should now be able to access and modify the Data Feed configuration settings. You can make any changes to this section and then use the "Save Config" button on the screen to save your changes.

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/5c1c4a7-worddavc8a8ac7a11848c85838cce82d20c1a19.png",
        "",
        ""
      ],
      "align": "center"
    }
  ]
}
[/block]


### Generate Feed

This button allows you to generate the feed on demand. Once clicked a message will appear letting know the feed is generating.

### Feed Stores

This is the list of the sites that is currently installed on your Magento instance. Select the site(s) you need to generate the feeds for.

### Batch Limit

This setting controls the number of records selected in a single batch by the query when adding records to the feed.

### Allow Out of Stock Items

This setting allows you to select if the out of stock items should be added to the feed.

### Allow Disabled Items

This setting allows you to select if the disabled items should be included in the feed.

### Enable Datafeed Cron task

This setting controls if the cron is enabled to run the feeds on a scheduled basis

### Cron Expression

This setting allows you to specify the cron expression to control the schedule for generating the feeds. Enter a standard 5 part cron expression. See <https://en.wikipedia.org/wiki/Cron> for more information about cron expressions. Note that the job cannot be scheduled to run more frequently than hourly (sample expression to run daily at 2 AM: 0 2 \* \* \*).

### Feed Cron Email

This setting allows you to specify an email address that an email should go out to, once the feed has been generated successfully.

## Image Cache

This section allows you to control the setting for the image cache generation process. If you are using Hawksearch auto suggest or the Hawksearch JavaScript implementation for front end integration, the image cache generation process helps generate images in the sizes needed by the auto suggest. Note that the Hawksearch image cache generation tool uses the "Small Image" as the source image for generating the cache. If your products do not have a small image assigned, a place holder image will be used.

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/c168de7-worddav567312efbb7fd3bd671dbcda24c4deb1.png",
        "",
        ""
      ],
      "align": "center"
    }
  ]
}
[/block]


### Generate Image Cache

This button is used to generate the image cache on demand. Once clicked you will see a message that indicates the image cache generation process has started and specifying the number of images that will be generated on the cache

### Image Width

This setting controls the width dimension to use for the thumbnail image. This setting is required for generating the image cache

### Image Height

This setting controls the height dimension to use for the thumbnail image. This setting is NOT required. If the value is not specified the same dimension that is used for the width of the image will be used for the height of the image.

### Enable Imagecache Cron

This setting is used to control if the image cache generation cron is enabled to generate images on the scheduled basis

### Cron Expression

If the imagecache cron is enabled. This setting is used to specify the cron expression to specify the schedule for generating the image cache.

### Imagecache Cron Email

This setting allows you to specify an email address that an email should go out to, once the image cache generation has been completed successfully.

## Usage

If the plugin has been installed successfully on your Magento instance you will now begin to see corresponding sections in your Magento backend. To access the configuration for the Hawksearch, please login to your Magento admin and click on the System Tab. Under System please click on the "Configuration tab" as shown in screenshot below

### Specifying Searchable Attributes

The Hawksearch data feed tool respects your Magento settings for searchable attributes. In order to include an attribute in the data feed, select the attribute you wish to export from "Manage Attributes". Under the "Frontend Properties" tab, set the "Use in Quick Search" value to "Yes" and save the attribute. Regenerate the data feed from the Hawksearch Data Feed configuration page.

### On Demand Feed and Image Cache Generation

If you need to generate the feeds or the image cache "On Demand", you can use the "Generate Feed" button under the "Feed configuration" section or the "Generate Image Cache" button specified under the "Image Cache Generation" section specified above. The feeds are generated in the hawksearch/feeds folder outside your var directory. The hawksearch/feeds folder will contain a sub directory for each store view selected in the "Feed Stores" configuration item. The list of all folders will be provided in the hawksearchfeedsummary.json file located in the hawksearch/feeds directory  
For both feed generation and image cache generation, as soon as the button is clicked a lock file is placed inside the hawksearch/feeds directory. This prevents a second process from being kicked off and running at the same time. Once the button is clicked the feed file generation process begins. Once the process finishes the lock file will be removed. Note that the image cache and feed generation must be run separately and cannot be run concurrently.

### Cron Job Feed and Image Cache Generation

The Hawksearch data feed and image cache generation cron jobs utilize the standard Magento cron system. Make sure to flush the Magento cache after saving changes to the cron settings when testing.

# Magento Troubleshooting

## Issue 1: Feeds are Not getting refreshed

1. Login to Magento dashboard and navigate to System >> Configuration >> HawkSearch >. Datafeed Settings > Hit Generate Feeds button.
2. If you get an error that file is locked then ask the client to check Cron log for error details (this should be a folder on their end)
3. If no file is updated then that means the error is not getting to the error file. In this case, try deleting all feed files from the folder on their end and hit Generate feeds button again.
4. If it goes through fine then all good. If not, check with Magento developer.
5. Also, try clearing Cache in Magento, navigate to System >> Cache Management >> Flush Cache storage and Flush Magento Cache >> Try to Generate feeds again.

# Proxy/Hybrid Plugin

## Overview

This document describes the process of installing the Magento Plugin on commercial or Enterprise version of Magento. The plugin will help you get your site up and running with Hawksearch. Hawksearch is a SaaS application that offers advanced search capabilities to e-commerce and publishing websites. Hawksearch has been installed on a number of e-commerce websites that are built on Magento Platform (Community & Enterprise).

The document will describe in detail the process of installing the plugin on your Magento (community or enterprise version) instance and get Hawksearch up and running on your ecommerce site.

**_NOTE: These plugins work with the following versions of the Magento Platform._**

- Magento Community (1.6 CE – 1.9 CE)
- Magento Enterprise (1.11 EE – 1.14EE)

There are currently two separate Magento Extensions available for Hawk. These two extensions can be installed separately and can work independently.

1. Hawksearch Data Export: This plugin will allow you to set up the data feeds for Hawksearch export. These feeds will conform to the guidelines provided in the Hawksearch Data Feed Guidelines.  
   **_NOTE: For additional details regarding the files and file formats please reference the Data Feed Guidelines document_**
2. Hawksearch Proxy Hybrid Integration (front end): This plugin will allow you to set up the search page on your Magento site using the Proxy Hybrid integration method. This will cover installation of the search ahead feature on the search textbox as well as the search page.  
   **_NOTE: Please reference the Hawksearch- Hybrid Proxy Integration guide (this document) for details regarding the Hybrid Proxy implementation_**

## Installing the Plugin

NOTE: The plugin is not currently available in the Magento market place. Please talk to your sales representative on Hawksearch for receiving the code for the plugin.

There are two ways of installing the Magento plugin

1. Using the “Magento Connect Manager”
2. Manual Installation – Copying the files directly on your Magento Server  
   Using the “Magento Connect Manager”

## Using the “Magento Connect Manager”

### Step 1

Login to your Magento Backend and click on the System tab on the top navigation. You should see the Magento Connect link on the menu. Mouse over it and click on the Magento Connect Manager as shown in screenshot below.

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/6151b1a-m1.jpg",
        "",
        ""
      ],
      "align": "center"
    }
  ]
}
[/block]


### Step 2

You will be required to login again. Please enter your admin credentials for the “Magento Connect Manager” login.

**_NOTE: You will be required to have full administration privileges for your Magento account to download this plugin._**

### Step 3

Once authorized you will then be taken to the Magento Connect Manager page as shown in screenshot below.  This is where you will need to upload the compressed file (with .tgz extension) provided to you by your Hawksearch Project Manager.

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/ea4cac3-mag2.jpg",
        "",
        ""
      ],
      "align": "center"
    }
  ]
}
[/block]


### Step 4

If everything has been installed successfully and you do not run into any issues you should see a message clarifying that the package was installed successfully on the Magento Instance.

```
Package installed:  
   community Hawksearch_Proxy x.x.x
Cleaning cache..
Cache cleaned successfully
```

**NOTE: If you see any errors installing the plugin please reach out to your Hawksearch Project Manager or email [support@hawksearch.com](mailto:support@hawksearch.com).**

### Manual Installation

If you do not wish to use the Magento Connect Manager, you can install the module manually with the following steps:

- Backup your store database and web directory
- Disable compilation if enabled.
- Unzip the data feed plugin on your computer. Your Hawksearch account manager will provide you with the Hawksearch_Proxy-[version].tgz file.
- Use your FTP client to upload the “app” and “hawksearch” directories from the unzipped module to your store root.
- Logout and Login again from the Magento admin (to clear the ACL).
- Refresh your magneto cache.
- Re-enable compilation if desired.

## Configuration

Configuration of the Hawksearch Proxy module is configuration scope dependent. The tracking URLs and category synchronization job settings are set at the default scope, and the behavior settings are set at the store view level.

### Default Scope

On landing on the default configuration page you should now see the Hawksearch Configuration options on the Left Navigation area. Depending on plugins installed (Data Export, Hybrid Proxy or both) you will see one or both of the options under the Hawksearch area. Select the HawkProxy Settings tab.

1. General tab
   1. The version number is reported.  
      ![](https://files.readme.io/a2f1a43-mag3.jpg)
2. Proxy Module Settings
   1. Hawksearch Tracking URL (Development)  
      This parameter controls the test site URL to point to for Hawksearch test environment ([\<https://test.hawksearch.net>](https://test.hawksearch.net))
   2. Hawksearch Tracking URL (Production)  
      This parameter controls the production site URL to point to for Hawksearch production environment ([\<https://dashboard-na.hawksearch.com>](https://dashboard-na.hawksearch.com))  
      ![](https://files.readme.io/ddd65f6-mag4.jpg)
3. Synchronization Settings
   1. Synchronize  
      If you are powering the category pages on your Magento site through Hawksearch, this button will launch a background process that will send basic category data (such as the URL and category ID) to the Hawksearch engine for each managed store view. Categories can be managed individually or globally, see Store View configuration below. Note this does not include product data or product/category associations; use the Hawksearch Data Feed module to synchronize product data.
   2. Enable Cron Sync  
      This setting allows you to enable the cron job to synchronize categories on a regular basis.
   3. Cron Expression  
      This setting allows you to specify the cron expression to control the schedule for running the synchronization task. Enter a standard 5 part cron expression. See <https://en.wikipedia.org/wiki/Cron> for more information about cron expressions. Note that the job cannot be scheduled to run more frequently than hourly (Sample for running daily at 2AM: 0 2 \* \* \*).
   4. Cron Email  
      This setting allows you to specify an email address that an email should go out to, once Categories have been synchronizes successfully via the cron job.  
      ![](https://files.readme.io/faa4a36-mag5.jpg)

### Store View Scope

[block:image]
{
  "images": [
    {
      "image": [
        "https://files.readme.io/d12be0f-mag6.jpg",
        "",
        ""
      ],
      "align": "center"
    }
  ]
}
[/block]


1. General
   1. Enabled  
      This setting controls if the plugin has been enabled for the current store view.
   2. Enable logging  
      This setting controls if logging is enabled in the current store view. If logging is enabled, data will be saved in var/log/hawkproxy.log. Note that system logging must also be enabled for this to function.
2. Proxy Module Settings
   1. Engine Name  
      This is the engine name to connect to on the Hawksearch site. This will be provided by your Hawksearch project/account manager
   2. Hawksearch API Key  
      This is the API key that is used by the module to connect to Hawksearch Rest API to generate the landing pages. This will be provided by your Hawksearch project/account manager
   3. Order Tracking Key  
      This is the identifier used to uniquely identify your account in the image pixel that is added to the order confirmation page on the site to track orders and generate appropriate reports in Hawksearch. This will be provided by your Hawksearch project/account manager.
   4. Run Mode  
      This indicates if the plugin is currently connected to the staging account or the production account.
   5. Manage Categories  
      This setting indicates if categories are managed through Hawksearch. Set to “Yes” to allow the Hawksearch Proxy module to manage your category landing pages.
   6. Manage All Categories  
      This setting indicates if all categories are managed through Hawksearch. If set to “Yes”, Hawksearch landing pages will be used for all categories. If set to “No”, only categories with the “Hawksearch Landing Page” setting set to “Yes” will be managed (set via the Magento “Manage Categories” section on the “General” tab).
   7. Manage Search  
      This setting indicates that the search is being powered through Hawksearch. See “The Search Box Auto Suggest” below.
   8. Search box HTML ID’s  
      This setting should match the Id of the text box for search that is currently used on the header of your Magento site. If your pages use more than one search box, enter the HTML ID’s of each box you wish to attach to the Hawksearch Auto Suggest tool.
   9. Add Custom URL route for search (In development now). Set to “No” for production installations.
   10. Custom search route (in development now).
   11. Use Category URL Suffix (in development now).

## Layout Changes

The Hawksearch Proxy module does not alter any existing templates in your store. You may need to alter your existing templates to produce an optimum customer experience.

### The Search Box Auto Suggest

The standard Magneto mini search form has a basic auto suggest tool attached to it in the template file. If you are using the Hawksearch Auto Suggest tool, please remove the Magento Auto Suggest tool from your search form with the following steps:

1. Locate the search form template in Magento (named “form.mini.phtml” by default). This file is usually found in your themes template folder in “catalogsearch/form.mini.phtml”. If you are not sure which package/theme your store is using, you can follow the following directions to activate “Template Path Hints” and find the exact path to the file.
   1. In the Magento admin, go to System::Configuration.
   2. Change the Configuration Scope to the store view you are using Hawksearch auto suggest with (Note that you must choose a website or store view scope. Path hints cannot be activated globally).
   3. Select Advanced::Developer (usually the last item on the left).
   4. Under the “Debug” tab, set “Template Path Hints” to “Yes”.
   5. Save the configuration.
   6. Clear the Magento cache.
   7. Reload a frontend page that has the search box.
   8. Locate the search box on the page, it should have a small red box above it with the relative path to the “form.mini.phtml” file. This path is relative to your sites “app/design/” folder.
   9. Return to the admin configuration and deactivate the “Template Path Hints”.
2. Open the “form.mini.phtml” file identified above for editing, and remove the JavaScript lines related to activating the native auto suggest:
   ```javascript
   <script type="text/javascript">                                                                   
      //<![CDATA[
          var searchForm = new Varien.searchForm('search_mini_form', 'search', '');
          searchForm.initAutocomplete('<?php echo $catalogSearchHelper->getSuggestUrl() ?>', 'search_autocomplete');
      //]]>
      </script>
   ```
