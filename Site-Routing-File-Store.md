# Purpose
This store is an enhanced variant of the standard [file store](File-Store) that allows storing file-base content in potentially different locations based on the short name or preset of the site a specific node is contained in. It also supports moving of content between those locations when the node is copied or moved into a site with a different storage location.

# Relation with other stores

This type of store is always at the end of a potential chain of stores. Stores that facade or route between other stores can be put in front of it to add features to it that this type itself does not support.

# Supported configuration properties

This store can be selected by using the store type **_siteRoutingFileStore_**.

| name | type | description | default | optional |
| :---| :--- | :--- | :--- | :--- |
| protocol | value | the protocol to be used on content URLs | store | yes |
| rootDirectory | value | the path to the directory in which to store content outside of sites or when neither rootAbsolutePathsBySite nor rootAbsolutePathsBySitePreset contain an entry for the site of the content |  | no |
| rootAbsolutePathsBySite | map(value) | the path to the directories in which to store content inside specific sites |  | yes |
| protocolsBySite | map(value) | the protocols to be used on content URLs for content inside specific sites |  | yes |
| rootAbsolutePathsBySitePreset | map(value) | the path to the directories in which to store content inside sites of specific preset |  | yes |
| protocolsBySitePreset | map(value) | the protocols to be used on content URLs for content inside sites of specific presets |  | yes |
| readOnly | value | true/false to mark the store as ready-only | false | yes |
| allowRandomAccess | value | true/false to mark the store as capable of providing random access to content files | false | yes |
| deleteEmptyDirs | value | true/false to allow store to delete empty directories | false | yes |
| fixedLimit | value | the fixed file size limit for content items stored in this store | | yes
| contentLimitProvider | ref | the limit provider for content items stored in this store | | yes
| fixedLimitBySite | map(value) | the fixed file size limit for content items of a specific site stored in this store | | yes
| contentLimitProviderBySite | map(ref) | the limit provider for content items of a specific site stored in this store |  | yes |
| fixedLimitBySitePreset | map(value) | the fixed file size limit for content items in sites of a specific site preset stored in this store | | yes
| contentLimitProviderSitePreset | map(ref) | the limit provider for content items in sites of a specific site preset stored in this store |  | yes |
| useSiteFolderInGenericDirectories | value | true/false of the site name should be used to separate contents from different sites in either the rootDirectory or any entry of rootAbsolutePathsBySitePreset | false | yes |
| moveStoresOnNodeMoveOrCopy | value | true/false if contents should be moved to a (potentially) different directory when a content node is moved/copied between or in/out of sites | | yes |
| moveStoresOnNodeMoveOrCopyOverridePropertyName | value | prefixed or full QName of a single-valued d:boolean property on nodes that can override moveStoresOnNodeMoveOrCopy |  | yes |

# Configuration example

```text
# enable the addon
simpleContentStores.enabled=true

# define the names of stores to configure
# (multiple stores can be listed in comma-separated fashion)
simpleContentStores.customStores=siteFileContentStore
# use the store as the global standard (instead of defaultTenantFileContentStore)
simpleContentStores.rootStore=siteFileContentStore

# define siteFileContentStore as a site routing file store
simpleContentStores.customStore.siteFileContentStore.type=siteRoutingFileStore
# default root for all content not in sites or without special mapping
simpleContentStores.customStore.siteFileContentStore.value.rootDirectory=${dir.contentstore}
# root directory + protocol for site "My Site"
simpleContentStores.customStore.siteFileContentStore.map.rootAbsolutePathsBySite.value.my-site=${dir.root}/contentstore.site
simpleContentStores.customStore.siteFileContentStore.map.protocolsBySite.value.my-site=my-site-store
# root directory + protocol for all sites of preset "site-dashboard" (except those with specific site root)
simpleContentStores.customStore.siteFileContentStore.map.rootAbsolutePathsBySitePreset.value.site-dashboard=${dir.root}/contentstore.site-dashboard
simpleContentStores.customStore.siteFileContentStore.map.protocolsBySitePreset.value.site-dashboard=site-dashboard-store
# activate relocation on move / copy
simpleContentStores.customStore.siteFileContentStore.value.moveStoresOnNodeMoveOrCopy=true
simpleContentStores.customStore.siteFileContentStore.value.useSiteFolderInGenericDirectories=true
```
