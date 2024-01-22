Zoomy allows a few customizations in its behavior:

## Global configuration

You can override configurations for all Zoomy registered views globally:

<details>
<summary><b>Java</b></summary>

```java
ZoomyConfig config = new ZoomyConfig();
config.setZoomAnimationEnabled(false); //Enables zoom out animation when view is released (true by default)
config.setImmersiveModeEnabled(false); //Enables entering in inmersive mode when zooming a view (false by default)          
Zoomy.setDefaultConfig(config); // Set new config as the default configuration across all Zoomy registered views
```

</details>

<details open>
<summary><b>Kotlin</b></summary>

```kotlin
val config = ZoomyConfig().apply { 
    isZoomAnimationEnabled = false //Enables zoom out animation when view is released (true by default)
    isImmersiveModeEnabled = false  //Enables entering in immersive mode when zooming a view (false by default)
}
setDefaultConfig(config) // Set new config as the default configuration across all Zoomy registered views
```

</details>

## Builder configuration

You can override configuration for each Zoomy registration using it's builder:

<details>
<summary><b>Java</b></summary>

```java
Zoomy.Builder builder = new Zoomy.Builder(this)
                .target(zoomableView)
                .enableImmersiveMode(false)
                .animateZooming(false);
```

</details>

<details open>
<summary><b>Kotlin</b></summary>

```kotlin
val builder = Zoomy.Builder(this)
    .target(zoomableView)
    .enableImmersiveMode(false)
    .animateZooming(false)
```

</details>

## Interpolator

You can change the interpolator used when animating ending zoom event.

<details>
<summary><b>Java</b></summary>

```java
Zoomy.Builder builder = new Zoomy.Builder(this)
                .target(zoomableView)
                .interpolator(new OvershootInterpolator());
```

</details>

<details open>
<summary><b>Kotlin</b></summary>

```kotlin
val builder = Zoomy.Builder(this)
    .target(zoomableView)
    .interpolator(OvershootInterpolator())
```

</details>

## Callbacks

You can add callbacks to listen for specific events. Because Zoomy works by attaching a `View.OnTouchListener` to the registered `View`,
`View.OnClickListener` can not be set along with Zoomy, so a `TapListener`, `LongPressListener` and `DoubleTapListener` are provided to ensure the `View` still can listen for gestures.

A `ZoomListener` is also provided if you are interested in zoom events.

<details>
<summary><b>Java</b></summary>

```java
Zoomy.Builder builder = new Zoomy.Builder(this)
                 .target(zoomableView)
                 .tapListener(new TapListener() {
                     @Override
                     public void onTap(View v) {
                         //View tapped, do stuff
                     }
                 })
                 .longPressListener(new LongPressListener() {
                     @Override
                     public void onLongPress(View v) {
                         //View long pressed, do stuff
                     }
                 }).doubleTapListener(new DoubleTapListener() {
                     @Override
                     public void onDoubleTap(View v) {
                         //View double tapped, do stuff
                     }
                 })
                 .zoomListener(new ZoomListener() {
                     @Override
                     public void onViewStartedZooming(View view) {
                         //View started zooming
                     }
                     @Override
                     public void onViewEndedZooming(View view) {
                         //View ended zooming
                     }
                 });
```

</details>

<details open>
<summary><b>Kotlin</b></summary>

```kotlin
val builder = Zoomy.Builder(this)
    .target(zoomableView)
    .tapListener(object : TapListener {
        override fun onTap(v: View?) {
            //View tapped, do stuff
        }
    })
    .longPressListener(object : LongPressListener {
        override fun onLongPress(v: View?) {
            //View long pressed, do stuff
        }
    }).doubleTapListener(object : DoubleTapListener {
        override fun onDoubleTap(v: View?) {
            //View double tapped, do stuff
        }
    })
    .zoomListener(object : ZoomListener {
        override fun onViewStartedZooming(view: View?) {
            //View started zooming
        }
        override fun onViewEndedZooming(view: View?) {
            //View ended zooming
        }
    })
```

</details>
