---
title: Search Tuning
slug: magento-search-tuning
order: 25
parentDocSlug: magento-connector-overview
categorySlug: connectors
---

## Merchandising Visibility Rules

> 📘 Note
> 
> Visibility rules outlined in this section should be add only for HawkSearch Connector version prior 0.7.0. Starting 0.7.0 the different product visibility logic was developed which doesn't require adding Merchandising Visibility Rules

Magento has 4 options for Product Visibility: 

1. “Not Visible Individually”
2. “Catalog”
3. “Search”
4. “Catalog, Search”

For better support of Magento’s Catalog visibility logic we need to create a couple of Conditional Visibility rules. Go to Merchandising > Visibility Rules. Create a Conditional rule **Hide products with "Search" visibility on Category pages**

Select items to hide:

![](https://files.readme.io/837bb44-image.png)

And specify hide trigger:

![](https://files.readme.io/546e5cb-image.png)

Create one more rule **Hide products with "Catalog" visibility within regular search**

Select items to hide:

![](https://files.readme.io/dfaa5d4-image.png)

And specify hide trigger:

![](https://files.readme.io/c071349-image.png)

Here you go! You can test your search results.
