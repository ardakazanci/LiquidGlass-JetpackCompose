# Liquid Glass Effect for Jetpack Compose

<p>
  <a href="https://kotlinlang.org"><img src="https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&amp;logoColor=white" alt="Kotlin"></a>
  <a href="https://developer.android.com/compose"><img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?logo=jetpackcompose&amp;logoColor=white" alt="Jetpack Compose"></a>
  <img src="https://img.shields.io/badge/min_SDK-24-3DDC84?logo=android&amp;logoColor=white" alt="Minimum SDK 24">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/ardakazanci/LiquidGlass-JetpackCompose?color=blue" alt="License"></a>
  <a href="https://github.com/sponsors/ardakazanci"><img src="https://img.shields.io/badge/Sponsor-EA4AAA?logo=githubsponsors&amp;logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://buymeacoffee.com/ardakazanci"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-Support-FFDD00?logo=buymeacoffee&amp;logoColor=000000" alt="Support on Buy Me a Coffee"></a>
</p>

A `liquidGlass` modifier that draws a glass lens over an image with an AGSL shader. The lens follows your finger, and a tap makes it pulse.

<img src="docs/preview.webp" width="280" alt="A glass lens moving over an image as it is dragged">

## How it works

- `RuntimeShader` runs [`liquid_glass.agsl`](app/src/main/res/raw/liquid_glass.agsl), which refracts the image around the touch point.
- `Modifier.drawWithCache` passes the size, touch position and zoom to the shader.
- `Animatable` shrinks the lens on tap and springs it back.

## Usage

```kotlin
Box(
    Modifier
        .fillMaxSize()
        .liquidGlass(
            shaderRes = R.raw.liquid_glass,
            bitmap = ImageBitmap.imageResource(R.drawable.img4),
            sizeM = 0.6f,
        )
)
```

`sizeM` sets the lens size from 0 to 1, and `pointerEnabled = false` keeps the lens in the center.

The effect needs Android 13 (API 33). On older versions the modifier draws the content without the glass.

There's a longer write-up in the [LinkedIn post](https://www.linkedin.com/posts/ardakazanci_jetpackcompose-androiddevelopment-androidprogramming-activity-7374464292516945920-jHLU).

## Run it

Clone the repository, open it in Android Studio and run the `app` configuration on a device or emulator with Android 7.0 (API 24) or later.

To use the code in your own project, start from [`MainActivity.kt`](app/src/main/java/com/ardakazanci/liquidcard/MainActivity.kt).

## License

[MIT](LICENSE)
