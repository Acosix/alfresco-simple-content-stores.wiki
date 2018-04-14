# Purpose
This store can be used as a facade to route content to different stores based the value of a "selector property". Content may be moved between stores when the value of the property is updated.

# Relation with other stores

TODO

# Supported configuration properties

This store can be selected by using the store type **_selectorPropertyStore_**.

| name | type | description | default | optional |
| :---| :--- | :--- | :--- | :--- |
| selectorClassName | value | prefixed or full QName of type / aspect associated with the selector property (relevant for handling changes via policies) |  | no |
| selectorPropertyName | value | prefixed or full QName of the selector property |  | no |
| selectorValuesConstraintShortName | value | short name of a list-of-values constraint that should dynamically be registered using configured selector values as the "allowedValues" list (the content model for the selector property can reference this via a REGISTERED constraint) |  | yes |
| storeBySelectorPropertyValue | map(ref) | backing content stores keyed by the property values that select them |  | no |
| fallbackStore | ref | default backing store to use when either no value exists for the property selector or the value is not mapped by storeBySelectorPropertyValue |  | no |
| routeContentPropertyNames | list(value) | list of content property QNames (prefixed or full) for which the store should route content; if set only content for the specified properties will be routed based on the selector property, all other content will be directed to the fallbackStore |  | yes |
| moveStoresOnChange | value | true/false to mark if content should be moved between backing stores when the selector property value changes | false | yes |
| moveStoresOnChangeOptionPropertyName | value | prefixed or full QName of a single-valued d:boolean property on nodes that can override moveStoresOnChange |  | yes |

# Configuration example

```text
# enable the addon
simpleContentStores.enabled=true

# define the names of stores to configure
# (multiple stores can be listed in comma-separated fashion)
simpleContentStores.customStores=specialStoreFileStore,lessSpecialFileStore,propertyRoutingStore,defaultTenantFileContentStore
# use the store as the global standard (instead of defaultTenantFileContentStore)
simpleContentStores.rootStore=propertyRoutingStore

# define propertyRoutingStore as a property selector store
simpleContentStores.customStore.propertyRoutingStore.type=selectorPropertyStore
# store all non-routed content into the default file content store
simpleContentStores.customStore.propertyRoutingStore.ref.fallbackStore=defaultTenantFileContentStore
# route content based on value of property cm:storeName defined in aspect cm:storeSelector
simpleContentStores.customStore.propertyRoutingStore.value.selectorClassName=cm:storeSelector
simpleContentStores.customStore.propertyRoutingStore.value.selectorPropertyName=cm:storeName
simpleContentStores.customStore.propertyRoutingStore.map.storeBySelectorPropertyValue.ref.specialStore=specialStoreFileStore
simpleContentStores.customStore.propertyRoutingStore.map.storeBySelectorPropertyValue.ref.lessSpecialStore=lessSpecialStoreFileStore
simpleContentStores.customStore.propertyRoutingStore.value.moveStoresOnChange=true

simpleContentStores.customStore.specialStoreFi.type=standardFileStore
simpleContentStores.customStore.specialStoreFi.value.rootDirectory=/mnt/alfresco/alf_data/special-contentstore

simpleContentStores.customStore.lessSpecialStoreFileStore.type=standardFileStore
simpleContentStores.customStore.lessSpecialStoreFileStore.value.rootDirectory=/mnt/alfresco/alf_data/less-special-contentstore
```
