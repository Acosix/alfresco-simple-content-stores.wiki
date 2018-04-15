## Enablement

### Alfresco 5.0+

This addon adds an alternative ContentStore subsystem variant _simple-content-stores_ to the default _unencrypted_ and Enterprise-only _cryptodoc_ variants. This new variant is not active by default and needs to be explicitely activated by setting either
```
simpleContentStores.enabled=true
```
or
```
filecontentstore.subsystem.name=simple-content-stores
```
via the _alfresco-global.properties_ configuration file.

The default configuration of the new subsystem variant will create and configure a single file-based content store nearly identical to the default file-based content store of the _unencrypted_ subsystem variant.

### Alfresco 4.2

This addon modifies the Alfresco Spring context, creating and configuring custom content store instances. It is not active by default and needs to be explicitely activated by setting
```
simpleContentStores.enabled=true
```
via the _alfresco-global.properties_ configuration file.

The default configuration will create and configure a single file-based content store nearly identical to the default file-based content.

## Custom Stores

This addon can be configured to create and configure additional content stores by using custom properties in either _alfresco-global.properties_, or a custom _\*.properties_ file inside the path _alfresco/extension/subsystems/ContentStore/simple-content-stores/simple-content-stores/_. The use of _alfresco-global.properties_ may be the most familiar to any Alfresco administrator as it is most often documented, but the alternative is considered the intended correct approach (any keys in _\*.properties_ files here have - by design of Alfresco subsystems - the final override over _alfresco-global.properites_ as far as the subsystem is concerned). Only for the Alfresco 4.2 specific branch of this addon is the _alfresco-global.properties_ file the only option, since that version does not use the subsystem approach for handling content stores.

Content store configuration can be split into two main parts
1. configuring a unique list (comma-separated) of content store IDs, used to refer to individual content store instances in all further configuration
2. configuring each content store instance
3. defining the root content store (entry point for the ContentService)

### Defining Custom Stores

The unique list of content store IDs is configured via
```
# defaultTenantFileContentStore is the default file-based content store similar to
# the out-of-the-box ContentStore
simpleContentStores.customStores=mySiteFileStore,mySiteRoutingStore,defaultTenantFileContentStore
```

### Configuring Custom Stores

An individual content store instance is configured by first specifying its type, and then setting any configuration properties or references as defined / required by that type. An example for the above list of content store IDs could be
```
# content store with ID 'mySiteRoutingStore' is using the 'siteRoutingStore' type
# see https://github.com/Acosix/alfresco-simple-content-stores/wiki/Site-Routing-Store for details
simpleContentStores.customStore.mySiteRoutingStore.type=siteRoutingStore
# store all content for site-dashboard sites in 'mySiteFileStore'
simpleContentStores.customStore.mySiteRoutingStore.map.storeBySitePreset.ref.site-dashboard=mySiteFileStore
simpleContentStores.customStore.mySiteRoutingStore.ref.fallbackStore=defaultTenantFileContentStore
simpleContentStores.customStore.mySiteRoutingStore.value.moveStoresOnNodeMoveOrCopy=true

# content store with ID 'mySiteFileStore' is using the 'siteRoutingFileStore' type
# see https://github.com/Acosix/alfresco-simple-content-stores/wiki/Site-Routing-File-Store for details
simpleContentStores.customStore.mySiteFileStore.type=siteRoutingFileStore
# use custom protocol for content URL to distinguish from the default file store
simpleContentStores.customStore.mySiteFileStore.value.protocol=site-store
# store content in a custom location
simpleContentStores.customStore.mySiteFileStore.value.rootDirectory=${dir.root}/contentstore.site
# create a top-level sub-directory to distinguish between content of different sites
simpleContentStores.customStore.mySiteFileStore.value.useSiteFolderInGenericDirectories=true

# defaultTenantFileContentStore is already configured out-of-the-box by this addon
```

The wiki pages for the individual content store types specify all the supported configuration properties for the individual types. This addon uses a set of naming conventions for determining the full name of a configuration property. The following name patterns are in use:
* simple values: _simpleContentStores.customStores.**&lt;storeId&gt;**.value.**&lt;propertyName&gt;**=**&lt;value&gt;**_
* bean references: _simpleContentStores.customStores.**&lt;storeId&gt;**.ref.**&lt;propertyName&gt;**=**&lt;springBeanId&gt;**_
* map of values: _simpleContentStores.customStores.**&lt;storeId&gt;**.map.**&lt;propertyName&gt;**.value.**&lt;mapKey&gt;**=**&lt;value&gt;**_
* map of bean references: _simpleContentStores.customStores.**&lt;storeId&gt;**.map.**&lt;propertyName&gt;**.ref.**&lt;mapKey&gt;**=**&lt;springBeanId&gt;**_

**Note**: the Spring bean ID for custom stores is the same as the content store ID defined via _simpleContentStores.customStores_.

### Configuring the Root Store

By default the Alfresco ContentService will use the default file-based store for storing any content. If custom stores have been configured, this has to be changed to use one of the custom stores as the actual entry point into the configured custom ContentStore setup. Only one content store can be defined as the root store, and any other custom content stores need to be set up as delegates of this store (via its type-specific configuration options) or they will not be used at all.

The root store can be configured by specifying
```
simpleContentStores.rootStore=mySiteRoutingStore
```
where the value must refer to a content store ID defined in the _customStores_ list. The default value of this addon is _defaultTenantFileContentStore_.