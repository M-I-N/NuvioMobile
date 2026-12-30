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

# One-shot per-worktree iOS setup: initializes MPVKit, downloads checksummed
# full-distribution XCFrameworks, and prewarms/repairs Xcode SwiftPM packages
# (including the Xcode 27 ONNX Runtime artifact workaround). Run once per
# worktree before any Xcode build or `NUVIO_IOS_DISTRIBUTION=full` Gradle/iOS test.
./workflow/bin/prepare-ios-worktree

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
- No database/migration setup exists in this repo. Persistence is platform prefs/files (see storage pattern below). `local.properties` must exist before any Gradle invocation, even when its contents are blank and credentials come from environment variables, because `generateRuntimeConfigs` declares it as an `@InputFile` task input; blank values produce empty generated config objects.

## Environment quirks and setup

- `gradle.properties` requests very large JVM heaps: Gradle `-Xmx12288M`, Kotlin daemon `-Xmx8192M`, Kotlin/Native `-Xmx16384M`. CI/scripts override them (`NUVIO_GRADLE_JVMARGS`, `NUVIO_KOTLIN_NATIVE_JVMARGS`, `KOTLIN_DAEMON_JVMARGS`). Low-RAM machines can OOM; override heaps rather than assuming the project is broken.
- `composeApp/build.gradle.kts` generates runtime config Kotlin sources into `composeApp/build/generated/runtime-config/kotlin` from `local.properties`/environment (Supabase, Sentry, TMDB, Trakt, Simkl, MDBList, Premiumize, IntroDB, version, community URLs). Never commit secrets or edit generated config. `local.properties` is gitignored and must exist for Gradle tasks (it may be empty); Android still needs `sdk.dir` or `ANDROID_HOME`.
- App version (`MARKETING_VERSION`, `CURRENT_PROJECT_VERSION`) is read from `iosApp/Configuration/Version.xcconfig` by both Android and iOS Gradle builds. Bump it there. `store.json` / `store-beta.json` are published by CI (`update-store-source.yml`); do not hand-edit them.
- First Android build downloads pinned native artifacts: sherpa-onnx AAR (SHA-256 verified) and Usenet prebuilt binaries per ABI (into `build/generated/usenet/`). Cached after download. `-PbuildUsenetFromSource=true -PusenetEngineSourceDir=/abs/path` builds Usenet from source and additionally needs Go, NDK, CMake.
- iOS `full` needs sibling directories `../nuvio-engine/platform/apple/NuvioEngine.xcframework` and `../nuvio-usenet-engine/build/ios/NuvioUsenet.xcframework`; `./scripts/prepare-ios-dependencies.sh` downloads pinned, checksummed copies. `appstore` Gradle builds skip those XCFrameworks. The script also initializes the `MPVKit` submodule at `MPVKit/` in the repo root (referenced by Xcode as `../MPVKit`), which every Xcode app build needs even for `appstore`.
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

## Working preferences

- For every implementation task, create a fresh feature branch off `cmp-rewrite` automatically (no need to be asked). Name it after the change in kebab-case without platform prefixes unless the change is platform-specific (e.g. `fix/folder-detail-scroll-layout`, not `fix/ios-...`).

## Local Mac setup (replicable)

Everything below is plain CLI/file setup and does not depend on a particular agent or IDE. Machine-wide state lives under `$HOME` and is shared by all clones/worktrees; per-worktree state must be recreated for each new worktree. Verify with `xcodebuild -version`, `java -version` (17), `adb version`, and `emulator -list-avds` (expect `Nuvio_Pixel_10_API_36`); if any fail, follow the matching section below.

### New Mac bootstrap (machine-wide)

1. Install tools:
   ```bash
   brew install openjdk@17 openjdk@21 fish gh
   brew install --cask android-commandlinetools android-studio
   ```
2. Use full Xcode, not Command Line Tools: `sudo xcode-select -s /Applications/Xcode.app/Contents/Developer` (or export `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer` in every shell).
3. Install Android SDK packages and the AVD into Homebrew's SDK root:
   ```bash
   export ANDROID_HOME=/opt/homebrew/share/android-commandlinetools
   "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" --sdk_root="$ANDROID_HOME" --licenses
   "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" --sdk_root="$ANDROID_HOME" \
     "platforms;android-37.1" "build-tools;37.0.0" "platform-tools" "emulator" \
     "system-images;android-36;google_apis;arm64-v8a"
   "$ANDROID_HOME/cmdline-tools/latest/bin/avdmanager" create avd \
     -n Nuvio_Pixel_10_API_36 -d pixel_10 \
     -k "system-images;android-36;google_apis;arm64-v8a"
   ```
