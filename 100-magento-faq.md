---
title: FAQ
slug: magento-faq
order: 100
parentDocSlug: magento-connector-overview
categorySlug: connectors
---

### Product attribute is mapped but not indexed

**Q**: I added mapping "HawkSearch Label" = _stock_  to "Magento Attribute" = _quantity_and_stock_status_. However, we receive field _quantity_and_stock_status_ instead of _stock_ based of the mapping configuration.
**A**: Follow these steps:
 1. Make sure that configuration is set correctly in _Stores > Configuration > Hawksearch > Products_
 2. Make sure that Global configuration value is not rewritten with Store level configuration value with old data
 3. If everything looks good from admin panel, also make sure that everything works fine on a lower level - in the configuration table itself
    ```
    bin/magento config:show --scope[=SCOPE] --scope-code[=SCOPE-CODE] hawksearch_product_settings/products/custom_attributes
    ```
4. If all previous steps look good, make sure that the message queue consumer has been restarted after the configuration was applied. Magento restarts consumers by default if configuration settings are saved in Admin panel. You can restart  consumers manually 
    ```
    bin/magento queue:consumers:restart
    ```
