# Setup Guide for noBotSdk

Welcome to the `noBotSdk` setup guide! This page will walk you through the process of integrating `noBotSdk` into your Android application. By the end of this guide, you'll have `noBotSdk` up and running in your project.

## Prerequisites

Before you begin, make sure you have:

- Android Studio installed on your machine.
- An Android project targeting API level 21 (Lollipop) or higher.

## Adding noBotSdk to Your Project

### Step 1: Configure Your Gradle Files

1. **Add the JitPack repository to your project-level `build.gradle` file**:

   To make `noBotSdk` available to your project, add the JitPack repository to your list of repositories:

   ```groovy
   allprojects {
       repositories {
           maven { url 'https://jitpack.io' }
           google()
           jcenter()
       }
   }
   ```
2. **Add the noBotSdk dependency**:

    Next, include `noBotSdk` as a dependency in your app-level `build.gradle` file:

    ```groovy
    dependencies {
        implementation 'com.github.riadhnet:noBotSdk:1.0.0'
    }
    ```

### Step 2: Sync Your Project

After adding the dependency, sync your project with Gradle files by clicking on "Sync Now" in the bar that appears in Android Studio.

## Initializing noBotSdk in Your Application

To use `noBotSdk`, you need to initialize it in your application. Here's how to do it:

1. **Create a `NoBotSdk` instance**:

    Ideally, `NoBotSdk` should be initialized once in your application's lifecycle. You can use a dependency injection library like Koin 

    ```kotlin
   // Provide NoBotSdk 
    single {
        NoBotSdk()
    }
   // Now you can use noBotSdk instance throughout your app
    ```


2. **Update the AndroidManifest.xml**:

    Ensure your custom `Application` class is declared in the `AndroidManifest.xml`:

    ```xml
    <application
        android:name=".MyApp"
        ...>
        ...
    </application>
    ```

  For more information how to implement koin in your app visit this link [KOIN](https://insert-koin.io/docs/quickstart/android/)

  # NoBotSdk doesn't limit you with any DI library , feel free to use any dagger2 , hilt ....

## Next Steps

Now that you have `noBotSdk` set up, explore the following resources to make the most of it in your app:

- [Configuration Options](wiki/Configuration)

For any questions or issues, refer to the [FAQ](wiki/FAQ) or [Troubleshooting](wiki/Troubleshooting) pages.