4. Configure **every shell you use** — zsh and Fish do not share startup files, so editing one does not update the other. Export:
   - `JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home` (CI-aligned Gradle JDK; JDK 21 is also installed for test workers)
   - `ANDROID_HOME=/opt/homebrew/share/android-commandlinetools`, `ANDROID_SDK_ROOT="$ANDROID_HOME"`
   - `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer`
   - PATH entries for `$JAVA_HOME/bin`, `$ANDROID_HOME/platform-tools`, `$ANDROID_HOME/emulator`, `/opt/homebrew/bin`, and `~/.local/bin`.
   Current files: zsh uses `~/.zprofile` (sourced by `~/.zshrc`; guard with `NUVIO_DEV_ENV_LOADED` if desired); Fish uses `~/.config/fish/config.fish` (`set -gx ...` and `fish_add_path`). Open a new shell (or `source ~/.config/fish/config.fish`) after changing them.
5. Gradle machine config (shared by all worktrees):
   - `~/.gradle/gradle.properties`:
     ```properties
     org.gradle.java.home=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
     org.gradle.java.installations.paths=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home,/opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk/Contents/Home
     ```
   - `~/.gradle/init.d/test-java21.gradle` launches JVM test workers on JDK 21 because Robolectric 4.16 needs Java 21+ for SDK 36 tests while the project compiles with JDK 17:
     ```groovy
     allprojects {
         tasks.withType(Test).configureEach {
             javaLauncher = javaToolchains.launcherFor {
                 languageVersion = JavaLanguageVersion.of(21)
             }
         }
     }
     ```
6. Android Studio (optional): GUI apps do not inherit shell profiles, so point Studio's Android SDK at `/opt/homebrew/share/android-commandlinetools` (or make `~/Library/Android/sdk` a symlink to it). If Studio's first-run wizard creates a partial `~/Library/Android/sdk` without `system-images`, emulator launch fails with `Broken AVD system path`; point/symlink it to the Homebrew SDK instead.
7. Xcode 27 ONNX workaround (automated): `workflow/bin/fix-nuvio-onnx-swiftpm` repairs upstream `onnxruntime-libs` 1.28.2 macOS SwiftPM zips that contain malformed framework symlinks (`Resources/Resources`, `Headers/Headers`, `A/A`). It drops those entries from the cached zips, updates the SHA-256 checksums in `SourcePackages/checkouts/onnxruntime-libs/Package.swift`, and clears only the changed targets' extracted artifacts (idempotent). `workflow/bin/prepare-ios-worktree` runs the dependency-preparation script plus `xcodebuild -resolvePackageDependencies`, applies the repair automatically if resolution fails on ONNX Runtime, and retries. `workflow/bin/xcodebuild` (symlinked into `~/.local/bin`, which precedes `/usr/bin` on PATH) wraps CLI `xcodebuild` for the Nuvio iOS project and transparently applies the same repair + retry on failure, covering custom `-derivedDataPath` builds like `run-mobile.sh`. All three scripts are versioned on `agent-memory` and installed/symlinked by `setup-agent-memory`. Delete the workaround once upstream packaging is fixed.

### New clone or worktree checklist (per checkout)

