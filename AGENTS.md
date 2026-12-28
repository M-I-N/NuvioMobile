# AGENTS.md

Working memory for coding agents in this repository. Read `CONTRIBUTING.md` before planning any change; its PR rules are enforced strictly.

## Project shape

- Kotlin Multiplatform + Compose Multiplatform app targeting Android and iOS (`iosArm64` and `iosSimulatorArm64` only). Product UI and logic live in `composeApp/src/commonMain`; platform behavior plugs in through `expect`/`actual`.
- Work targets `cmp-rewrite` (default branch). `origin/main` is the discontinued legacy app.
- Android app code (`MainActivity`, manifest, resources) lives in `composeApp/src/androidMain`. `androidApp` is only a packaging shell (flavor manifests, signing, app icons, baseline profile, instrumentation host).
- On iOS, SwiftUI owns the tab bar and `NavigationStack` (`iosApp/iosApp/ContentView.swift`); each screen's content is a Compose view controller. Route identity/state is shared in Kotlin, but native chrome behavior is decided in Swift from route type/properties.
- iOS playback is MPV/libmpv in `iosApp/iosApp/Player/MPVPlayerBridge.swift`, implementing the Kotlin `NuvioPlayerBridge` interface. Shared player UI/state is in `features/player`; PiP, Now Playing, `AVAudioSession`, orientation/SystemUI, and audio-sync native decoding are Swift.
- There is no DI framework or ViewModel layer. Feature state lives in Kotlin `object` repositories holding `StateFlow` state; screens collect it. Follow existing feature patterns instead of introducing new architecture.

## Commands

Toolchain used by CI: JDK 17, Gradle wrapper 9.4.1, AGP 9.2, Kotlin 2.4.10, Compose Multiplatform 1.13.0. iOS requires full Xcode (select it with `xcode-select`), not just Command Line Tools.

```bash
# Android debug build
./gradlew :androidApp:assembleFullDebug

# Exact CI Android invocation (also works for Play Store variant; see distributions below)
./gradlew :androidApp:assembleFullDebug -Pnuvio.android.distribution=full -Pnuvio.ios.distribution=appstore --stacktrace

# Run on Android / iOS (Android: e=emulator, p=physical; iOS: s=simulator, p=physical)
./scripts/run-mobile.sh android e full
./scripts/run-mobile.sh ios s full        # needs a booted simulator
./scripts/run-mobile.sh ios p appstore    # needs a connected device

# iOS full build dependencies (init MPVKit submodule, download checksummed XCFrameworks).
# Not needed for the default `appstore` distribution.
./scripts/prepare-ios-dependencies.sh

# iOS simulator build (README command; xcodebuild invokes Gradle for the Compose framework)
env NUVIO_IOS_DISTRIBUTION=full xcodebuild \
  -project iosApp/iosApp.xcodeproj \
  -scheme iosApp \
  -configuration Debug \
  -sdk iphonesimulator \
  -derivedDataPath build/ios-derived-full-simulator \
  CODE_SIGNING_ALLOWED=NO \
  build
```

Tests (no linter, formatter, or typecheck task exists; compiler/build output is the only check):

