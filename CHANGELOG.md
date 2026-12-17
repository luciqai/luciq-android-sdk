# Luciq Android SDK Changelog

## 19.18.1 (December 17, 2026)

### Bug Fixes

- Fixes ANRs and out-of-memory errors that could occur when the SDK uploaded a cached crash report larger than 150 KB, such as a large React Native JavaScript error.

## 19.18.0 (December 13, 2026)

### New Features

- Adds `Luciq.Builder.setReproStepsMode(mode)` to set one repro steps mode for every report type from app launch, and `Luciq.setReproStepsMode(mode)` to change it at runtime: `ReproMode.Disable`, `ReproMode.EnableWithNoScreenshots` or `ReproMode.EnableWithScreenshots`. Only `ReproMode.EnableWithScreenshots` captures screenshots with the steps, and it does so for every report type, crash reports included. `ReproMode.Disable` also turns user steps off, and the other modes turn them on. Whichever of `setReproStepsMode` and `setTrackingUserStepsState` is called last applies.

### Enhancements

- Adds `Luciq.Builder.setLocale(Locale)` to start the SDK in a given locale instead of the device locale. It works like calling `Luciq.setLocale(Locale)` right after `build()`, so the first screen and the first request for localized content already use the locale.
- Adds `BugReporting.show()` to open the bug reporting prompt. It replaces the deprecated `Luciq.show()`.
- Improves the Luciq Gradle plugin's build time and compatibility with other bytecode-instrumenting plugins: it no longer recomputes stack frames for every method of classes other plugins instrument, and it registers no bytecode transform when none of its switches are on.

### Bug Fixes

- Fixes WebView tracking missing pages loaded through a WebView subclass, including subclasses inside third-party libraries. Update both the Luciq SDK and the Luciq Gradle plugin to 19.18.0 to get the fix.
- Fixes fatal-hang attachment files staying on disk after their fatal hang was removed by the storage limit.
- Fixes APM app flows started while the SDK was still initializing being dropped. Ended flows of a launch that have no APM session are now reported in the launch's next APM session instead of being discarded.
- Fixes the SDK downloading the app's Google Play page on every session start, even when Surveys is turned off. The check now runs only when Surveys is on, and at most once per app launch.
- Fixes an activity leak through the keyboard listener, where a destroyed activity stayed in memory while the SDK's background queue was busy, including when the SDK was disabled.
- Fixes `HttpURLConnection` requests being recorded in APM without an HTTP method when the app does not call `setRequestMethod()`. They are now recorded as `GET`, or as `POST` when `doOutput` is set.
- Fixes APM custom spans that had not been sent yet being deleted when APM was enabled, including through `APM.setEnabled(true)`. They are now deleted only when APM or custom spans is turned off.
- Fixes an automatic survey that could be shown twice, or dropped, when the app returns to the foreground, and a rare hang when a session ends while a survey trigger is being handled.

### Behavior Changes

- `Luciq.Builder.setTrackingUserStepsState(null)` is now ignored, so it keeps the state set before it.
- The welcome message is now off by default.

### Deprecations

- Deprecates `Luciq.setReproConfigurations`, `Luciq.setTrackingUserStepsState` and their `Luciq.Builder` versions. Use `Luciq.setReproStepsMode` instead, or `Luciq.Builder.setReproStepsMode` for the Builder versions. They will be removed in an upcoming major release. Turning user steps tracking off keeps user steps out of bug reports, crash reports and Session Replay, but does not turn off Session Replay frames.
- Deprecates both `BugReporting.addUserConsent` overloads with no replacement. They will be removed in an upcoming major release.
- Deprecates `Luciq.getUserData()`, `Luciq.getUserEmail()`, `Luciq.getUserAttribute(String)`, `Luciq.getAllUserAttributes()`, `Luciq.getFirstRunAt()` and `Luciq.isAppOnForeground()` with no replacement; they will be removed in an upcoming major release. Keep your own copy of the values you pass to `Luciq.setUserData`, `Luciq.identifyUser` and `Luciq.setUserAttribute`, record your app's own first-run time, and observe `ProcessLifecycleOwner` for foreground state.
- Deprecates `Surveys.getUsageExceeded` with no replacement; it will be removed in an upcoming major release.
- Deprecates `CrashReporting.getFingerprintObject(String)` with no replacement; it will be removed in an upcoming major release.
- Deprecates `Luciq.show()`. Use `BugReporting.show()` instead. It will be removed in an upcoming major release.
- Deprecates `Luciq.Builder.setInvocationEvents(...)`. Use `BugReporting.setInvocationEvents(...)` instead, called after `Luciq.Builder.build()`. It will be removed in an upcoming major release.
- Deprecates `BugReporting.getUsageExceeded` with no replacement. It will be removed in an upcoming major release.
- Deprecates the welcome message APIs with no replacement. They will be removed in an upcoming major release. This includes `Luciq.setWelcomeMessageState`, `Luciq.showWelcomeMessage`, `BugReporting.setWelcomeMessageState(int)` and `BugReporting.showWelcomeMessage(int)`.
- Deprecates `Luciq.setRenderAwareScreenshotCapturingEnabled(boolean)` with no replacement. It will be removed in an upcoming major release. Render-aware will be the default in that release.
- Deprecates `SessionReplay.setNetworkLogsEnabled` and `SessionReplay.setLuciqLogsEnabled` with no replacement; they will be removed in an upcoming major release.
- Deprecates `SessionReplay.setUserStepsEnabled`. Use `Luciq.setReproStepsMode` instead, which sets user steps for the whole SDK rather than for Session Replay alone. It will be removed in an upcoming major release.
- Deprecates `SessionReplay.setSyncCallback` with no replacement; it will be removed in an upcoming major release.

