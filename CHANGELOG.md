# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Require `apple-cf` 0.12 and `doom-fish-utils` 0.5.
- Require Rust 1.83. `doom-fish-utils` 0.5 takes mutable references in `const` functions, which Rust 1.82 rejects.

### Fixed

- The build script no longer adds the `usr/lib/swift/macosx` directory of the Xcode toolchain as an rpath. That directory does not contain the Swift runtime libraries. The build script still searches it for the static Swift compatibility libraries ([doom-fish/screencapturekit-rs#171](https://github.com/doom-fish/screencapturekit-rs/issues/171)).
- The README tells how to build an `x86_64` binary for macOS 12.0. With the default `x86_64` target, macOS 10.12, the binary loads the Swift runtime through `@rpath` and stops at launch ([doom-fish/screencapturekit-rs#171](https://github.com/doom-fish/screencapturekit-rs/issues/171)).

## [0.12.5] - 2026-11-02

### Added

- Make `read_metadata_from_source` public. It reads the `ImageMetadata` of an `ImageSource` that you already have, for example from `ImageSource::from_bytes` (#1).

## [0.12.4] - 2026-10-26

### Changed

- Select all PNG filters and disable interlace for straight pixel buffers.
- Omit ancillary PNG metadata except colour and transparency information.

## [0.12.3] - 2026-10-26

### Added

- Add straight RGBA8 decode that preserves encoded colour samples and transparent colour values.
- Add RGB8 and straight RGBA8 encode without a premultiplication step.
- Add a pixel-buffer probe for lossless PNG output.

## [0.12.2] - 2026-10-26

### Fixed

- Build the Swift bridge with the default SwiftPM build engine and use its reported product directory.
- Export the C entry points from the Swift static library.

## [0.12.1] - 2026-10-23

### Fixed

- The Swift bridge now supports macOS 12.0. The HEIF dictionary query returns `None` before macOS 13.0.

## [0.12.0] - 2026-09-24

### Security

- Full decodes had no size limit, so a small file declaring huge dimensions exhausted memory: a 2.4 MB PNG that claims 40000x40000 pixels made `decode_image_at_index` allocate 6.4 GB and copy it again. `ImageSource`, `create_thumbnail`, `ImageDestination::add_image_from_source` and the animation helpers now enforce `DecodeLimits` (default 16384 pixels per side and 256 MiB of BGRA output). Declared dimensions are checked before decoding and the created image before allocating; violations return `ImageError::LimitExceeded`. Thumbnail sizes, including `0` (full size), are capped to the limits.

### Fixed

- `animate_image` and `animate_image_from_bytes` spun the main run loop with no timeout and hung when ImageIO delivered fewer frames than the metadata implied (a single-frame GIF with an infinite loop count gets one callback). They now finish when ImageIO releases the animation, time out with `ImageError::Timeout`, never call back into Rust after returning or re-entrantly, and keep their wait state behind a lock.
- The auxiliary-data bridge cast `kCGImageAuxiliaryDataInfoMetadata` with an unchecked `as! CGImageMetadata`; it now checks the Core Foundation type ID.
- `COVERAGE_AUDIT_V2.md` listed wrapper names that do not exist, including safe data-provider and data-consumer wrappers; it now lists the real safe wrapper of every ImageIO function, and `COVERAGE.md` / `COVERAGE_AUDIT.md` mark the seven functions that are only reachable through `raw-ffi`.

### Changed

- **BREAKING:** `animate_image` and `animate_image_from_bytes` take an `AnimationOptions` argument (timeout, default 60 s, and decode limits).
- **BREAKING:** `ImageError` has new `LimitExceeded` and `Timeout` variants.
- **BREAKING:** decodes, thumbnails and `add_image_from_source` over the default limits now fail; raise them with `ImageSource::set_decode_limits`.
- Requires `apple-cf` `>=0.11, <0.12`, `doom-fish-utils` `>=0.4.1, <0.5` and Rust 1.82.

### Added

- `DecodeLimits`, `ImageSource::decode_limits` and `ImageSource::set_decode_limits`.
- `ImageSourceOptions` (`kCGImageSourceTypeIdentifierHint` and `kCGImageSourceShouldCache`) with `ImageSource::from_path_with_options`, `from_bytes_with_options` and `incremental_with_options`.
- `DataProvider`, `ImageSource::from_data_provider` and `ImageSource::update_data_provider` (`CGImageSourceCreateWithDataProvider`, `CGImageSourceUpdateDataProvider`).
- `ImageDestination::to_writer`, which streams encoded output to a `Write` value through `CGImageDestinationCreateWithDataConsumer`.
- `AnimationOptions`.

## [0.11.0] - 2026-09-07

### Migration notes (breaking)

- Handle the new `Result` values returned by `MutableMetadata::into_metadata`
  and `ImageDestination::set_properties`.

### Changed

- Raised in-family requirements to `apple-cf >=0.10, <0.11` and
  `doom-fish-utils >=0.4, <0.5`.

### Fixed

- Made `MutableMetadata::clone` a native deep copy and made `into_metadata` produce an independent frozen tree, preventing safe writable aliases during metadata enumeration. `into_metadata` now returns `Result`.
- Treated `CGImageDestinationCopyImageSource` as terminal, removed the extra finalize from the high-level copy helper, and reject later destination mutations consistently. `ImageDestination::set_properties` now returns `Result`.
- Retained and round-tripped the actual auxiliary `CGColorSpace` instead of replacing its presence with Device RGB.
- Added shared checked BGRA width, height, stride, byte-length, and Swift `Int` validation to both destination image-add paths, with matching overflow checks in the Swift bridge.
- Corrected the DNG profile key to `DNGProfileName` and used native DNG constants in the Swift property accessors.
- Replaced substring-based DNG codec discovery with exact canonical matching plus `UTType` conformance.
- Restored `CGAnimateImageAtURLWithBlock` / `CGAnimateImageDataWithBlock` timed playback, including native loop timing, main-queue callbacks, explicit main-thread enforcement, synchronous cancellation/termination, retained callback lifetime, and panic containment.
- Preserved `ProRawBuilder` setter failures so `build` reports invalid profile names and camera models.

## [0.10.0] - 2026-09-01

### Fixed

- Fixed BGRA buffers being read and written as RGBA. `decodeCGImageToBGRA`, `makeCGImage(fromBGRA:)`, and `cg_image_to_bgra` all declared `premultipliedLast | byteOrder32Big`, which is RGBA in memory, so every `DecodedImage.bgra` had its red and blue channels swapped. They now declare `premultipliedFirst | byteOrder32Little`, the packing Core Video calls `32BGRA`. Encode and decode were mutually consistent, so round-trips through this crate hid the swap; it only showed up against real BGRA sources such as `ScreenCaptureKit`.

## [0.9.1] - 2026-05-20

- Added in-`src/` unit tests across `color_sync`, `error`, `image`, `metadata`, `source`, and `thumbnail` (Tier 2 quality polish), providing fast `cargo test --lib` fail-fast signal alongside the existing integration tests under `tests/`.

## [0.9.0] - 2026-05-20

### Added

- Added feature-gated `async_api::IncrementalImageDecoder`, an executor-agnostic incremental decode helper that snapshots `CGImageSource` status and progressive thumbnail availability after each `CGImageSourceUpdateData` call.
- Added `examples/11_async_incremental_decoder.rs` and `tests/async_api_tests.rs` covering the new incremental async surface with `pollster::block_on`.

### Changed

- Documented the new `async` cargo feature and its verification flow in the README.

## [0.8.3] - 2026-05-20

- Widen `doom-fish-utils` dependency bound to `<0.4` so the 0.3.x SPSC-ring release resolves cleanly. No source changes.

## [0.8.2] - 2026-05-18

### Changed

- Added one-line rustdoc coverage across the public safe surface, documenting the exported ImageIO wrappers and helpers.

## [0.8.1] - 2026-05-18

### Changed

- chore: re-export OS primitives (OSStatus) from apple-cf

## [0.8.0] - 2026-05-18

### Changed

- Re-exported `CFRange`, `CGContextRef`, and `CGColorSpaceRef` from `apple_cf::raw`, removing the remaining crate-local duplicate CoreFoundation/CoreGraphics typedefs.
- Raised the `apple-cf` dependency to `>=0.9, <0.10` so raw ImageIO interop uses the shared `CGContextRef` definition from `apple-cf` 0.9.

## [0.7.0] - 2026-05-18

### Changed

- Re-exported CoreFoundation `CF*Ref` aliases in `imageio::ffi` from `apple_cf::raw`, removing the crate-local duplicate typedefs and aligning raw interop with `apple-cf`'s opaque-pointer types.

## [0.6.0] - 2026-05-18

### Changed

- Re-bump for `apple-cf` 0.8.0 nested `CGRect` — the re-exported `CGRect` type now has `{ origin, size }` nested fields instead of flat `{ x, y, width, height }`.

## [0.5.0] - 2026-05-18

### Changed

- Re-exported `CGPoint`, `CGRect`, and `CGSize` from `apple_cf::cg` in `src/ffi/mod.rs`, completing the CoreGraphics geometry migration and removing crate-local duplicate definitions.
- Updated internal CoreGraphics call sites to construct geometry via the shared `apple_cf::cg` APIs.

## [0.4.2] - 2025-05-17

### Fixed

- Added panic-safe wrappers to FFI callbacks (`animation_trampoline` and `metadata::enumerate::trampoline`) using `doom-fish-utils::panic_safe::catch_user_panic` to prevent unhandled panics from unwinding across the C ABI boundary.
- Fixed clippy `cast_possible_wrap` warning in destination tests by using `isize::try_from` instead of `as isize` cast.

## [0.4.1] - 2026-05-16

### Added

- Safe metadata coverage for `kCFErrorDomainCGImageMetadata` via `Metadata::error_domain()`.
- Recursive metadata tag traversal via `MetadataEnumerateOptions` and `Metadata::enumerate_tags_with_options()`.
- Raw `imageio::ffi` exports for `kCFErrorDomainCGImageMetadata` and `kCGImageMetadataEnumerateRecursively`.

### Changed

- The metadata example and metadata tests now exercise recursive tag enumeration.
- The raw-header coverage harness now matches nullability-annotated `CFStringRef` constants in `CGImageMetadata.h`.

## [0.4.0] - 2026-05-16

### Added

- A SwiftPM-backed `ImageIOBridge` build pipeline so the default crate path now
  follows the `screencapturekit-rs` bridge pattern for the C-only
  `ImageIO.framework`.
- Safe Rust modules for the requested logical areas:
  - Source
  - Destination
  - Properties
  - Metadata
  - AuxiliaryData
  - ColorSync
  - AnimatedPNG
  - HEIF
  - ProRAW
  - Thumbnail
- Ten numbered examples, one per logical area:
  - `01_source_overview`
  - `02_destination_roundtrip`
  - `03_properties_view`
  - `04_metadata_roundtrip`
  - `05_auxiliary_data`
  - `06_color_sync`
  - `07_animated_png`
  - `08_heif`
  - `09_proraw`
  - `10_thumbnail`
- Area-based smoke tests plus raw-header coverage validation behind the new
  `raw-ffi` feature.
- `COVERAGE.md`, documenting the audited `ImageIO` SDK rows from the active
  macOS SDK.

### Changed

- The full raw C surface is now explicitly gated behind the `raw-ffi` cargo
  feature while the default build goes through the Swift bridge.
- README now documents the bridge architecture, safe API split, numbered
  examples, and verification workflow.
- The header-driven coverage harness now checks `CGAnimateImage*` symbols in
  addition to the source, destination, metadata, and property families.

### Fixed

- Corrected ownership in mutable properties / metadata constructors so bridged
  handles are not released prematurely before later mutation or animation use.
- Cleaned up the new safe surface for `clippy --all-targets --all-features`.

## [0.3.0] - 2026-05-16

### Added

- Full audited raw `ImageIO.framework` header coverage for:
  - `CGImageSource.h`
  - `CGImageDestination.h`
  - `CGImageAnimation.h`
  - `CGImageMetadata.h`
  - `CGImageProperties.h`
- 748 exported `CFStringRef` constants in `imageio::ffi`, including the full
  `kCGImageProperty*` family.
- Raw declarations for all public `CGImageSource*`, `CGImageDestination*`,
  `CGAnimateImage*`, and `CGImageMetadata*` functions plus ImageIO enums.
- Safe `ImageSource` wrapper for file-backed, data-backed, and incremental
  sources with status inspection and frame decode.
- Safe `Metadata`, `MutableMetadata`, and `MetadataTag` wrappers for XMP
  round-tripping, namespace registration, path-based tag lookup, mutation, and
  block-based enumeration.
- Safe `animate_image` / `animate_image_from_bytes` helpers for
  `CGImageAnimation` that pump the main run loop until the callback stops
  playback.
- Safe `copy_image_source` helper for metadata-preserving source copies without
  forcing a full decode.
- New smoke examples:
  - `03_incremental_source`
  - `04_metadata`
  - `05_animation`
  - `06_copy_image_source`
- Generated animated GIF fixture at `examples/assets/animated.gif`.
- Header-driven API coverage tests for functions, constants, and enums across
  the full audited SDK surface.

### Changed

- README now documents the full audited surface, safe wrapper layers, and the
  expanded smoke example set.
- Existing examples now write into repo-local `target/example-output` instead of
  `/tmp`.
- Package metadata now includes `examples/**/*` and `tests/**/*` in published
  crates.

## [0.2.0] - 2026-05-16

### Added

- Add in-memory image encoding and decoding without intermediate files.

## [0.1.0] - Initial release

### Added

- `read_metadata(path)` -> `ImageMetadata { width, height, frame_count,
  has_alpha, source_format }`. Header-only read, no pixel decode.
- `decode_bgra(path)` -> `DecodedImage { width, height, bgra }`. Tightly
  packed premultiplied-alpha BGRA bytes. Drives ImageIO + a
  `CGBitmapContext` for guaranteed RGBA output regardless of source format.
- `convert_format(input, output, ImageFormat)` — round-trips through
  `CGImageSource` + `CGImageDestination`. Supports PNG, JPEG, HEIC,
  TIFF, GIF, BMP via the matching UTI strings.
- `ImageError` enum: `InvalidPath`, `OpenSourceFailed`, `NoImagesInSource`,
  `DecodeFailed`, `EncodeFailed`, `UnsupportedFormat`, `Unknown`.
- 2 examples (`01_read_image` + `02_convert_format`) using `sips` to
  synthesise a known-good source PNG.
- 2 API-coverage tests (`CGImageSource`, `CGImageDestination`) using the
  apple-cf / videotoolbox C-function-regex harness pattern.

### Why zero-Swift?

ImageIO is a pure C framework — `extern "C"` declarations link directly
against the system framework. No Swift bridge, no extra build.rs swift
build step, no Swift runtime rpath setup.