```bash
# Shared commonTest + Android JVM host tests (Robolectric/MockWebServer/mockk available here)
./gradlew :composeApp:testAndroidHostTest

# Single test class (--tests works on both host and iOS Kotlin test tasks)
./gradlew :composeApp:testAndroidHostTest --tests "com.nuvio.app.features.library.LibrarySyncReconcilerTest"

# Full-only host tests live in composeApp/src/androidFullHostTest; select full explicitly
./gradlew :composeApp:testAndroidHostTest -Pnuvio.android.distribution=full --tests "com.nuvio.app.features.plugins.PluginSyncTest"

# shared commonTest + iosTest on Kotlin/Native simulator (task runs `xcrun simctl boot`)
./gradlew :composeApp:iosSimulatorArm64Test
./gradlew :composeApp:iosSimulatorArm64Test --tests "com.nuvio.app.features.player.SubtitleAppearancePlatformTest"

# Swift XCTest: Xcode scheme/target is "SubtitleTests", folder is iosApp/iosAppTests
env NUVIO_IOS_DISTRIBUTION=appstore xcodebuild test \
  -project iosApp/iosApp.xcodeproj \
  -scheme SubtitleTests \
  -destination 'platform=iOS Simulator,id=<booted-or-available-UDID>' \
  -derivedDataPath build/ios-derived-subtitle-tests

# Single Swift test
env NUVIO_IOS_DISTRIBUTION=appstore xcodebuild test \
  -project iosApp/iosApp.xcodeproj \
  -scheme SubtitleTests \
  -destination 'platform=iOS Simulator,id=<UDID>' \
  -derivedDataPath build/ios-derived-subtitle-tests \
  -only-testing:SubtitleTests/SubtitlePlaybackTests/testTextStylingTracksSeekDelayAndReset
```

- There is no `./gradlew test` task covering the KMP app module; use `testAndroidHostTest` and `iosSimulatorArm64Test`.
- CI does not run tests: `pr-full-debug-build.yml` only assembles the full debug APK, and `ios-test-build.yml` is a manual IPA build. Run tests locally.
- Instrumentation tests live in `androidApp/src/androidTest` and use shared media fixtures from `testFixtures/`; they need an emulator/device and have no documented CI command.
- No database/migration setup exists in this repo. Persistence is platform prefs/files (see storage pattern below). `local.properties` secrets are optional for compilation; blank values produce empty generated config objects.

## Environment quirks and setup

- `gradle.properties` requests very large JVM heaps: Gradle `-Xmx12288M`, Kotlin daemon `-Xmx8192M`, Kotlin/Native `-Xmx16384M`. CI/scripts override them (`NUVIO_GRADLE_JVMARGS`, `NUVIO_KOTLIN_NATIVE_JVMARGS`, `KOTLIN_DAEMON_JVMARGS`). Low-RAM machines can OOM; override heaps rather than assuming the project is broken.
- `composeApp/build.gradle.kts` generates runtime config Kotlin sources into `composeApp/build/generated/runtime-config/kotlin` from `local.properties`/environment (Supabase, Sentry, TMDB, Trakt, Simkl, MDBList, Premiumize, IntroDB, version, community URLs). Never commit secrets or edit generated config. `local.properties` is gitignored; Android still needs `sdk.dir` or `ANDROID_HOME`.
- App version (`MARKETING_VERSION`, `CURRENT_PROJECT_VERSION`) is read from `iosApp/Configuration/Version.xcconfig` by both Android and iOS Gradle builds. Bump it there. `store.json` / `store-beta.json` are published by CI (`update-store-source.yml`); do not hand-edit them.
- First Android build downloads pinned native artifacts: sherpa-onnx AAR (SHA-256 verified) and Usenet prebuilt binaries per ABI (into `build/generated/usenet/`). Cached after download. `-PbuildUsenetFromSource=true -PusenetEngineSourceDir=/abs/path` builds Usenet from source and additionally needs Go, NDK, CMake.
- iOS `full` needs sibling directories `../nuvio-engine/platform/apple/NuvioEngine.xcframework` and `../nuvio-usenet-engine/build/ios/NuvioUsenet.xcframework`; `./scripts/prepare-ios-dependencies.sh` downloads pinned, checksummed copies. `appstore` builds skip these. `MPVKit` is a local Swift package at `../MPVKit` backed by a git submodule.
- Xcode's `Compile Kotlin Framework` build phase runs `./gradlew :composeApp:embedAndSignAppleFrameworkForXcode`. It looks for `JAVA_HOME` and falls back to Homebrew `/opt/homebrew/opt/openjdk@17`. Do not invoke `embedAndSignAppleFrameworkForXcode` directly from a plain shell expecting it to work without Xcode-provided environment.
- Xcode filesystem-synchronized groups are used: new `.swift` files placed under `iosApp/iosApp/`, `iosApp/DownloadsWidgetExtension/`, or `iosApp/iosAppTests/` are picked up automatically; avoid hand-editing `project.pbxproj` unless adding a new target/resource/package.
- Only arm64 Apple Silicon simulator support exists (`iosSimulatorArm64`); no x86_64 simulator or desktop target. `iosSimulatorArm64Test` needs a full Xcode installation and an installed simulator runtime.
- `org.gradle.configuration-cache=true` is enabled. New Gradle config logic should use `providers`/lazy APIs, not raw environment/file reads at configuration time.
- `.gitignore` ignores `Docs` and `scripts/*` (except one file) even though tracked files already exist there. Editing tracked files works normally, but creating new docs/scripts requires an ignore exception or `git add -f`.

