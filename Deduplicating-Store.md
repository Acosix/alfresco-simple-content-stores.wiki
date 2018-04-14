# Purpose
This store can be used as a facade to other stores in order to transparently detect if a specific content file has already been stored in the backing store and reuse the existing content URL instead of storing the same content a second time.

# Relation with other stores

TODO

# Supported configuration properties

This store can be selected by using the store type **_deduplicatingFacadeStore_**.

| name | type | description | default | optional |
| :---| :--- | :--- | :--- | :--- |
| backingStore | ref | the (physical) store that stores the deduplicated content |  | no |
| handleContentPropertyNames | list(value) | list of content property QNames (prefixed or full) for which the store should deduplicate content; if set only content for the specified properties will be deduplicated, all other content will be passed through to to the backingStore |  | yes |
| digestAlgorithm | value | name of hash / message digest algorithm to be used for calculating content hash | SHA-512 | yes |
| digestAlgorithmProvider | value | name of provider for a specific message digest algorithm (if not built-in algorithm) |  | yes |
| pathSegments | value | how many path segments (in the content URL) should be used to structure content | 3 | yes |
| bytesPerPathSegment | value | how many bytes of the hash / message digest of a content should be used per path segment | 2 | yes |

# Configuration example

```text
# enable the addon
simpleContentStores.enabled=true

# define the names of stores to configure
# (multiple stores can be listed in comma-separated fashion)
simpleContentStores.customStores=myDedupStore,defaultTenantFileContentStore
# use the store as the global standard (instead of defaultTenantFileContentStore)
simpleContentStores.rootStore=myDedupStore

# define myDedupStoreas a deduplicating store
simpleContentStores.customStore.myDedupStore.type=deduplicatingFacadeStore
# store deduplicated content in the default fileContentStore ("facade" the defaultTenantFileContentStore)
simpleContentStores.customStore.myDedupStore.ref.backingStore=defaultTenantFileContentStore
# use the computationally simpler MD5 digest algorithm instead of the default SHA-512
simpleContentStores.customStore.myDedupStore.value.digestAlgorithm=MD5
```