### Dependencies

- `luciq-bug` now depends on `luciq-design-system` and AndroidX `recyclerview`.

### Notes

- After `Luciq.disable()` then `Luciq.enable()`, set your runtime settings and callbacks again: product states, private views and masking, callbacks and handlers, and versions.

## 19.17.0 (November 26, 2026)

### New Features

- Adds `BugReporting.setReportCategoriesScope` to show only some categories by their dashboard identifiers. If exactly one matches, it's preselected. Call it with no arguments to show them all again.

```kotlin
BugReporting.setReportCategoriesScope("checkout-refund", "payments")
```

### Enhancements

- Improved bug report form accessibility: the attachments arrow is now labeled for all accessibility services, and disclaimer links now meet WCAG AA color contrast.

### Bug Fixes

- Fixes sessions from the first app run after a fresh install never being uploaded on Android 11+.
- Fixes automatic surveys stopping for the rest of the session when a targeting condition has a non-numeric value.
- Fixes auto-shown surveys ignoring dismissal history: the never-dismissed or longest-dismissed eligible survey is now shown first.
- Fixes country-targeted surveys and announcements not matching on a fresh install.
- Fixes survey answers sometimes not being sent after a user submits a survey.
- Fixes time-triggered surveys not showing in a session when the app returns to the foreground within about 10 seconds of a surveys fetch.
- Fixes Session Replay screenshots from an earlier session appearing in, or missing from, a later session in apps that use Compose screen tracking.
- Fixes a crash in apps with WebView tracking enabled when the app wraps the WebView's current client and sets it back.
- Fixes a crash in apps whose WebView subclass accepts only its own WebViewClient type when WebView tracking is enabled in the Luciq Gradle plugin.

## 19.16.0 (November 13, 2026)

### New Features

- Adds `exception` and `failureName` to `NetworkLogSnapshot`. A `NetworkLogListener` can read the exception behind a client-side network failure and record the failure under another name, for example when an interceptor added after Luciq's wraps the original failure.

### Enhancements

- Jetpack Compose tap steps in User Steps and Session Replay now name the `@Composable` function the tapped element is called from, as Repro Steps already do, for apps that use the Luciq Compiler Extension or `Modifier.luciqTrackingInfo`.
- Scrolls and swipes that end without a fling (a drag that stops before the finger lifts) are now recorded as user steps and captured in Video-Like Replay interactions mode.

### Bug Fixes

- Fixes APM recording a 4xx or 5xx `HttpURLConnection` response as a client-side `FileNotFoundException` when the app reads the body with `getInputStream()` or `getContent()` without reading the response code first. APM now records it as its HTTP status, so on affected endpoints client-side failures decrease and 4xx/5xx responses increase.
- Fixes a `NetworkLogListener` receiving an `HttpURLConnection` request that calls `connect()` explicitly before the request completed, with no response code and no failure. The listener now receives it once its outcome is known. As a result, APM no longer records a request whose app calls `connect()`, then reads only response headers other than `getContentLength()`, and never calls `disconnect()`.
- Fixes `keepScreenNames` not applying to Jetpack Compose tap steps in Repro Steps and Session Replay, which still named the screen by its obfuscated Activity class.
- Fixes Jetpack Compose tap steps reading only "Composable" instead of a button's text or an icon's content description. Text from private or masked Composables is still never captured, nor from a `ComposeView` that is private or sits inside a private View.
- Fixes `Modifier.testTag` missing from Jetpack Compose tap steps in release builds minified with R8 on Compose 1.7 and later.
- Fixes sessions reporting the previous launch's user attributes when attributes are set shortly after SDK initialization or the app is killed in the foreground.
- Fixes Jetpack Compose tap labels and scroll/swipe steps degrading for the rest of the session, and a tap step or bug-report screenshot being dropped, when an app's `Modifier.semantics {}` block throws. That Composable is now treated as private.

## 19.15.1 (November 5, 2026)

### Enhancements

- [Internal] Improves internal monitoring tools.

### Bug Fixes

- Fixes App Flows started right after SDK initialization on a fresh install being rejected until the SDK received its first configuration from the server.
- Fixes sessions including user events logged in earlier sessions of the same app launch. Each session now includes only the user events logged since it started.

