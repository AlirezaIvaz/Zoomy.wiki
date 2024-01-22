To start using Zoomy, just register the View you want to be zoomable

<details>
<summary><b>Java</b></summary>

```java
Zoomy.Builder builder = new Zoomy.Builder(this).target(zoomableView);
builder.register();
```

</details>

<details open>
<summary><b>Kotlin</b></summary>

```kotlin
val builder = Zoomy.Builder(this).target(zoomableView)
builder.register()
```

</details>

Thats all. Now your views can be pinch-zoomed!

Views can be unregistered for Zoomy too:

<details>
<summary><b>Java</b></summary>

```java
Zoomy.unregister(zoomableView);
```

</details>

<details open>
<summary><b>Kotlin</b></summary>

```kotlin
Zoomy.unregister(zoomableView)
```

</details>
