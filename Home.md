## How to resolve a dependency published to Maven Local

You may have to modify `settings.gradle` and add: 

```
dependencyResolutionManagement {
    repositories {
        mavenCentral()
        mavenLocal {
            mavenContent {
                snapshotsOnly()
            }
        }
    }
}
```


and in the base script of the module e.g. `buildSrc/src/main/groovy/io.micronaut.build.internal.aws-base.gradle`

```groovy
repositories {
    mavenCentral()
    mavenLocal() {
        mavenContent {
            snapshotsOnly()
        }
    }
}
```