## Distributions and source sets

- Two variants, selected at build time:
  - iOS: `NUVIO_IOS_DISTRIBUTION=full|appstore` (or `-Pnuvio.ios.distribution=...`); default is `appstore`.
  - Android: `-Pnuvio.android.distribution=full|playstore` (or env `NUVIO_ANDROID_DISTRIBUTION`); default is `playstore` unless inferred from a task name containing `full`/`playstore`. Aggregate `assemble`/`bundle`/`build` tasks without a selection fail; never request both distributions in one Gradle invocation.
- Source-set matrix:
  - `commonMain` compiles for every target/variant. Never reference full-only dependencies (QuickJS, ksoup, Usenet engine, P2P engine, trailer extraction, updater) from common/store-safe code.
  - `androidMain` + exactly one of `androidFull` / `androidPlaystore`; `androidFullHostTest` is added to host tests only when Android distribution is `full`.
  - `iosMain` + exactly one of `iosFull` / `iosAppStore`.
  - `fullCommonMain` is added only to full variants (`PluginRepository`, JS runtime, Usenet, P2P, trailer code).
- Every `expect` needs an `actual` in each applicable source set. Store-safe variants must still compile: gate features with `AppFeaturePolicy` and provide disabled/no-op stubs in `iosAppStore`/`androidPlaystore` (see `iosAppStore/.../PluginRepository.ios.kt` and the four `AppFeaturePolicy.*.kt` actuals). Never make a store variant crash or call full-only libraries.
- iOS full uses cinterop for `NuvioEngine` and `NuvioUsenet`; these are only linked for `NUVIO_IOS_DISTRIBUTION=full`.

## Non-obvious implementation constraints

