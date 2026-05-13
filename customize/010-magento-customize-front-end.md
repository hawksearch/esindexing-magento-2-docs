---
title: Front-end Customization
slug: magento-customize-front-end
order: 10
parentDocSlug: magento-customize
categorySlug: connectors
---

The extension is pre-built  with [Hawksearch VUE SDK][^1] and uses[ vue-hawksearch-app][^2] bundler to consolidate all dependencies in one file. The bundled JS file is located in `view/frontend/web/js/vue-hawksearch-app.js` file.

## Customise JS components

There is a possibility to customise Vue components and re-pack the `vue-hawksearch-app.js` using npm.  Read details about rebuilding` vue-hawksearch-app.js` in [vue-hawksearch-app][^2] project directory.

To [Replace a default component][^6] `hawksearchVueSDK` with a custom one, place your `requirejs-config.js` file in one of the following directories:
- Your theme files: `<theme_dir>`
- Your module view files: `<module_dir>/view/frontend`

Your `requirejs-config.js` should contain the following:

```javascript
var config = {
  "map": {
    "*": {
      "hawksearchVueSDK": "<custom_component>",
    }
  }
};
```

`<custom_component>` could be a path to a file in module's view directory, for example `Vendor_Module/js/vue-hawksearch-app` or path to a theme file, for example `js/custom-vue-hawksearch-app`.

## Customise VUE templates

VUE components' templates are loaded into `before.body.end` block in `hawksearch_esindexing_components` layout handler. You can rewrite any existing template or add new templates in your own theme. 

Steps to override VUE template:

1. Create `.phtml` file and load it into `before.body.end` block in hawksearch_esindexing_components layout handler.
2. Create the markup for the component template in `.phtml` file. Replace `<component-name>` with the name of overriding component

```html
<script id="vue-hawksearch-<component-name>" type="x-template">
    <!-- Component template code -->
</script>
```

See an example of overriding [Custom Select Component][^3].

Find the list of all available components in Development reference: [List of Vue.js components][^4] or in [vue-hawksearch/src/components][^5] folder on GitHub.

## Extend VUE SDK config

VUE SDK [configuration options][^7] can be extended before VUE widget is initialized. The recommended approach to customize any of VUE configuration option is to create [After plugin][^8] for config processor. All VUE config processors are located in `\HawkSearch\EsIndexing\Model\Layout\ConfigProcessor\Vue` namespace.
For example, to extend [Search Config][^9] follow these steps:

1. Declare the plugin in `etc/frontend/di.xml` of your custom `Vendor_Module` extension
    ```xml
    <type name="HawkSearch\EsIndexing\Model\Layout\ConfigProcessor\Vue\VueSearchConfigProcessor">
        <plugin name="SearchConfigExtended" type="Vendor\Module\Plugin\VueSearchConfigProcessorExtentedPlugin" />
    </type>

    ```
2. Define the plugin method
    ```php
    
    <?php
    namespace Vendor\Module\Plugin;

    use HawkSearch\EsIndexing\Model\Layout\ConfigProcessor\Vue\VueSearchConfigProcessor;

    class VueSearchConfigProcessorExtentedPlugin
    {
        public function afterProcess(VueSearchConfigProcessor $subject, $result, $jsConfig)
        {
            $jsConfig['searchConfig']['infiniteScroll'] = true;
            return $jsConfig;
        }
    }

    ```


[^1]: https://github.com/hawksearch/vue-hawksearch
[^2]: https://github.com/hawksearch/vue-hawksearch-app
[^3]: doc:creating-widgets-with-vue-sdk#custom-select-component
[^4]: doc:development-reference-list-of-vuejs-components
[^5]: https://github.com/hawksearch/vue-hawksearch/tree/master/src/components
[^6]: https://developer.adobe.com/commerce/frontend-core/javascript/custom/#replace-a-default-component
[^7]: doc:vue-sdk-configuration-options
[^8]: https://developer.adobe.com/commerce/php/development/components/plugins/#after-methods
[^9]: doc:vue-sdk-configuration-options#search-config