This project does **NOT** use the Alfresco SDK and as such does not support any of the SDK-specific features. The decision not to use the SDK has been made deliberately to avoid being encumbered by its assumptions, internal hard-coding and potential compatibility issues with 3rd party plugins, which are bound to grow more numerous with the "uber-plugin" strategy in SDK 3.
Nevertheless this project aims to produce artifacts that will always be compatible with SDK-based dependency management and can thus be easily integrated in any project using the SDK.

## Dependencies / Environment

This project requires a JDK of version 8 or newer to build it. Any older Java version is no longer supported by Oracle and as such should typically no longer be used. This means that this addon can only be used in Alfresco **5.0 or higher** unless a custom build is performed against an older JDK.

## Goals

A normal build of the project can be triggered by invoking the Maven goal(s) _package_ or _install_ (latter if you need to reference the module in another local project). You may optionally include the _clean_ goal to guarantee a complete fresh build is performed regardless of previously cached build results.

```sh
mvn clean install
```

There currently is no setup yet to support a deployment build. This will be addressed shortly with configuration to deploy to Sonatype OSSRH (SNAPSHOT builds) and Maven Central (releases).