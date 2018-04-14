# Purpose
This store can be used as a facade to other stores in order to transparently compress / decompress content stored in those backing stores. E.g. if this store is put in front of a [file store](File-Store), the contents on the file system will be compressed / decompressed without the file store even being aware of it. That way the feature of compression can be easily combined with any other store.

# Relation with other stores

TODO

# Supported configuration properties

This store can be selected by using the store type **_compressingFacadeStore_**.

| name | type | description | default | optional |
| :---| :--- | :--- | :--- | :--- |
| backingStore | ref | the (physical) store that stores the compressed content |  | no |
| compressionType | value | name of the compression method to use (any of bzip2, gz, pack200, xz, deflate) | gz | yes |
| mimetypesToCompress | list(value) | the list of mimetypes that should be compressed, supporting wildcard mimetypes in the form of "text/*" - if empty, all content will be compressed |  | yes |

**Note**: If mimetypesToCompress is set the mimetype of the content needs to be set on a content writer instance **_before_** the content is actually written (to the writter / stream / channel) or it will not be compressed. Additionally when a content reader instance is created / retrieved by _only_ using the content URL, the mimetype must be set on the reader **_before_** any content is read (from the writer / stream / channel) or it will not be decompressed.

# Configuration example

```text
# enable the addon
simpleContentStores.enabled=true

# define the names of stores to configure
# (multiple stores can be listed in comma-separated fashion)
simpleContentStores.customStores=myCompressingStore,defaultTenantFileContentStore
# use the store as the global standard (instead of defaultTenantFileContentStore)
simpleContentStores.rootStore=myCompressingStore

# define myCompressingStore as a compressing store
simpleContentStores.customStore.myCompressingStore.type=compressingFacadeStore
# store compressed content in the default fileContentStore ("facade" the defaultTenantFileContentStore)
simpleContentStores.customStore.myCompressingStore.ref.backingStore=defaultTenantFileContentStore
# only compress content we know is text-based
simpleContentStores.customStore.myCompressingStore.list.value.mimetypesToCompress=text/*,application/json,application/xhtml+xml,image/svg+xml,application/eps,application/x-javascript,application/atom+xml,application/rss+xml,message/rfc822
```
