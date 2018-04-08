# Purpose
This store is a slightly enhanced implementation (compared to the out-of-the-box one) of a content store facade that allows serving content stored in multiple backing stores. This in effect aggregates multiple storage locations for read access. New content is always only written to a single backing store. As a result stores of this type are best used when parts of the content in the content store were moved to a different device / partition / storage location (i.e. to reduce fill ratio) but still need to be made available without any requirements for more elaborate routing features as provided by some other stores.

This type of store provides the following small enhancements over the out-of-the-box one:
* content deletion also processes content in secondary stores (configurable)
* removal of unnecessary code (read-only locking during retrieval of content reader)
* check of content URL support also checks secondary stores, avoiding situations were client code may opt to not call getReader for an existing content only because isContentUrlSupported incorrectly yielded false

# Relation with other stores

The backing stores for this type of store can be of any type provided by this addon or any other.

# Supported configuration properties

This store can be selected by using the store type **_aggregatingStore_**.

| name | type | description | default | optional |
| :---| :--- | :--- | :--- | :--- |
| primaryStore | ref | the (physical) store that content is both written to and read from |  | no |
| secondaryStores | list(ref) | the (physical) stores that content is read from |  | no |
| deleteContentFromSecondaryStores | boolean | should content deletion also attempt to delete from secondary stores | true | yes |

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
# do not delete content from secondary stores
simpleContentstores.customStore.myAggregatingStore.deleteContentFromSecondaryStores=false

simpleContentStores.customStore.nas1FileStore.type=standardFileStore
simpleContentStores.customStore.nas1FileStore.value.rootDirectory=/mnt/nas1/alfresco/alf_data/contentstore
# nas1FileStore is read-only, so regardless of deleteContentFromSecondaryStores content can never be deleted from it
simpleContentStores.customStore.nas1FileStore.value.readOnly=true

# nas2FileStore is not read-only, so content can be deleted provided deleteContentFromSecondaryStores is not set to false
simpleContentStores.customStore.nas2FileStore.type=standardFileStore
simpleContentStores.customStore.nas2FileStore.value.rootDirectory=/mnt/nas2/alfresco/alf_data/contentstore
```