## 19.15.0 (October 29, 2026)

### New Features

- Adds detection of app terminations by Android 17's memory limiter, which kills an app that exceeds its system-enforced memory limit. They are reported as "Android Memory Limit Exceeded" under Memory terminations, with no stack trace. Requires Android 17 and is off by default. Adds `IssueType.MemoryLimitTermination` for Repro Steps configuration: until you set its mode, it follows `IssueType.ForceRestart`. `IssueType.AllCrashes` now includes it.
- Adds `CrashReporting.onTaskRemoved()`. Call it from `onTaskRemoved` of the service that keeps your process running, typically a foreground service. Without it, swiping the app away from recents doesn't kill the process, so the SDK can't detect the resulting force restart. It has no effect when App Terminations reporting is disabled.
- Adds `response_index` to each multiple-choice response in the survey `OnFinishCallback` payload: the index of the selected option, or `-1` otherwise.

### Enhancements

- Improves IDE support for the public API: parameter names now show as named arguments in Kotlin and as parameter hints in Java.
- [Internal] Improves the SDK's internal architecture.

### Bug Fixes

- Fixes missing scroll and swipe Repro Steps on Jetpack Compose 1.7+ screens.
- Fixes a thread-pool deadlock on devices with fewer than 4 CPU cores that could stall the SDK and leak Activities and Fragments.

## 19.14.1 (October 27, 2026)

### Bug Fixes

- Fixes `keepScreenNames` reporting obfuscated screen names in apps protected by obfuscators that rewrite class-name strings, such as Appdome, DexGuard, or R8 with `-adaptclassstrings`. Update both the Luciq SDK and the Gradle plugin to get the fix.

## 19.14.0 (October 12, 2026)

### New Features

- Adds `Luciq.setOnBeforeSendHandler` and `Luciq.Builder.setOnBeforeSendHandler`, a hook invoked before each bug report and crash report is sent, to add tags, user attributes, user data and file attachments to it. Crash reports include non-fatal errors, ANRs and fatal hangs; the hook doesn't run for NDK crashes, surveys, feature requests or chat replies. It replaces `Luciq.onReportSubmitHandler`. Prefer the Builder method: it is in place from the first report, including a crash from the previous app launch, which a handler set later at runtime cannot see.
- Adds `Luciq.removeTags` to remove tags added with `Luciq.addTags`.
- Adds `Luciq.addOnNetworkTraceListener` and `Luciq.removeOnNetworkTraceListener` to attach custom attributes to captured network traces. They replace the APM-scoped `APM.addOnNetworkTraceListener` and `APM.removeOnNetworkTraceListener`.
- Adds `Luciq.Builder.setNetworkLogListener` and `Luciq.Builder.setNetworkLogBodyEnabled` to set the network log listener and body capture from the first captured network log. They stay in place after `Luciq.disable()` and `Luciq.enable()`.

### Enhancements

- The Luciq Gradle plugin and SDK versions must match. When the plugin is newer than the SDK, it now skips the instrumentation that SDK does not support and logs a build warning, instead of producing an app that crashes or a release build that fails R8.
- [Internal] Improves internal monitoring tools

### Deprecations

