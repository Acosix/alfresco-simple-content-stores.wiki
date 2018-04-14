# Purpose
This store can be used as a facade to route content to different stores based on the tenant in which the content is being managed. This can be used to keep the content storage separate between tenants without having to set the physical storage path as a persistent property in the database when creating the tenant. Additionally this store can be combined with other stores to implement complex storage solutions for tenants.

# Relation with other stores

TODO

# Supported configuration properties

This store can be selected by using the store type **_tenantRoutingStore_**.

| name | type | description | default | optional |
| :---| :--- | :--- | :--- | :--- |
| storeByTenant | map(ref) | backing content stores keyed by the tenant domains that select them |  | no |
| fallbackStore | ref | default backing store to use when either no value exists for the property selector or the value is not mapped by storeBySelectorPropertyValue |  | no |
| routeContentPropertyNames | list(value) | list of content property QNames (prefixed or full) for which the store should route content; if set only content for the specified properties will be routed based on the selector property, all other content will be directed to the fallbackStore |  | yes |

# Configuration example

```text
# enable the addon
simpleContentStores.enabled=true

# define the names of stores to configure
# (multiple stores can be listed in comma-separated fashion)
simpleContentStores.customStores=tenant1FileStore,tenant2FileStore,tenantRoutingStore,defaultTenantFileContentStore
# use the store as the global standard (instead of defaultTenantFileContentStore)
simpleContentStores.rootStore=tenantRoutingStore

# define tenantRoutingStore as a routing store
simpleContentStores.customStore.tenantRoutingStore.type=tenantRoutingStore
# store all non-routed content into the default file content store
simpleContentStores.customStore.tenantRoutingStore.ref.fallbackStore=defaultTenantFileContentStore
simpleContentStores.customStore.tenantRoutingStore.map.storeByTenant.ref.tenant1=tenant1FileStore
simpleContentStores.customStore.tenantRoutingStore.map.storeByTenant.ref.tenant2=tenant2FileStore

simpleContentStores.customStore.tenant1FileStore.type=standardFileStore
simpleContentStores.customStore.tenant1FileStore.value.rootDirectory=/mnt/alfresco/alf_data/tenant1-contentstore

simpleContentStores.customStore.tenant2FileStore.type=standardFileStore
simpleContentStores.customStore.tenant2FileStore.value.rootDirectory=/mnt/alfresco/alf_data/tenant2-contentstore
```
