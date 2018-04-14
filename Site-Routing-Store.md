# Purpose
This store can be used as a facade to route content to different stores based on the short name or preset of the site a specific node is contained in. This can be used to keep the content storage completely separate between sites and additionally implement complex storage solutions for sites by combining this store with others.

# Relation with other stores

TODO

# Supported configuration properties

This store can be selected by using the store type **_siteRoutingStore_**.

| name | type | description | default | optional |
| :---| :--- | :--- | :--- | :--- |
| storeBySite | map(ref) | backing content stores keyed by the site short name that select them - either storeBySite or storeBySitePreset must be provided |  | yes |
| storeBySitePreset | map(ref) | backing content stores keyed by the site preset that select them - either storeBySite or storeBySitePreset must be provided |  | yes |
| fallbackStore | ref | default backing store to use when either no value exists for the property selector or the value is not mapped by storeBySelectorPropertyValue |  | no |
| routeContentPropertyNames | list(value) | list of content property QNames (prefixed or full) for which the store should route content; if set only content for the specified properties will be routed based on the selector property, all other content will be directed to the fallbackStore |  | yes |
| moveStoresOnNodeMoveOrCopy | value | true/false if contents should be moved to a (potentially) different directory when a content node is moved/copied between or in/out of sites | | yes |
| moveStoresOnNodeMoveOrCopyOverridePropertyName | value | prefixed or full QName of a single-valued d:boolean property on nodes that can override moveStoresOnNodeMoveOrCopy |  | yes |

# Configuration example

```text
# enable the addon
simpleContentStores.enabled=true

# define the names of stores to configure
# (multiple stores can be listed in comma-separated fashion)
simpleContentStores.customStores=collaborationSiteFileStore,managementSiteFileStore,siteRoutingStore,defaultTenantFileContentStore
# use the store as the global standard (instead of defaultTenantFileContentStore)
simpleContentStores.rootStore=siteRoutingStore

# define siteRoutingStore as a routing store
simpleContentStores.customStore.siteRoutingStore.type=siteRoutingStore
# store all non-routed content into the default file content store
simpleContentStores.customStore.siteRoutingStore.ref.fallbackStore=defaultTenantFileContentStore
simpleContentStores.customStore.siteRoutingStore.map.storeBySitePreset.ref.site-dashboard=collaborationSiteFileStore
simpleContentStores.customStore.siteRoutingStore.map.storeBySite.ref.management=managementSiteFileStore

simpleContentStores.customStore.collaborationSiteFileStore.type=standardFileStore
simpleContentStores.customStore.collaborationSiteFileStore.value.rootDirectory=/mnt/alfresco/alf_data/collaboration-sites-contentstore

simpleContentStores.customStore.managementSiteFileStore.type=standardFileStore
simpleContentStores.customStore.managementSiteFileStore.value.rootDirectory=/mnt/alfresco/alf_data/management-site-contentstore
```
