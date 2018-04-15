# Purpose
This store is the equivalent of the default implementation of a file-based content store that comes with Alfresco out-of-the-box. Only minor adaptions have been made to make the content store work with the simplified configuration approach. The store allows storing of any content within a defined path of a file system accessible to the server process and is not capable of handling multi-tenancy.

# Relation with other stores

This type of store is always at the end of a potential chain of stores. Stores that facade or route between other stores can be put in front of it to add features to it that this type itself does not support.

# Supported configuration properties

This store can be selected by using the store type **_standardFileStore_**.

| name | type | description | default | optional |
| :---| :--- | :--- | :--- | :--- |
| protocol | value | the protocol to be used on content URLs | store | yes |
| rootDirectory | value | the path to the directory in which to store content |  | no |
| readOnly | value | true/false to mark the store as ready-only | false | yes |
| allowRandomAccess | value | true/false to mark the store as capable of providing random access to content files | false | yes |
| deleteEmptyDirs | value | true/false to allow store to delete empty directories | false | yes |
| fixedLimit | value | the fixed file size limit for content items stored in this store | | yes |
| contentLimitProvider | ref | the limit provider for content items stored in this store | | yes |
| fileContentUrlProvider | ref | the provider for generation of content URLs of new items in this store (Alfresco 5.2+ only) | | yes |

# Configuration example

```text
# enable the addon
simpleContentStores.enabled=true

# define the names of stores to configure
# (multiple stores can be listed in comma-separated fashion)
simpleContentStores.customStores=myCustomFileStore
# use the store as the global standard (instead of defaultTenantFileContentStore)
simpleContentStores.rootStore=myCustomFileStore

# define myCustomFileStore as a file store
simpleContentStores.customStore.myCustomFileStore.type=standardFileStore
# mandatory root directory path
simpleContentStores.customStore.myCustomFileStore.value.rootDirectory=/srv/alfresco/alf_data/myContentStore
simpleContentStores.customStore.myCustomFileStore.value.deleteEmptyDirs=true
# limit content to 100 MiB per file
simpleContentStores.customStore.myCustomFileStore.value.fixedLimit=104857600
```
