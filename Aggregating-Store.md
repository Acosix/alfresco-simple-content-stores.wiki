# Purpose
This store is the out-of-the-box implementation of a content store facade that allows serving content stored in multiple backing stores. This in effect aggregates multiple storage locations for read access. New content is always only writted to a single backing store. As a result stores of this type are best used when parts of the content in the content store was moved to a different device / partition / storage location (i.e. to reduce fill ratio) but still needs to be made available without any requirements for more elaborate routing features as provided by some other stores.

# Relation with other stores

TODO

# Supported configuration properties

This store can be selected by using the store type **_aggregatingStore_**.

| name | type | description | default | optional |
| :---| :--- | :--- | :--- | :--- |
| primaryStore | ref | the (physical) store that content is both written to and read from |  | no |
| secondaryStores | list(ref) | the (physical) stores that content is read from |  | no |

# Configuration example

```text
# enable the addon
simpleContentStores.enabled=true

# define the names of stores to configure
# (multiple stores can be listed in comma-separated fashion)
simpleContentStores.customStores=nas1FileStore,nas2FileStore,myAggregatingStore
# use the store as the global standard (instead of default fileContentStore)
simpleContentStores.rootStore=myAggregatingStore

# define myAggregatingStore as an aggregating store
simpleContentStores.customStore.myAggregatingStore.type=aggregatingStore
# store all new content into the default file content store
simpleContentStores.customStore.myAggregatingStore.ref.primaryStore=fileContentStore
# allow read access to content from other (NAS) locations
simpleContentStores.customStore.myAggregatingStore.list.ref.secondaryStores=nas1FileStore,nas2FileStore

simpleContentStores.customStore.nas1FileStore.type=standardFileStore
simpleContentStores.customStore.nas1FileStore.value.rootDirectory=/mnt/nas1/alfresco/alf_data/contentstore
simpleContentStores.customStore.nas1FileStore.value.readOnly=true

simpleContentStores.customStore.nas2FileStore.type=standardFileStore
simpleContentStores.customStore.nas2FileStore.value.rootDirectory=/mnt/nas2/alfresco/alf_data/contentstore
simpleContentStores.customStore.nas2FileStore.value.readOnly=true
```
