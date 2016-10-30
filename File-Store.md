# Purpose
This store is the equivalent of the default implementation of a file-based content store that comes with Alfresco out-of-the-box. Only minor adaptions have been made to make the content store work with the simplified alfresco-global configuration approach. The store allows storing of any content within a defined path of a file system accessible to the server process.

# Configuration example

```text
# enable the addon
simpleContentStores.enabled=true
# define the names of stores to configure (multiple stores can be listed in comma-separated fashion)
simpleContentStores.rootStore=myCustomFileStore

TBD
```

# Supported configuration properties

| name | type | description | default | optional |
| :---| :--- | :--- | :--- | :--- |
| protocol | value | the protocol to be used on content URLs | store | yes |
| rootDirectory | value | the path to the directory in which to store content |  | no |
| readOnly | value | true/false to mark the store as ready-only | false | yes |
| allowRandomAccess | value | true/false to mark the store as capable of providing random access to content files | false | yes |
| deleteEmptyDirs | value | true/false to allow store to delete empty directories | false | yes |
| fixedLimit | value | the fixed file size limit for content items stored in this store | | yes |
| contentLimitProvider | ref | the limit provider for content items stored in this store | | yes |