- **Profile isolation is critical.** Persisted data and network caches are per profile (`profileId` is part of storage keys, e.g. `library_payload_$profileId`). Repositories implement `onProfileChanged`/reload/reset hooks and must discard in-flight jobs or late responses from the previous profile/session. When touching storage, sync, or async loading, check both cancellation and stale-result guards, and test profile switch/sign-out cleanup.
- Never leave user-visible copy hardcoded in Kotlin. Strings live in `composeApp/src/commonMain/composeResources/values/strings*.xml` (feature-specific files also live in `values/`) and are read with `Res.string.*` via `stringResource`/`getString`. Translations are in `values-<locale>/`; do not bulk-edit translations unless the task is localization.
- **Navigation changes touch several places.** Routes are `@Serializable` subtypes of sealed `AppRoute` in `navigation/Routes.kt`. A new route must also be registered in `navigationSavedStateConfiguration` in `AppNavigationSupport.kt` and, if it owns resources, handled in `disposeRouteResources`. On iOS, native chrome/tab logic is in `ContentView.swift` (`DetailDestinationView`, `usesComposeNavigationHeader`, `hidesNavigationBar`, `preferredTabName`, route-specific `is PlayerRoute`/`CalendarRoute` checks). Route properties `title`, `subtitle`, `hidesNavigationBar`, `preferredTabName` feed SwiftUI; add special cases deliberately in both places.
- **iOS bridge changes are cross-language.** Kotlin interfaces (`NuvioPlayerBridge`, `AudioSyncNativeBridge`, profile switcher/gate controllers) are exported to Swift and implemented/registered in `iosApp/iosApp` (registration happens in `ContentView.swift` via `NuvioPlayerRegistration`/`AudioSyncNativeRegistration`). Change the Kotlin interface only alongside its Swift implementation and test fake (`iosApp/iosAppTests/SubtitlePlaybackTests.swift`). For PiP, MPV remains the audio/playback clock owner; Swift's `AVSampleBufferDisplayLayer` presents frames.
- Storage uses `expect object XStorage` in common, with `.android.kt` and `.ios.kt` actuals in the same package (iOS uses `NSUserDefaults`, Keychain, files as appropriate). Keep keys profile-scoped and avoid plaintext secrets in prefs.
- `Full`-only feature surfaces should be hidden via `AppFeaturePolicy` where applicable; don't rely only on hiding entry points—make the underlying functions safe when policy is disabled.
- Test placement: pure Kotlin logic → `commonTest`; Android-specific/Compose UI/Robolectric → `androidHostTest`; full-only Android logic → `androidFullHostTest`; iOS actuals/Keychain/download/player appearance → `iosTest` (simulator); Swift bridge/player behavior → `iosApp/iosAppTests`. Use `kotlin.test` and `runTest`; descriptive backtick test names are common.

## Legacy traps

- `composeApp/src/desktopMain/**` contains four `.desktop.kt` actuals but there is no desktop target in `composeApp/build.gradle.kts`. It is stale; do not add desktop actuals or copy that pattern.
- `iosApp/iosApp/ContentView.swift` has a `ComposeView`/no-arg `MainViewController()` fallback branch gated by `#available(iOS 16.0, *)`; the deployment target is iOS 16.1, so that branch is unreachable. Don't treat it as the current architecture. By contrast, `legacyTabs` in `NativeNavContentView` is still the active tab implementation on iOS 16–25 (only iOS 26+ phone uses `nativeTabs`); don't remove it as dead code.
- `Docs/subtitle-autosync.md` says iOS keeps its old behavior without auto-sync, but `composeApp/src/iosMain/.../autosync/` implements iOS auto-sync. Similarly `native/usenet/README.md` says iOS has no Usenet engine, while iOS `full` links `NuvioUsenet.xcframework` and `iosFull/.../UsenetEngineHost.ios.kt`. Verify stale docs against code before trusting them.
- `Docs/Stremio addons refer/` is upstream protocol/reference material; do not "fix" it as project documentation.
- The Xcode test folder is `iosApp/iosAppTests`, but the target and scheme are named `SubtitleTests`. Use the scheme name in `xcodebuild` commands.
- `composeApp/src/commonMain/kotlin/com/nuvio/app/core/build/` is a real source package named `build`; `.gitignore` has explicit negations to keep it trackable. Do not remove those negations or rename the package.
- `./gradlew :androidApp:assemble`/`:androidApp:build` without a distribution fails (ambiguous). `./gradlew test` does not cover KMP tests. Use the exact commands above.
- `MPVKit` is a submodule; do not patch its checkout for app changes without updating the submodule/fork intentionally.

## Code style and contribution rules