- Deprecates `Luciq.onReportSubmitHandler` in favor of `Luciq.setOnBeforeSendHandler`.
- Deprecates `Luciq.getTags()` with no replacement, and it may return an empty list. Your tags are still attached to reports; to read them back, keep your own copy of the tags you add with `Luciq.addTags`.
- Deprecates `APM.addOnNetworkTraceListener` and `APM.removeOnNetworkTraceListener` in favor of `Luciq.addOnNetworkTraceListener` and `Luciq.removeOnNetworkTraceListener`. The replacements take the `ai.luciq.core.networklogs.contract.OnNetworkTraceListener` type, so migrating means changing the listener import and the trace type the callback receives.
- Deprecates `LuciqLog.getLogs()` and `LuciqLog.clearLogs()`.
- Deprecates `CrashReporting.setOnCrashSentCallback` with no replacement. Don't rely on it to confirm that a crash report was sent.
- Deprecates `CrashReporting.setUserIdentificationState` with no replacement. It removed the user's name and email (set with `Luciq.identifyUser`) from crash reports only: the same details are still sent with session data. To keep a user's name and email out of Luciq, don't pass them to `Luciq.identifyUser`.
- Deprecates auto screen recording: `BugReporting.setAutoScreenRecordingEnabled` and `CrashReporting.deleteAutoScreenRecording`. To see what users did before a report, use Session Replay (https://docs.luciq.ai/android/set-up-luciq-for-android/set-up-session-replay). To let users attach a screen recording to a bug report, enable the screen recording attachment type through `BugReporting.setAttachmentTypesEnabled`.
- `LuciqOkhttpInterceptor` has been deprecated since 19.0.0. We recommend migrating to automatic network interception with the Luciq Gradle plugin: https://docs.luciq.ai/android/set-up-luciq-for-android/logs-and-profiling/unified-network-interception
- `LuciqAPMOkhttpInterceptor` and `LuciqAPMGrpcInterceptor` are deprecated. We recommend migrating to automatic network interception with the Luciq Gradle plugin for OkHttp (https://docs.luciq.ai/android/set-up-luciq-for-android/logs-and-profiling/unified-network-interception), and to `LuciqGrpcInterceptor` for gRPC.

### Bug Fixes

- Fixes host app builds failing on Android Gradle Plugin 9 with a duplicate `androidx.vectordrawable` namespace error. The SDK now requires `androidx.vectordrawable:vectordrawable-animated` 1.1.0 or above, so apps that pinned it manually to work around the failure can drop the pin.

## 19.13.1 (October 7, 2026)

### Bug Fixes

- Fixes a crash in the Jetpack Compose draw pass (`LayoutNode.ZComparator` NullPointerException) caused by the screenshot masking hierarchy walk reading the Compose node tree off the main thread; also fixes Session Replay screenshots being dropped on scrolled `LazyColumn` screens.

## 19.13.0 (October 1, 2026)

### New Features

- Adds `keepScreenNames` to the Gradle plugin, which preserves the original Activity and Fragment names in APM traces, screen loading and rendering, crash and ANR reports, Repro Steps, Session Replay and bug reports. Intended for apps built with a class-renaming obfuscator such as DexGuard or Appdome, where screen names would otherwise be unreadable and change on every release. Requires the `luciq` plugin id and is disabled by default.
```groovy
plugins {
    id 'luciq'
}

luciq {
    keepScreenNames = true
}
```

- Adds customizable success messages for bug reports, feedback, questions, and proactive reports.
```java
LuciqCustomTextPlaceHolder placeHolders = new LuciqCustomTextPlaceHolder();
placeHolders.set(LuciqCustomTextPlaceHolder.Key.BUG_REPORT_SUCCESSFULLY_SENT, "Bug sent!");
placeHolders.set(LuciqCustomTextPlaceHolder.Key.FEEDBACK_REPORT_SUCCESSFULLY_SENT, "Feedback sent!");
placeHolders.set(LuciqCustomTextPlaceHolder.Key.QUESTION_REPORT_SUCCESSFULLY_SENT, "Question sent!");
placeHolders.set(LuciqCustomTextPlaceHolder.Key.PROACTIVE_BUG_REPORT_SUCCESSFULLY_SENT, "Thanks for reporting!");
Luciq.setCustomTextPlaceHolders(placeHolders);
```

- Adds APIs to retrieve configured custom text placeholders with live and snapshot access.
- Adds the experimental `Surveys.disableFrequencyEvaluationInDebugBuilds()` API to show surveys every time their targeting conditions are met, ignoring the configured frequency, on debuggable builds only. The call is ignored on release builds.

### Enhancements

- Changes App Flows to be enabled by default on fresh installs until the feature configuration is received from the backend.
- Fragment spans are now recorded in apps that do not apply the Gradle plugin, instead of being dropped. The non-fatal those apps used to get once per fragment is now reported at most once per process.

### Deprecations

- Deprecates the View Hierarchy APIs `BugReporting.setViewHierarchyState` and `Luciq.Builder.setViewHierarchyState`. The feature is discontinued, these APIs no longer have any effect, and they will be removed in an upcoming major release. There is no replacement.

### Bug Fixes

- Fixes an issue where fully failed GraphQL requests returning an HTTP 2xx status were incorrectly marked as partially successful.
- Fixes an issue where the crash reporting cache could grow without limit in apps that are mostly launched in the background.
- Fixes App Rating surveys showing the Yes/No and rate-us questions as text inputs after the user selects "No", which also caused the survey responses to be recorded incorrectly.
- Fixes the module name reported for cross-platform screen loading traces, which named the SDK's own package instead of the current Activity's.
- Fixes a SQL injection finding reported by security scanners: the SDK's database migration now only removes tables with standard names.
- Fixes a path manipulation finding reported by security scanners: photos and videos attached from the gallery in bug reports and chats can no longer be read from, or saved to, locations outside the SDK's own attachment folders.

## 19.12.1 (September 16, 2026)

### Bug Fixes

- Fixes manually logged network requests not appearing in APM.

## 19.12.0 (September 2, 2026)

### New Features

- Adds render-aware screenshot capture, keeping private and auto-masked views accurately covered even when a layout or draw pass happens during capture. Applies to bug report screenshots, Repro Steps, and Session Replay. Disabled by default — enable and tune it at app startup.
```kotlin
Luciq.setRenderAwareScreenshotCapturingEnabled(true)
Luciq.setScreenshotCapturingMaxRetries(3)
Luciq.setScreenshotCapturingRetryDelay(200)
```

### Enhancements

- Keeps the SDK running on emulators instead of pausing it on low virtual storage or memory, and no longer classifies emulators as low-performance devices.
- [Internal] Enhances SDK internal analytics

### Bug Fixes

- Fixes mandatory version update announcements being dismissed after tapping "Update Now" even when the app was not updated, letting users continue into the app.
- Fixes Repro Steps recording nested fragment screens out of order, where a child screen could be logged before the parent screens that contain it.

## 19.11.0 (August 19, 2026)

### New Features

- Extends theme support to In-App Surveys and Announcements, applying the same colors, fonts, and light/dark mode already used in Bug Reporting.

### Enhancements

- Adds support for Android 17 (API 37).
- Adds support for Jetpack Compose BOM 2026.06.01 (Compose 1.11.4).
- Improves text contrast in the bug reporting screen to meet WCAG AA.

### Bug Fixes

- Fixes text fields not being identified as input fields in User Steps and Repro Steps on Compose 1.8.0 and above.
- Fixes the Surveys dialog showing at the wrong size after rotating the device.
- Fixes screen reader announcements for consent checkboxes in the bug reporting screen.
- Fixes an issue where surveys could fail to be fetched in some configurations.

## 19.10.1 (August 5, 2026)

### Enhancements

- Adds a read-only `isCanceled` property to `NetworkLogSnapshot`, letting apps identify and optionally drop cancelled network requests via the network log listener.
```kotlin
Luciq.setNetworkLogListener { networkLog ->
    if (networkLog.isCanceled) null else networkLog
}
```

- Reduces disk writes when the SDK applies configuration updates.
- Reduces the overhead of APM screen rendering monitoring and releases its resources when the feature is disabled.
- Reduces Session Replay CPU usage.

### Bug Fixes

- Fixes the screenshot, floating and screen-recording buttons being hidden behind bottom sheets and dialogs.

## 19.10.0 (July 22, 2026)

### Features

- Adds screen rendering metrics support for Jetpack Compose screens in APM.

### Enhancements

- Resolves a security warning by replacing dynamically built SQL statements with parameterized queries in the SDK's internal storage.
- Improves user event identifier validation: identifiers are now trimmed, sanitized against control characters, and capped at 200 characters.

## 19.9.2 (July 13, 2026)

### Enhancements

- Improves the reliability of WebView network monitoring so it stays fully transparent to the page's own fetch / XMLHttpRequest requests.

## 19.9.1 (June 29, 2026)

### Enhancements

- [Internal] Enhances SDK internal analytics

## 19.9.0 (June 28, 2026)

### Enhancements

- Adds partial-success flagging for GraphQL responses in Bug Reports and Session Replay.
- Improves SDK network efficiency.

## 19.8.0 (June 9, 2026)

### Features

- Added the ability to start a new session on logout so each user identity gets an isolated session, ensuring activity is attributed to the correct user. This is disabled by default — reach out to customer support team to enable it.

### Bug Fixes

- Fixes a rare ANR that could occur at crash time due to a lock-ordering deadlock while a session was being ended.
- Fixes SDK diagnostic events — including network and Session Replay logs — being silently dropped on obfuscated (release) builds.
- Fixes an empty (0-byte) `luciq_config.json` bundled in the SDK that could break post-build security / app-shielding tools.

## 19.7.1 (June 3, 2026)

### Features

- Adds the `setCapturingContainerEnabled` API to control whether container screens (Activities, Fragments, and DialogFragments) generate Repro Steps screenshots.

### Bug Fixes

- Fixes a rare crash during screenshot capture when an Activity is being destroyed.

## 19.7.0 (May 13, 2026)

### Features

- Adds the `setViewsContentCaptureEnabled` API to redact User Steps and Repro Steps content.
- Adds support for params in user events.
- Adds a Gradle configuration to automatically capture Jetpack Compose screens as APM screens.
```kotlin
luciq {
  showAutoComposableAsScreen = true
}
```

### Enhancements

- Adds support for per-variant Luciq app tokens in the luciq-crash Gradle plugin.
- Optimizes console log lock contention that could block the main thread and cause ANRs.

### Bug Fixes

- Fixes an ANR caused by thread-safety race in OkHttp network logging under concurrent traffic.
- Fixes data capture in the inapp_webview plugin by instrumenting WebView subclasses.
- Fixes OOM crashes in long background sessions by applying backoff on sync failure.

## 19.6.0

### New Features

- Track user actions in React native webviews 
- Support Screen Loading For React Native

### Enhancements

- Improve Accessibility in Bug Reporting screen

### Bug Fixes
- Fix host app crashes caused by RxJava UndeliverableException 
- Fix deadlock between the APM ServiceLocator.class monitor and Kotlin by lazy internal locks which causes ANR in Flutter apps. 
- Fix memory leak in screen rendering caused by an unbounded per-instance map and prevent
  Window/Activity retention

## 19.5.1 (Apr 19, 2026)

### Bug Fixes

- Fixes an ANR that could occur when non-HTTP URL connections (such as classpath resource loading via Kotlin reflection) were being intercepted by the network monitor.
- Fixes an ANR that could occur when using the OkHttp network interceptor due to concurrent access from multiple threads during a network call.

---

## 19.5.0 (Apr 15, 2026)

### New Features

- Adds support for branching in Custom Surveys.
- Adds NDK symbol upload Gradle task for automated symbol file (.so) upload during the build process. Check out the [docs](https://docs.luciq.ai/android/set-up-luciq-for-android/set-up-crash-reporting/deobfuscation-for-android#deobfuscating-ndk-c-crashes) for more details.
```kotlin
luciq {
    crashReporting {
        appToken = "APP_TOKEN"
        ndkSymbol {
            autoUploadEnabled = true
            apiKey = "API_KEY"
        }
    }
}
```

### Enhancements

- Adds support for excluding custom URL patterns from OkHttp response body capture.
```kotlin
luciq {
    networkInterception {
        enabled = true
        excludeUrlPatterns = listOf(".*chat/stream.*", ".*/events.*", ".*/notifications/live.*")
        okHttp {
            it.enabled = true
        }
    }
}
```

### Bug Fixes

- Fixes OkHttp interceptor breaking streaming/chunked HTTP responses (SSE/event-stream) by skipping response body buffering for streaming content types.

---

## 19.4.0 (Apr 1, 2026)

### Features & Enhancements

- Adds satellite network type detection for Session Profiler and APM network logs, providing better visibility into network connectivity.
- Adds Multi-window support in Surveys and Announcements.
- Adds support for Compose BOM version 2026.03.00 (Compose 1.10.5).
- Improved internal SDK logging and error handling to reduce noise.

---

## 19.3.0 (Mar 4, 2026)

### Features

- **Custom Spans in APM**: Adds support for Custom Spans to track custom operations with explicit start and end times.
```kotlin
// Start custom span
val span: CustomSpan? = APM.startCustomSpan(name: string)
// ... do work ...
span?.end()  //end custom span

// Save completed custom span with known start and end date
APM.addCompletedCustomSpan(name: String, startDate: Date, endDate: Date)
```

### Enhancements

- Adds default masking for WebView content to enhance privacy protection.
- Reduces unnecessary error log output when reporting non-fatal exceptions.
- Changes the ADB debug property key from `debug.instabug.apm.app` to `debug.luciq.app`. The old property is still supported as a fallback.
- Changes error messaging when adding Feature Requests while offline to display a toast with clearer guidance.

### Bug Fixes

- Fixes an ANR caused by synchronous SharedPreferences access in the APM ContentProvider during app startup.
- Fixes an ANR caused by Firebase initialization deadlock when Firebase Performance SDK is enabled by excluding Firebase network requests from APM interception.
- Fixes a crash that occurs under certain conditions when invoking the SDK via the Floating Action Button.
- Fixes malformed JSON in crash reports when message content exceeds size limits.
- Fixes an issue where ScreenRendering traces were incorrectly attributed in specific scenarios.
- Fixes a crash in Replies UI that occurs under certain conditions when the screen is closed unexpectedly.

---

## 19.2.2 (Feb 18, 2026)

### Enhancements

- Adds `LogLevel.WARNING` log level for filtering SDK warning logs. This is now the default log level.

> [!WARNING]
> The numeric values of `LogLevel.DEBUG` and `LogLevel.VERBOSE` have changed (`DEBUG`: 2 → 3, `VERBOSE`: 3 → 4). If you are using hardcoded integers instead of `LogLevel` constants, update your code to use the constants directly (e.g., `LogLevel.DEBUG` instead of `2`).

- Resolves a security warning by replacing raw SQL construction with parameterized queries in internal diagnostics storage.

### Bug Fixes

- Fixes a build-time crash in the Gradle plugin when logging ASM bytecode transformations for certain ClassVisitor types.
- Fixes an issue where user steps data scraping captured incorrect view IDs for legacy views inside private scope containers.
- Fixes a crash that could occur when displaying chat messages with a null attachment type.
- Fixes potential null pointer exceptions in bug reporting UI when fragment views are accessed after destruction.

---

## 19.2.1 (Jan 25, 2026)

### Bug Fixes

- Fixes an issue where the bug report form could sometimes open twice after a single shake gesture.
- Fixes an issue where surveys and announcements being obscured by the system navigation bar on certain devices.
- Fixes an issue where canceled network requests being incorrectly logged as errors when using the OkHttp interceptor.
- Fixes a crash that could occur when accessing device storage on devices where external storage is temporarily unavailable.
- Fixes NPE Error Log that could occur during URL connection interception for certain URL types (JAR, file protocols).

---

## 19.2.0 (Jan 12, 2026)

### Features

- **WebView Monitoring**: Added comprehensive WebView monitoring to capture performance metrics, user interactions, and network requests from WebView components.
  - New API: `Luciq.setWebViewMonitoringEnabled(boolean)` - Enable/disable master WebView monitoring
  - New API: `Luciq.setWebViewUserInteractionsTrackingEnabled(boolean)` - Enable/disable user interaction tracking in WebViews
  - New API: `Luciq.setWebViewNetworkTrackingEnabled(boolean)` - Enable/disable network logging from WebViews
  - New build configuration: `luciq { webViewsTrackingEnabled = true }` - Enable WebView bytecode transformation
  - WebView interactions and network requests now appear in bug reports with source identification
  - Captured data includes performance traces, user steps, and network logs

- **Notification Icon Color API**: Introduces `Replies.setNotificationIconColor()` to customize the background color of notification icons for Luciq chat notifications.
```kotlin
Replies.setNotificationIconColor(Color.RED)
Replies.setNotificationIconColor(context.resources.getColor(R.color.my_color))
```

### Enhancements

- Adds defensive validation to prevent sending corrupt app version data under certain conditions.

### Bug Fixes

- Fixes a race condition that could cause duplicate chat sync network requests under certain conditions.
- Fixes an issue where proactive bug reporting does not trigger after user termination under certain conditions.
- Fixes a bug causing logs and attachments to go missing with NDK crash reports under certain conditions.
- Fixes a bug causing attachments not to be sent with reports under certain conditions.
- Fixes a bug in Feature Requests where after submitting a new FR, a confirmation dialogue appears behind the success dialogue.
- Fixes the attached Luciq logs while using the `onReportSubmitHandler`.
- Fixes the attached tags while using the `onReportSubmitHandler`.
- Fixes the attached user attributes while using the `onReportSubmitHandler`.
- Fixes ProtectionLayout appearing repeatedly on each interaction with Composables when using `androidx.core:core-ktx` v1.16.0+.
- Fixes button text color in chats to ensure proper visibility.
- Fixes an issue where `setOnInvokeCallback` was not triggered when called before opening the bug reporting dialog.
- Fixes alert dialogs appearing with a white background in dark mode when using a custom theme.

---

## 19.1.0 (Dec 25, 2025)

### Features

- **Session Replay Screenshot Quality Control**: New API to adjust the visual quality of captured screenshots:
```kotlin
// Available quality options:
// - ScreenshotQuality.NORMAL (default) - 25% compression, balanced size/quality
// - ScreenshotQuality.HIGH - 50% compression, better clarity
// - ScreenshotQuality.GREYSCALE - 25% compression, reduced color data
SessionReplay.setScreenshotQuality(ScreenshotQuality.NORMAL)
```

- **Video-like Session Replay** *(Experimental)*: Capture screenshots based on user interactions or at fixed intervals for a video-like playback experience:

>[!WARNING]
> Video-like Session Replay may capture sensitive UI unmasked in some cases. USE AT YOUR OWN DISCRETION TO PREVENT PII LEAKAGE. Opt in ONLY after validating masking/privacy in your app.

```kotlin
@OptIn(ExperimentalVideoLikeReplay::class)
fun configureVideoLikeSessionReplay() {
    // Set capturing mode
    // - CapturingMode.NAVIGATION (default) - Captures on screen changes
    // - CapturingMode.INTERACTIONS - Captures on user interactions
    // - CapturingMode.FREQUENCY - Captures at fixed intervals
    SessionReplay.setCapturingMode(CapturingMode.FREQUENCY)

    // Set screenshot capture interval (only applies to CapturingMode.FREQUENCY)
    // Value in milliseconds. Minimum: 500ms, Default: 1000ms
    SessionReplay.setScreenshotCaptureInterval(500)
}
```
> [!NOTE]
> Screens with `FLAG_SECURE` are automatically excluded. On low-performance devices, only NAVIGATION mode is available.

For more details, see our [Session Replay documentation](https://docs.luciq.ai/docs/android-session-replay).

### Enhancements

- Feature Flags' keys and values limits are now server-side configurable.
- Introduces actionable user consents for Bug Reporting with a new `NO_AUTOMATIC_BUG_GROUPING` action type
```kotlin
BugReporting.addUserConsent(
    "grouping-consent",            // unique key
    "Allow grouping similar bugs", // description (max 200 chars)
    false,                         // isMandatory
    true,                          // isChecked (default state)
    ActionType.NO_AUTOMATIC_BUG_GROUPING
)
```
Available action types: `DROP_AUTO_CAPTURED_MEDIA`, `DROP_LOGS`, `NO_CHAT`, `NO_AUTOMATIC_BUG_GROUPING`

### Bug Fixes

- Fixes a bug where keyboard open/close detection caused cyclic `onGlobalLayout` callbacks when adjusting the bottom sheet margin in Bug Reporting.

## 19.0.1 (Dec 21, 2025)

> [!WARNING]
> Includes a critical fix for Compose v1.9.0+ users.

### Bug Fixes

- Fixes a critical incompatibility with Jetpack Compose v1.9.0+ that could prevent exceptions and crashes from being propagated.

## 19.0.0 (Dec 11, 2025)

### Breaking Changes
- Introducing a new, single network interceptor with automatic instrumentation for OkHttp and native UrlConnection. To enable network interception, gradle plugin should be configured:
```kotlin
// Project-level build.grade
plugins {
    id("ai.luciq.library") version "$luciqVersion" apply false 
}
```
```kotlin

// app-level build.gradle
plugins {
    id("luciq")
}
luciq {
    networkInterception {
        enabled = true // enables both of OKHttp and UrlConnection integration, defaults to false
    }
}
dependencies {
    // For OkHttp Support
    implementation("ai.luciq.library:luciq-with-okhttp-interceptor:19.x.x")
    implementation("ai.luciq.library:luciq-apm-okhttp-interceptor:19.x.x")
}
```
A detailed migration guide can be found [here](https://docs.luciq.ai/docs/android-unified-network-interception)

>[!WARNING]
> Deprecated legacy interception is still available but switched off by default in favor of the new unified interception. To keep using the legacy interception please contact support to turn it on for your apps, but it’s planned to be removed in the future, so it’s not recommended.

- Revamped APM's UI Hangs with slow and frozen frames metric. If UI Hangs' APIs are in use, they should be replaced with Screen Rendering APIs as follows:
```kotlin
APM.setUIHangEnabled() // Deprecated and should be replaced with 
APM.setScreenRenderingEnabled()
```
More details about screen rendering can be found in our [docs](https://docs.luciq.ai/docs/android-apm-screen-rendering)

>[!WARNING]
> `APM.setUIHangEnabled()` is deprecated and capturing hangs is completely shutdown in favor of the new metric.

### Bug Fixes
- Fixed a race condition causing `android.database.sqlite.SQLiteConstraintException` error to be logged under certain conditions.

## 18.2.1 (Nov 26, 2025)

### Enhancements
- Cleaned up and refined logging levels for non-critical events.

### Bug Fixes
- Fixed incorrect UI translation when the device locale is set to Portuguese (Brazil) pt_BR.
    English String: Press record when ready
    Incorrect Translation: Quando estiver pronto, prima Gravar
    Correct Translation: Quando estiver pronto, comece a gravar.

- Fixed Out of Memory (OOM) issues during chat messages synchronization by optimizing memory allocation and resource management in chats SynchronizationManager.


## 18.2.0 (Nov 13, 2025)

### Enhancements
- Added support for app variant targeting in Surveys and Announcements to enable Cross-platform & Native App customers to target users by both app version and app variant
```
// Set app variant during SDK initialization
    new Instabug.Builder(this, "APP_TOKEN")
                .setAppVariant("App1")  // Set your app variant
                .build();
```
- Increased character limit for disclaimer and consent fields in bug reporting to 200 chars

### Bug Fixes
- Fixed an issue that caused missing screenshots in Repro Steps for Flutter apps.
- Fixed an issue where, under certain conditions, the first UI trace wasn’t inserted into the database, leading to SqliteConstraintException logs.
- Fixed an issue where a white box covered the bug description field on small-screen devices.
- Fixed a Disk Read StrictMode violation that occurred when attaching images from the gallery in Bug Reporting.
- Fixed an issue where BugReporting.setDisclaimerText() did not apply if called immediately after SDK initialization.


## 18.1.0 (Oct 30, 2025)

### Enhancements
- Adds test tags support for Compose v1.7.+
- Adds support for Apollo v4

### Bug Fixes
- Fixes missing request and response headers in `NetworkLogSnapshot` when using `APM.registerNetworkLogsListener(listener)`.
- Fixes header changes done using `APM.registerNetworkLogsListener(listener)` not being applied to the captured network data.
- Fixes attributes added using `OnNetworkTraceListener.addAttributesOnFinish()` are not added in some cases.

## 18.0.1 (Oct 10, 2025)

### Enhancements
- Optimizes SDK's `UncaughtExceptionHandler` operations to prevent ANRs from occurring while the application is exiting (crashing).
- Mutes a few diagnostics logs to reduce noise in the logcat.

### Bug Fixes
- Fixes an issue where features cache was being stored before features states were properly consumed, which could lead to inconsistent SDK behavior under special conditions.
- Fixes an issue with email format validation causing malformed emails to be sent with crash reports.
- Fixes a crash, `ActivityNotFoundException`, encountered while attaching extra images to bug reports via Android's [new photo picker](https://developer.android.com/training/data-storage/shared/photo-picker) on some devices by falling back to the legacy photo picker instead.
- Fixes a race condition that causes chats synchronization request to get fired while chats being disabled with `Replies` APIs.
- Fixes an issue that causes interactions tracking for Jetpack Compose screens to yield inaccurate results when a overlay Composable is present.

## 18.0.0 (Aug 24, 2025)

### Breaking Changes
- SDK rebranded from _Instabug_ to _Luciq_. To migrate, visit https://docs.luciq.ai/docs/android-luciq-migration for guidance.
