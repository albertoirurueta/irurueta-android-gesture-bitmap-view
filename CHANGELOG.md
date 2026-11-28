# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.3.1] - 2026-11-28

### Changed

- Updated dependencies and build tooling: `irurueta-geometry` 1.6.2, Kotlin 2.4.21, Android Gradle Plugin 9.5.3,
  Gradle 9.9.3, Material 1.14.0, Compose BOM 2026.11.01 (sample app), Dokka 2.3.0, Robolectric 4.18.1, MockK 1.14.12,
  SonarQube plugin 7.6.0.18749 and Maven publish plugin 0.37.0.
- The library is now compiled against Android API 37.1 (`compileSdk`). `minSdk` (26) is unchanged.

## [1.3.0] - 2026-11-18

### Added

- Multi-resolution display of large images: images set through an `ImageSource` are decoded by regions, showing a
  preview first, cached levels within a memory budget and a full-resolution patch of the visible area, instead of
  holding the whole bitmap in memory. New API: `ImageSource`, `ImageSources` (`fromResource`, `fromAsset`, `fromFile`,
  `fromUri`, `fromBytes`), `RegionDecoderImageSource`, `BitmapImageSource`; and in `GestureBitmapView`: `imageSource`,
  `setImageSource`, `setImageResource`, `setImageUri`, `setImageFile`, `regionDecodingEnabled`,
  `hardwareBitmapsEnabled`, `cachedLevelsMemoryBudget`, `imageLoadListener` (`OnImageLoadListener`),
  `invalidateImage(region)`, `imageOverlayDrawer` (`ImageOverlayDrawer`), `mapViewToImage` and the XML attributes
  `regionDecodingEnabled`, `hardwareBitmapsEnabled` and `cachedLevelsMemoryBudget`. EXIF orientation is applied.
- Rotation fling: when a rotation gesture ends while still rotating, the bitmap keeps rotating, decelerating until it
  stops. The fling starts when the last finger is lifted (within 150 ms of the rotation ending); configurable with
  `rotationFlingEnabled` / `app:rotationFlingEnabled` (default `true`).
- Tension overscroll: when dragging past a scroll limit, movement is progressively slowed down and asymptotically
  approaches the scroll margin instead of following the finger 1:1 until a hard stop. Enabled by default and
  configurable with `scrollTensionEnabled` / `app:scrollTensionEnabled`. The amount of resistance can be adjusted with
  `scrollTension` / `app:scrollTension` (default `1.0`, linear; larger is stiffer, `0` disables it). Margins are the maximum overshoot. Fling,
  `smoothScrollBy` and the release bounce back are unchanged.

### Changed

- `app:src` on a raster resource (JPEG, PNG, WebP) is decoded by regions: the EXIF orientation is applied and the
  image size is the size in pixels of the file, which is only visible with `DisplayType.NONE` and
  `DisplayType.FIT_IF_BIGGER`. Set `regionDecodingEnabled` to `false` for the previous behaviour. `bitmap` returns
  `null` while an image source is set.
- Redraws caused by gestures and animations are requested with `invalidate()` instead of `postInvalidate()`, so that
  they are drawn without an additional frame of delay, and `onDraw` no longer allocates. Public setters keep using
  `postInvalidate()` and can still be called from any thread.
- Mipmaps are enabled on the bitmap set on the view, to make drawing at reduced sizes cheaper.
- Scroll limits are computed from the area where the bitmap is currently displayed instead of the one at the start of
  the gesture. While dragging, a bitmap left beyond its limits by a pinch or a rotation is no longer snapped to them
  in a single step; the excess is corrected by the release animation.
- Fling animation starts at the velocity of the finger (it previously started at twice that velocity), hence fling
  distance is now half of what it used to be.
- Returning to the minimum scale at the end of a gesture keeps the rotation instead of resetting it; double tap keeps
  resetting rotation and translation.
- Scale animations decelerate instead of accelerating. When a double tap returns to the minimum scale, rotation and
  translation are restored within the same animation instead of in a second one.
- No animation is started when a gesture ends with the bitmap already within its limits.
- `RotationGestureDetector` ignores fingers beyond the second one, and restarts tracking with the remaining fingers
  when a tracked finger is lifted. `ACTION_UP` now clears both tracked fingers.
- Sample app image moved to `drawable-nodpi` so that it is not scaled up by screen density.
- `setDrawable` and the `src` attribute no longer scale bitmap drawables up by screen density: the actual bitmap size
  is used. With `DisplayType.NONE` or `FIT_IF_BIGGER`, such images are now displayed at their pixel size instead of
  their density-scaled size.
- Builds now run on JDK 21, required by the SonarCloud scanner. The library is still compiled for JVM target 17.
- When a zoom animation that does not end at the minimum scale finishes (double tap, return from over-zoom), the
  bitmap is animated back within its scroll limits if needed.
- Updated dependencies: `irurueta-geometry` 1.5.0 to 1.6.1 and `irurueta-android-test-utils` 1.3.2 to 1.3.3.
- The view asks its parent not to intercept touch events once a second finger touches the screen, when scale,
  rotation or two-finger scroll is enabled.

### Fixed

- Very slow frames (around 100 ms on a Pixel 7a) when a large image was loaded from a density-scaled `drawable`
  folder, caused by the bitmap being scaled up by screen density.
