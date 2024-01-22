# How to generate kdocs using Dokka 

### Step 1: Integrate Dokka

To generate documentation from your KDoc comments, you'll need to integrate Dokka into your project. Follow these steps:

#### First, add the Dokka plugin to your project-level build.gradle file:

  ```groovy
    buildscript {
        dependencies {
            classpath "org.jetbrains.dokka:dokka-gradle-plugin:<dokka_version>"
        }
    }
  ```
Replace <dokka_version> with the latest version of Dokka,

#### Apply Dokka Plugin:
 ```groovy
apply plugin: 'org.jetbrains.dokka'
 ```

#### Generate Documentation

```shell
./gradlew dokkaHtml // For HTML format
```