- Kotlin uses official style (`kotlin.code.style=official`), 4-space indent, trailing commas where existing files use them. No formatter/linter is configured; match the surrounding file, keep diffs small.
- Naming conventions: `expect` declaration in `Foo.kt`; platform actuals in `Foo.android.kt`/`Foo.ios.kt` in the matching source set and package; repositories `XRepository`; settings `XSettingsRepository`; persistence `XStorage`; player screen logic is split into `PlayerScreenRuntime*.kt` files.
- Swift is Swift 5 language mode with iOS 16.1 deployment target; bridge classes are `NSObject` subclasses conforming to Kotlin-exported protocols. Keep native additions in existing shell files/folders and follow local style.
- Commit subjects follow Conventional Commits (`fix(scope): ...`, `feat(scope): ...`, etc.); release notes are generated from them.
- Strict contribution policy (`CONTRIBUTING.md`): only linked bug-fix work, UI glitch fixes with before/after proof, behavior fixes tied to a linked reproducible issue, small maintenance, docs accuracy, translations, or an explicitly approved feature request. No cosmetic-only UI changes, no unapproved behavior/product/dependency/architecture changes, no drive-by refactors or bundled unrelated cleanup. Keep each PR focused on one problem and fill `.github/PULL_REQUEST_TEMPLATE.md` completely.

## Local Mac setup (this machine)

- Shell startup (`~/.zprofile`, sourced by `~/.zshrc`) exports Homebrew, `JAVA_HOME` (JDK 17), `ANDROID_HOME`/`ANDROID_SDK_ROOT` (`/opt/homebrew/share/android-commandlinetools`), `DEVELOPER_DIR` (`/Applications/Xcode.app/Contents/Developer`), and `~/.local/bin`. `xcode-select -p` still points at Command Line Tools; run `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer` once if system-wide selection is needed.
- Gradle daemon uses JDK 17 via `~/.gradle/gradle.properties`; JVM test workers use JDK 21 via `~/.gradle/init.d/test-java21.gradle` because Robolectric 4.16 runs SDK 36 tests on Java 21+.
- `local.properties` (ignored) sets `sdk.dir=/opt/homebrew/share/android-commandlinetools`. Installed: Android Studio, platform 37.1, build-tools 37.0.0, platform-tools, emulator, system image `android-36/google_apis/arm64-v8a`; AVD `Nuvio_Pixel_10_API_36`.
- Full test run that passes locally: `NUVIO_IOS_DISTRIBUTION=full ./gradlew :composeApp:testAndroidHostTest :composeApp:iosSimulatorArm64Test -Pnuvio.android.distribution=full`. Default iOS `appstore` policy disables Usenet, so `StreamAutoPlaySelectorTest` fails unless run with `full`.
- Xcode 27 SwiftPM rejects malformed symlinks in the upstream `onnxruntime-libs` 1.28.2 macOS binary zips. The SwiftPM artifact cache zips and checkout `Package.swift` files are locally patched; rerun `~/.local/bin/fix-nuvio-onnx-swiftpm` after cleaning DerivedData or package caches (it patches default Xcode DerivedData, `build/ios-derived*`, or paths passed as arguments). iOS full sibling dependencies (`../nuvio-engine/...`, `../nuvio-usenet-engine/...`) are already prepared.
- Verified launches: Android APK `androidApp/build/outputs/apk/full/debug/androidApp-full-debug.apk` has debug application id `com.nuviodebug.com` (component `com.nuviodebug.com/com.nuvio.app.MainActivity`); iOS simulator bundle id is `com.nuvio.app`. `scripts/run-mobile.sh` currently references stale `composeApp` APK output/task and iOS id `com.nuvio.app.Nuvio`, so use manual `adb`/`xcrun simctl` commands until fixed upstream.

## References (load only what the task needs)

- @CONTRIBUTING.md — enforced PR/issue policy and bug-report requirements.
- @README.md — public build instructions and supported installs.
- @Docs/subtitle-autosync.md — auto-sync design and limitations (verify iOS statements against code).
- @native/usenet/README.md — Usenet binary dependency workflow (verify iOS statements against code).
- @.github/PULL_REQUEST_TEMPLATE.md — required PR sections and policy checklist.
- `Docs/Stremio addons refer/README.md` — upstream Stremio addon protocol reference.
- @workflow/local_feature_branch.md — local-only workflow for keeping agent memory files out of feature-branch PRs while syncing them to the fork's `agent-memory` branch.
<!-- Add future architecture/PRD guides here as @path/to/file.md so agents fetch them on demand instead of bloating this file. -->
