## 1. Adding the library repository

If you're using the old project structure, add **JitPack** in your root `build.gradle`
or `build.gradle.kts` file like this:

<details>
<summary><code>build.gradle</code></summary>

```groovy
allprojects {
    repositories {
        ...
        maven {
            url 'https://jitpack.io'
        }
    }
}
```

</details>

<details open>
<summary><code>build.gradle.kts</code></summary>

```kotlin
allprojects {
    repositories {
        ...
        maven("https://jitpack.io")
    }
}
```

</details>

Otherwise if you're using new project structure, add **JitPack** in your `settings.gradle`
or `settings.gradle.kts` like this:

<details>
<summary><code>settings.gradle</code></summary>

```groovy
dependencyResolutionManagement {
    ...
    repositories {
        ...
        maven {
            url 'https://jitpack.io'
        }
    }
}
```

</details>

<details open>
<summary><code>settings.gradle.kts</code></summary>

```kotlin
dependencyResolutionManagement {
    ...
    repositories {
        ...
        maven("https://jitpack.io")
    }
}
```

</details>

## 2. Adding the library dependency

[![JitPack](https://jitpack.io/v/ir.alirezaivaz/zoomy.svg)](https://jitpack.io/#ir.alirezaivaz/zoomy)

### Gradle Version Catalog

First add dependency in your project version catalog like this:

<details open>
<summary><code>libs.versions.toml</code></summary>

```toml
[version]
zoomy = "1.0.0" # You can find the latest version from releases page

[libraries]
zoomy = { group = "ir.alirezaivaz", name = "zoomy", version.ref = "zoomy" }
```

</details>

Then add the library dependency in your application module `build.gradle` or `build.gradle.kts` file like this:

<details>
<summary><code>build.gradle</code></summary>

```groovy
dependencies {
    ...
    implementation libs.zoomy
}
```

</details>

<details open>
<summary><code>build.gradle.kts</code></summary>

```kotlin
dependencies {
    ...
    implementation(libs.zoomy)
}
```

</details>

### Legacy

Just add the library dependency in your application module `build.gradle` or `build.gradle.kts` file like this:

<details>
<summary><code>build.gradle</code></summary>

```groovy
dependencies {
    ...
    def zoomy = "1.0.0" // You can find the latest version from releases page
    implementation "ir.alirezaivaz:zoomy:$zoomy"
}
```

</details>

<details open>
<summary><code>build.gradle.kts</code></summary>

```kotlin
dependencies {
    ...
    val zoomy = "1.0.0" // You can find the latest version from releases page
    implementation("ir.alirezaivaz:zoomy:$zoomy")
}
```

</details>