- Bitmap not returning within its scroll limits when released after the first drag.
- Wrong coordinate used to decide whether the bitmap fits horizontally when limiting scroll.
- Scale and translation limits not being restored when a gesture is cancelled.
- Possible `IllegalArgumentException` and rotation jumps in `RotationGestureDetector` when the first finger is lifted
  before the second one or when more than two fingers are used.
- A plain tap no longer moves back within scroll limits a transformation that was set programmatically.
- Scroll and fling no longer change the transformation while no bitmap is set.
- Unnoticeable (sub-pixel) corrections no longer start an animation when a gesture ends.

## [1.2.7] - 2026-03-07

### Changed

- Build upgraded to Android Gradle Plugin 9.0.1, Gradle 9.4.0 and Kotlin 2.3.10.
- Updated dependencies: `irurueta-geometry` 1.5.0, Compose BOM 2026.02.01 and test/publishing tooling. No library
  source changes.

## [1.2.6] - 2025-12-28

### Changed

- Minimum supported SDK raised from 24 to 26.
- Updated dependencies: `irurueta-geometry` 1.4.0, Kotlin 2.3.0, Android Gradle Plugin 8.13.2, Compose BOM
  2025.12.01, Dokka 2.1.0 and test/publishing tooling.

## [1.2.5] - 2025-09-24

### Changed

- Updated dependencies: `irurueta-geometry` 1.3.2, Kotlin 2.2.20, Android Gradle Plugin 8.13.0, Material 1.13.0,
  Compose BOM 2025.09.00 and test tooling. No library source changes.

## [1.2.4] - 2025-07-29

### Changed

- Updated test-only dependency `irurueta-android-test-utils` to 1.3.0. No library source changes.

## [1.2.3] - 2025-07-27

### Removed

- Unused test launcher icons (`ic_launcher_test`, `ic_launcher_test_round`) are no longer packaged in the library's
  resources.

### Changed

- Internal test helpers replaced by the shared `irurueta-android-test-utils` test dependency; MockK updated to
  1.14.5.

## [1.2.2] - 2025-07-22

### Changed

- Test suite improvements only. No library source or dependency changes.

## [1.2.1] - 2025-07-20

### Changed

- Updated to Kotlin 2.2.0, Android Gradle Plugin 8.11.1, Gradle 8.14.3 and Compose BOM 2025.07.00.
- Maven Central publishing migrated to the Central Portal (vanniktech publish plugin 0.34.0).
- Minor source cleanups in the library manifest and `InvalidMatrixException`; no behavior change.

## [1.2.0] - 2025-07-03

### Added

- `GestureBitmapView.isAntialiasingEnabled` property to enable or disable bitmap antialiasing.

### Changed

- Further performance improvements: the display matrix is now updated on every rotation step instead of
  conditionally invalidating the view.
- Android Gradle Plugin updated to 8.11.0.

## [1.1.0] - 2025-06-29

### Changed

- Improved performance of touch event handling and animations.
- Updated to compile SDK 36 and Java/JVM target 17.
- Build migrated to Gradle Kotlin DSL with a version catalog; sample app rebuilt with Jetpack Compose.
- Overridden callbacks (`onDraw`, animator, scale and gesture listeners) updated to the non-null signatures of the
  current Android SDK.

## [1.0.1] - 2023-03-05

### Changed

- Updated to compile and target SDK 31 and Kotlin 1.7.21.
- Now depends on the released `irurueta-geometry` 1.1.0 instead of a snapshot.
- Improved test coverage and README documentation (including a demo video). No library source changes.

## [1.0.0] - 2021-10-07

### Added

- Initial release of `GestureBitmapView`, an Android view that displays a bitmap or drawable and supports
  pinch-to-zoom, scrolling (one- or two-finger), rotation and double-tap zoom, each individually toggleable.
- Configurable display types, minimum/maximum scale, scale jump factor, and scale/scroll margins.
- Animated scale, scroll, and rotate-and-translate transitions with configurable duration.
- Listeners for reaching bounds (top/bottom/left/right), minimum/maximum scale, animation completion and double tap.
- Access to transformation parameters and matrices through `MetricTransformationParameters`, with
  `InvalidMatrixException` for non-metric matrices.
- `RotationGestureDetector` for two-finger rotation gestures.

[Unreleased]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/compare/1.3.1...HEAD
[1.3.1]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/compare/1.3.0...1.3.1
[1.3.0]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/compare/1.2.7...1.3.0
[1.2.7]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/compare/1.2.6...1.2.7
[1.2.6]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/compare/1.2.5...1.2.6
[1.2.5]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/compare/1.2.4...1.2.5
[1.2.4]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/compare/1.2.3...1.2.4
[1.2.3]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/compare/1.2.2...1.2.3
[1.2.2]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/compare/1.2.1...1.2.2
[1.2.1]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/compare/1.2.0...1.2.1
[1.2.0]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/compare/1.1.0...1.2.0
[1.1.0]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/compare/1.0.1...1.1.0
[1.0.1]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/compare/1.0.0...1.0.1
[1.0.0]: https://github.com/albertoirurueta/irurueta-android-gesture-bitmap-view/releases/tag/1.0.0
