# Configuration Guide for noBotSdk with Koin
This guide will walk you through configuring noBotSdk in your Android application using Koin, a pragmatic lightweight dependency injection framework for Kotlin. We'll focus on setting up Koin in your project and configuring MyInterceptor to work with `NoBotSdk`.

### Step 1: Add Koin Dependencies

Add the Koin Android dependencies to your app-level build.gradle file:

 ```gradle
// Koin for Android
implementation "io.insert-koin:koin-android:<koin_version>"

// Koin AndroidX Scope features
implementation "io.insert-koin:koin-androidx-scope:<koin_version>"

// Koin AndroidX ViewModel features
implementation "io.insert-koin:koin-androidx-viewmodel:<koin_version>"

// Koin AndroidX Fragment features
implementation "io.insert-koin:koin-androidx-fragment:<koin_version>"

   ```

Replace <koin_version> with the latest version of Koin.

### Step 2: Initialize Koin in Your Application

Initialize Koin in your application class by providing the modules where your dependencies are declared:

 ```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        startKoin {
            androidLogger(Level.ERROR) // Use Level.NONE for no logging
            androidContext(this@MyApp)
            modules(appModule)
        }
    }
}

```

### Step 3: Define Your Koin Module
Create a Koin module where you'll define how to provide instances of MyInterceptor and other dependencies:

```kotlin
    // Provide FingerprintGenerator and FingerprintSender
    single { FingerprintGenerator() }
    single { FingerprintSender() }


    // Provide MyInterceptor with dependencies
    single {
        MyInterceptor(
            context = androidContext(),
            fingerprintGenerator = get(),
            fingerprintSender = get()
        )
    }

    // Provide NoBotSdk with MyInterceptor
    single {
        NoBotSdk(interceptor = get<MyInterceptor>())
    }

```

### How to use MyInterceptor

```kotlin
class MyInterceptor(
    context: Context,
    fingerprintGenerator: FingerprintGenerator,
    fingerprintSender: FingerprintSender,
) : BotHeaderInterceptor(context, fingerprintGenerator, fingerprintSender) {
    override fun intercept(chain: RequestChain): Result<Unit> {
        // Ensure the logic in BotHeaderInterceptor is called
        val result = super.intercept(chain)
        if (result.isFailure) return result

        // Add your interception logic here
        // For example, logging, modifying the request, etc.
        return chain.proceed(chain.request)
    }
}
```

For additional guidance on using Koin or configuring other aspects of noBotSdk, refer to the [official Koin documentation](https://insert-koin.io/) and the documentation specific to noBotSdk.