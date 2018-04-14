# Purpose
This store is the out-of-the-box implementation of a content store facade that allows caching of previously accessed content items from a backing store on a secondary, local content store. This is most useful in scenarios where access to a specific content store may be slow and caching of content can potentially improve the performance significantly.

# Relation with other stores

TODO

# Supported configuration properties

This store can be selected by using the store type **_standardCachingStore_**.

| name | type | description | default | optional |
| :---| :--- | :--- | :--- | :--- |
| cacheName | value | name of the in-memory (Hazelcast) cache to hold information about local cache structures |  | no |
| cacheRoot | value | the path to the directory storing locally cached content files |  | no
| backingStore | ref | the (remote) store which actually contains the content |  | no |
| cacheOnInbound | value | true/false to mark if new content shoulud be written to both the backing store and the local cache | false | yes |
| maxCacheTries | value | the limit for attempts to locally cache a content file during read | 2 | yes |
| quotaStrategy | ref | the cache quota strategy implementation - if this is set, any other quota-related properties wil be ignored | | yes |
| useStandardQuotaStrategy | value | true/false to mark if the standard quota strategy implementation should be used | false | yes |
| standardQuotaPanicThresholdPercent | value | percent of allowed max cache usage to consider the "panic" threshold and trigger immediate, asynchronous cache cleaning before writing new cache content | 90 | yes |
| standardQuotaCleanThresholdPercent | value | percent of allowed max cache usage to consider for triggering asynchronous cache cleaning after writing new cache content | 80 | yes |
| standardQuotaPanicThresholdPercent | value | percent of allowed max cache usage that is considered the target result of a cache cleaning process | 70 | yes |
| standardQuotaTargetUsagePercent | value | percent of allowed max cache usage to consider the "panic" threshold and trigger immediate, asynchronous cache cleaning before writing new cache content | 90 | yes |
| standardQuotaMaxUsageBytes | value | the allowed max cache usage in bytes - if this is exceeded, an aggressive cache cleaning is triggered | 0 | yes |
| standardQuotaMaxFileSizeMebiBytes | value | the max allowed size of an individual size in the cache in mebibytes - if this is exceeded, a content file will not be cached | 0 | yes |
| standardQuotaNormalCleanThresholdSeconds | value | the amount of time that should pass between two normal cache cleaning processes in seconds - aggresive cache cleaning processes will ignore this | 0 | yes |
| cleanerMinFileAgeMillis | value | the minimal file age in milliseconds before a cached content is considered for cleanup | 0 | yes |
| cleanerMaxDeleteWatchCount | value | the max amount of times a cached file will be considered/marked for deletion before it is actually deleted | 1 | yes |
| cleanerCronExpression | value | the CRON expression for the cleaner job for this store - if this is set it will be used to schedule the job and repeat settings will be ignored |  | yes |
| cleanerStartDelay | value | the amount of milliseconds to delay the start of the trigger relative to its initialization | 0 | yes |
| cleanerRepeatInterval | value | the interval between cleaner job runs in milliseconds | 30000 | yes |
| cleanerRepeatCount | value | the amount of times the cleaner job should run repeatedly | -1 ("indefinitely") | yes |

# Configuration example

```text
# enable the addon
simpleContentStores.enabled=true

# define the names of stores to configure
# (multiple stores can be listed in comma-separated fashion)
simpleContentStores.customStores=myCachingFileStore,mySlowFileStore,defaultTenantFileContentStore
# use the store as the global standard (instead of defaultTenantFileContentStore)
simpleContentStores.rootStore=myCachingFileStore

# define myCachingFileStore as a caching store
simpleContentStores.customStore.myCachingFileStore.type=standardCachingStore
simpleContentStores.customStore.myCachingFileStore.ref.backingStore=mySlowFileStore
simpleContentStores.customStore.myCachingFileStore.value.cacheRoot=/mnt/ssd/alfresco/alf_data/cacheStore
# when writing new content directly create a cache entry to avoid re-reading from slow drive
simpleContentStores.customStore.myCachingFileStore.value.cacheInbound=true
# keep cache below a certain amount of usage (<= 1 GiB)
simpleContentStores.customStore.myCachingFileStore.value.useStandardQuotaStrategy=true
simpleContentStores.customStore.myCachingFileStore.value.standardQuotaMaxUsageBytes=1073741824

simpleContentStores.customStore.mySlowFileStore.type=defaultTenantFileContentStore
# mandatory root directory path
simpleContentStores.customStore.mySlowFileStore.value.rootDirectory=/mnt/slowHdd/alfresco/alf_data/contentstore
simpleContentStores.customStore.mySlowFileStore.value.deleteEmptyDirs=true
```