- Before the first Gradle/build invocation, create ignored per-worktree files:
  - `local.properties`: at least `sdk.dir=/opt/homebrew/share/android-commandlinetools` (the file must exist even if environment variables supply all settings)
  - `.gradle/config.properties`: `java.home=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home` (used by Android Studio's `GRADLE_LOCAL_JAVA_HOME`).
- Run `./workflow/bin/prepare-ios-worktree` once per worktree before any Xcode build or `NUVIO_IOS_DISTRIBUTION=full` Gradle/iOS test work. It runs `./scripts/prepare-ios-dependencies.sh` (initializes the `MPVKit` submodule needed by every Xcode app build, including `appstore`, and downloads the full-distribution sibling XCFrameworks `../nuvio-engine/platform/apple/NuvioEngine.xcframework` and `../nuvio-usenet-engine/build/ios/NuvioUsenet.xcframework`), then resolves the Xcode package graph for the worktree and repairs/retries the ONNX issue automatically. Siblings are relative to each worktree; if a new worktree is under a different parent directory it needs its own run (do not assume the main clone's siblings are reused). Android-only Gradle tasks and `appstore` Kotlin compilation can succeed without this script, but do not skip it if you will run the documented full test command or any Xcode build. The prewarm also makes the first Xcode GUI build use the already-patched default DerivedData checkout.
- Local memory files and agent-memory helper sources (`workflow/bin/fix-nuvio-onnx-swiftpm`, `workflow/bin/prepare-ios-worktree`, `workflow/bin/xcodebuild`, `workflow/bin/agent-memory-*`, `workflow/bin/setup-agent-memory`) are ignored and absent from a fresh worktree/clone. In a configured clone, new worktrees are populated by the shared `post-checkout` hook and `git memory-restore` refreshes any worktree from `origin/agent-memory`. On a fresh clone, fetch `origin/agent-memory` and bootstrap helpers/aliases/excludes/hook plus restore files with `git fetch origin agent-memory && git show origin/agent-memory:workflow/bin/setup-agent-memory | sh` (see `workflow/local_feature_branch.md`).
- If you clear DerivedData or package caches, rerun `./workflow/bin/prepare-ios-worktree` to repair the fresh checkout; CLI `xcodebuild` also auto-repairs via the PATH wrapper. For a manual repair outside those paths, run `fix-nuvio-onnx-swiftpm` from the worktree root (passing explicit derived-data paths if needed).

### Known local behavior (as of Dec 30 2026)

- Installed local versions: Xcode 27.3, JDK 17 + 21, Android platform 37.1/build-tools 37.0.0/platform-tools/emulator/system image `android-36/google_apis/arm64-v8a`, AVD `Nuvio_Pixel_10_API_36`, Android Studio configured with the Homebrew SDK.
- Full test run that passes locally: `NUVIO_IOS_DISTRIBUTION=full ./gradlew :composeApp:testAndroidHostTest :composeApp:iosSimulatorArm64Test -Pnuvio.android.distribution=full`. Default iOS `appstore` policy disables Usenet, so `StreamAutoPlaySelectorTest` fails unless run with `full`.
- App identifiers: Android debug APK `androidApp/build/outputs/apk/full/debug/androidApp-full-debug.apk` is `com.nuviodebug.com` with activity `com.nuvio.app.MainActivity`; iOS simulator bundle id is `com.nuvio.app`.
- `scripts/run-mobile.sh` Android flow is fixed on local branch `fix/android-run-mobile` (uses `androidApp` tasks, correct APK paths, debug app id); iOS bundle id fix is on `fix/ios-run-mobile-bundle-id` (PR #3241). On unpatched `cmp-rewrite`, check the script or use the manual `adb`/`xcrun simctl` commands documented above.
- Fish and zsh environments are separate; verify `adb`, `emulator`, and `java` resolve from the shell actually running the command.
- `workflow/bin/fix-nuvio-onnx-swiftpm`, `workflow/bin/prepare-ios-worktree`, `workflow/bin/xcodebuild`, and the agent-memory tooling sources (`workflow/bin/agent-memory-sync`, `workflow/bin/agent-memory-restore`, `workflow/bin/agent-memory-post-checkout`, `workflow/bin/setup-agent-memory`) are versioned on `agent-memory`; restore/refresh working copies with `git memory-restore`. `sh workflow/bin/setup-agent-memory` installs the helpers into `.git`, sets the `memory-sync`/`memory-restore` aliases, adds exclude entries, installs the shared `post-checkout` hook, and symlinks the ONNX helper, `prepare-ios-worktree`, and the `xcodebuild` wrapper into `~/.local/bin`. `git memory-sync` is safe to call from any worktree and always reads the main checkout (`/Users/nayem/Documents/GitHub/NuvioMobile`) as the authoritative source; linked worktrees do not overwrite `agent-memory` with their local copies. The hidden worktree `.git/agent-memory-worktree` is recreated automatically by `git memory-sync`. Other machine-local config not tracked in git: `~/.gradle/gradle.properties`, `~/.gradle/init.d/test-java21.gradle`, `~/.config/fish/config.fish`, `~/.zprofile`, and Android Studio settings. Never commit local agent-memory files to PR branches.

## References (load only what the task needs)

- @CONTRIBUTING.md — enforced PR/issue policy and bug-report requirements.
- @README.md — public build instructions and supported installs.
- @Docs/subtitle-autosync.md — auto-sync design and limitations (verify iOS statements against code).
- @native/usenet/README.md — Usenet binary dependency workflow (verify iOS statements against code).
- @.github/PULL_REQUEST_TEMPLATE.md — required PR sections and policy checklist.
- `Docs/Stremio addons refer/README.md` — upstream Stremio addon protocol reference.
- @workflow/local_feature_branch.md — local-only workflow for keeping agent memory files out of feature-branch PRs while syncing them to the fork's `agent-memory` branch.
<!-- Add future architecture/PRD guides here as @path/to/file.md so agents fetch them on demand instead of bloating this file. -->
