# @e2e-dev/mobile-experimental

## 0.1.0

### Minor Changes

- **Release:** Add `@e2e-dev/mobile-experimental`, an experimental iOS and Android engine that drives local devices without a separate daemon. For most projects, keep using `@e2e-dev/mobile`. ([#4274](https://github.com/e2e-inc/e2e/pull/4274))
  
  Its API can change in any release, so pin an exact version. See [the README](https://github.com/e2e-inc/e2e/tree/main/packages/mobile-experimental#readme) for what it supports.

### Patch Changes

- Fix what a run leaves behind on a physical Android device. `context.setAirplaneMode()` puts back whether Wi-Fi stays on in airplane mode, `context.setLocation()` no longer risks leaving a mocked location on the phone when its cleanup has to be retried, and `app.close()` leaves the work profile's copy of the app running. `context.setOrientation()` is also faster. ([#4816](https://github.com/e2e-inc/e2e/pull/4816))

- Fix a plugged-in Android phone locking itself during a slow step, which failed the test with `LOCATOR_NOT_FOUND` on the lock screen. The phone gets its own "Stay awake" setting back when the session ends, also after a killed run. Listing connected Android devices takes about half the time. ([#4903](https://github.com/e2e-inc/e2e/pull/4903))

- Fix an app crash on an `apksim:` device being reported only as no app running in the instance. The error now says that the app crashed, with the signal or exception and the path of apksim's crash report. ([#4668](https://github.com/e2e-inc/e2e/pull/4668))

- Fix `fill()` failing on `apksim:` devices, often with "another app came to the front". ([#4788](https://github.com/e2e-inc/e2e/pull/4788))

- Speed up targeted actions like `tap()` and post-action settle waits on resting `apksim:` screens in apps opened by the session. ([#4879](https://github.com/e2e-inc/e2e/pull/4879))

- Add `hover()` support on `apksim:` devices in apps opened by the session. ([#4895](https://github.com/e2e-inc/e2e/pull/4895))

- Fix `multiTap` on `apksim:` devices sending only some of its taps when the timeout is too short. It now fails before the first tap. ([#4878](https://github.com/e2e-inc/e2e/pull/4878))
  
  `press('Backspace')` also now fails when no text field has focus, and a popup that reaches past the screen edge no longer slows each screen read by 1 second.

- Fix `openApp` dropping a deep link on `apksim:` devices when the app was first opened with the same link. ([#4873](https://github.com/e2e-inc/e2e/pull/4873))
  
  Opening an app right after installing it is faster, and relaunching or closing an app that hangs no longer uses up the whole timeout.

- Wait briefly for an app's first visible content before a cold `app.open()` returns on `apksim:` devices. ([#4897](https://github.com/e2e-inc/e2e/pull/4897))
  
  Immediate snapshots and settle checks after a cold launch no longer see an empty wrapper screen before React Native or app views mount.

- Fix `launchArguments` on `apksim:` devices rejecting object-form 64-bit integers and string arrays, as well as `--el`, `--ed`, `--esn`, `--eu`, `--ecn`, and array/ArrayList intent extra flags. ([#4906](https://github.com/e2e-inc/e2e/pull/4906))

- Fix `setOrientation()` on `apksim:` devices returning before the app finished laying out for the new orientation. ([#4867](https://github.com/e2e-inc/e2e/pull/4867))
  
  Reads and taps right after it could use positions or text from before the turn.

- Fix React Native `testID`s, roles, headings, hints, and checked or selected state missing on `apksim:` devices, and rows scrolled out of a list counting as visible. ([#4668](https://github.com/e2e-inc/e2e/pull/4668))
  
  The engine now reads an app it opens there the way it does on a device. A screen with a WebView crashes the app on apksim since this change, because apksim has no WebView for an app started this way.

- Fix `fill()` refusing `sensitive` text and password fields with `UNSUPPORTED_CAPABILITY` on `apksim:` devices, and failing on text longer than a field's `maxLength`. ([#4668](https://github.com/e2e-inc/e2e/pull/4668))
  
  A fill now sets the text inside the app, where apksim logs nothing. A field that refuses text set that way still gets it typed through apksim, which can write it to its crash report. `sensitive` text and password fields never go that way.

- Fix screen reads on `apksim:` devices returning an incomplete screen while the app is updating its UI. ([#4901](https://github.com/e2e-inc/e2e/pull/4901))

- Fix times shifted by the time zone of your machine in Android's date and time dialogs on `apksim:` devices. The app now runs in UTC there, which is the only zone apksim gives its Java side. ([#4668](https://github.com/e2e-inc/e2e/pull/4668))

- Speed up `screen.keyboard.type()` on `apksim:` devices by removing a redundant readback wait of up to 1 second, and return immediately on empty text. ([#4868](https://github.com/e2e-inc/e2e/pull/4868))

- Fix `apksim:` errors that only said the app ended. They now say when apksim could not start the app, when the app stopped responding (ANR), or when it crashed without a crash report. ([#4884](https://github.com/e2e-inc/e2e/pull/4884))

- Fix a tap, swipe, or fill right after `context.setAppearance()` acting while the screen is still redrawing. ([#4871](https://github.com/e2e-inc/e2e/pull/4871))

- Fix `screen.back()` on Android firing before the previous action's screen transition finishes. ([#4831](https://github.com/e2e-inc/e2e/pull/4831))

- Prefer booted phones and tablets over booted TVs when `device` is not set and more devices are booted than the run needs. In CI, ambiguous extra booted devices still fail with `INVALID_CONFIG`. ([#4874](https://github.com/e2e-inc/e2e/pull/4874))

- Speed up `check()` and `uncheck()` on Android phones and emulators when the control takes a moment to update. ([#4891](https://github.com/e2e-inc/e2e/pull/4891))

- Improve `e2e doctor` for Android: warn when emulator hardware acceleration is unavailable, fail when the emulator for a stopped virtual device is not installed or a device does not report its API level, and reject directories, App Bundles, and unreadable or non-ZIP files in `app.appPath`. ([#4860](https://github.com/e2e-inc/e2e/pull/4860))

- Improve Android emulator boot reliability, diagnostics, and automatic selection. ([#4840](https://github.com/e2e-inc/e2e/pull/4840))
  
  - Retry transient ADB disconnects while waiting for an emulator to boot instead of terminating it.
  - Keep emulator boot logs on crash or timeout and include their tail lines and acceleration or disk-space hints in the error.
  - Read the Android version from stopped AVDs so automatic selection picks the newest API level first, and support `path.rel` AVD paths.
  - Treat `CI=false` and `CI=0` as non-headless when booting emulators.

- Fix `app.install()` on Android emulators and devices to reject App Bundles, non-APK archives, and corrupt files with `INVALID_ARGUMENT` before uninstalling on `reinstall: true`. ([#4863](https://github.com/e2e-inc/e2e/pull/4863))
  
  Also add actionable hints for common Android install failures including ABI mismatch, missing splits, unsupported SDK version, insufficient storage, missing signing certificates, and damaged APKs.

- Speed up `screen.keyboard.type()` and key-based `fill()` on Android text fields with a large maximum length, release screenshot bitmaps promptly, and avoid blocking scroll events while settling on older Android versions. ([#4825](https://github.com/e2e-inc/e2e/pull/4825))

- Fix `screen.scrollTo()` and directional `screen.swipe()` on Android dismissing an open dialog or dropdown popup. ([#4896](https://github.com/e2e-inc/e2e/pull/4896))

- Fix Android `context.setPermission()` and `app.open({ permissions })` leaving group sibling permissions granted on `deny` and `reset` (`contacts`, `location`, `motion`, `photos`, and `media-library`), without widening `grant`. ([#4880](https://github.com/e2e-inc/e2e/pull/4880))

- Fix vertical `scrollTo()` edge detection on Android screens with nested equal-area scroll containers where `scrollTo()` could miss the edge. ([#4900](https://github.com/e2e-inc/e2e/pull/4900))

- Speed up restoring and cleaning up saved Android app state (`context.storage.set()`, `test.setup` sessions, and `launch(..., { storage })`). ([#4869](https://github.com/e2e-inc/e2e/pull/4869))

- Fix `context.unlock()` on Android resolving while the lock screen still covers the app. ([#4859](https://github.com/e2e-inc/e2e/pull/4859))

- Fix `context.home()` and `context.pressButton()` failing with `ACTION_FAILED` right after a tap on a physical iPhone or iPad, and `context.setOrientation()` returning there before the screen has turned. A `context.alert()`, a tap, or a `screen.viewport()` that follows a rotation no longer acts on the old orientation. ([#4798](https://github.com/e2e-inc/e2e/pull/4798))

- Fix `context.foregroundApp()` naming the app that `app.close()` had just ended on a physical iPhone or iPad. It now fails with `APP_NOT_OPEN`, as it does on a simulator. ([#4678](https://github.com/e2e-inc/e2e/pull/4678))

- Fix `screen.navigate()` into a closed app on a physical iPhone or iPad. The app now starts with the link, so it reports the link as its initial URL instead of getting it after it started. ([#4678](https://github.com/e2e-inc/e2e/pull/4678))

- Fix `doubleTap()`, `dblclick()`, and `tap({ count })` landing one tap too few on a physical iPhone or iPad. Every tap now lands, about 120 ms after the one before, so a double tap recognizer that waits 200 ms for the second tap counts it. A count that can take longer than the call's timeout fails before the first tap and says how long, so raise `timeout` for it. ([#4678](https://github.com/e2e-inc/e2e/pull/4678))

- Add `context.setPermission(permission, 'reset')` on a physical iPhone or iPad, so the app asks for the permission again. ([#4875](https://github.com/e2e-inc/e2e/pull/4875))
  
  ```ts
  await context.setPermission('microphone', 'reset');
  await app.open();
  ```
  
  It works for `camera`, `microphone`, `photos`, `contacts`, `calendar`, `reminders`, `location`, and `media-library`. Calls a physical device does not support, such as `grant`, `shake()`, or `setLocale()`, now fail with the reason.

- Speed up taps after a pushed screen on physical iPhones and iPads, and hold `screen.tapAt()` and `screen.swipe({ from, to })` there until a sheet that just came in takes touches, as on iOS simulators. ([#4853](https://github.com/e2e-inc/e2e/pull/4853))

- Fix `screen.startRecording()` failing with `UNSUPPORTED_CAPABILITY` on a physical iPhone or iPad. The recording is an MP4 of the device's screen, and `video` in the config now records there too. ([#4678](https://github.com/e2e-inc/e2e/pull/4678))

- Return `INVALID_ARGUMENT` instead of rejecting when non-finite numeric arguments or `NaN` timeouts are passed to the native mobile driver. ([#4819](https://github.com/e2e-inc/e2e/pull/4819))

- Fix integer overflow on Android when a view reports extreme coordinates such as `Int.MAX_VALUE` with a negative scrolled offset. ([#4805](https://github.com/e2e-inc/e2e/pull/4805))

- Fix text typed on Android losing characters in fields that pass the focus on once they are full, such as the boxes of a one-time code. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix `screen.keyboard.dismiss()` on Android returning before the keyboard of a field that takes the focus by itself came up. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))
  
  The keyboard then opened after the call and took the next `screen.back()`.

- Fix `screen.keyboard.dismiss()` on Android waiting about 1.8 seconds when no keyboard is up and the screen shows a text field that nobody is in. ([#4807](https://github.com/e2e-inc/e2e/pull/4807))

- Fix `dragTo()` on Android leaving a list row one place short of the row it was dropped on. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix taps on Android taking over a second longer each while an animation that never ends is on the screen. ([#4688](https://github.com/e2e-inc/e2e/pull/4688))

- Speed up `fill()` on Android by reading the screen fewer times before the text is set. ([#4877](https://github.com/e2e-inc/e2e/pull/4877))

- Fix `app.open()` failing with "did not come to the front" on Android when another app, such as Settings, opened a page over the app just after it started. An app that is still running is now brought forward once more. ([#4876](https://github.com/e2e-inc/e2e/pull/4876))

- Fix `app.open()` hanging until the test timed out on Android when another app took the front back right after it, as Settings does when a link has just opened one of its pages. The app is brought forward again after two seconds. ([#4682](https://github.com/e2e-inc/e2e/pull/4682))

- Fix taps and swipes on Android starting the Home or Recents gesture when a node reaches the bottom edge of a screen with gesture navigation, which could leave a busy emulator stuck with no app in front. ([#4747](https://github.com/e2e-inc/e2e/pull/4747))
  
  A tap now lands on the part of the node above the gesture strip, and a swipe starts above it. A node that lies wholly in the strip is scrolled out of it first, and refused when nothing scrolls it. `screen.swipe({ from, to })` fails with `ACTION_FAILED` when `from` is in the strip, while `screen.tapAt()` still taps there. Needs Android 12 or later.

- Speed up Android screen snapshots on screens with many views. ([#4887](https://github.com/e2e-inc/e2e/pull/4887))

- Fix three cases of Android input reaching the wrong target. ([#4787](https://github.com/e2e-inc/e2e/pull/4787))
  
  - `tap({ count })` stops when its call is cancelled or times out. A count that can take longer than the timeout fails before the first tap, so raise `timeout` for it.
  - `fill()` fails when the focus moves to another field before the text is in. Before, the other field got the text, and the call could still succeed.
  - `context.alert()` fails when another alert takes the place of the one it was answering. Before, it could answer the new one.

- Fix a tap on an Android notification that just came in doing nothing. Android drops touches on a notification for its first 700 ms, so the tap waits for that. ([#4682](https://github.com/e2e-inc/e2e/pull/4682))

- Fix `setOrientation()` on Android returning while the screen was still turning. ([#4797](https://github.com/e2e-inc/e2e/pull/4797))
  
  Reads right after it could miss an element or get a position off the screen, so `expect(locator).toBeVisible()` could fail.

- Fix memory growing in long Android sessions that poll locators, for example with `expect(locator).toBeVisible()`. Each located node kept the position of every view on its screen in memory, for up to 2,048 nodes. ([#4793](https://github.com/e2e-inc/e2e/pull/4793))

- Fix a brief USB disconnect of an Android phone failing the rest of the test and losing its video. A call now waits up to 5 seconds, within its own timeout, for the phone to come back. Input that may have reached the phone before the disconnect is never sent twice. A video that was recording when the phone disconnected ends there. ([#4839](https://github.com/e2e-inc/e2e/pull/4839))

- Speed up Android snapshots, retry a video stop whose interrupt never reached the recorder, and keep timeouts and cancellation working while a remote ADB host name resolves. ([#4790](https://github.com/e2e-inc/e2e/pull/4790))

- Fix missing or non-positive Android and apksim display density producing non-finite coordinates in `dp` mode. ([#4806](https://github.com/e2e-inc/e2e/pull/4806))

- Fix locators finding nothing of the app a test opened while a link has put Safari, Settings, or another app in front of it on iOS. The app stays listed as hidden elements, so `expect(locator).toHaveText()` can read what it showed as it left. A locator matches them only where the app in front has no match, `getByRole` matches none of them as it matches no hidden element, and an action on one fails with `ACTION_FAILED` and names the app. ([#4682](https://github.com/e2e-inc/e2e/pull/4682))

- Fix locators finding nothing of the app while a system alert, such as a permission prompt, covers it on an iOS simulator. The app stays listed under the alert, as on a physical iPhone, and its elements take no tap until the alert is answered. ([#4682](https://github.com/e2e-inc/e2e/pull/4682))

- Fix `screen.back()` doing nothing on iOS when it runs right after an alert was answered or while a screen is still coming in. It now waits for the back button to take a tap, as `tap()` does. ([#4682](https://github.com/e2e-inc/e2e/pull/4682))

- Fix `File name too long` when opening a session on a device with a very long ID or ADB server host name. ([#4885](https://github.com/e2e-inc/e2e/pull/4885))

- Fix fallback tap aiming returning an empty or undersized sliver when the uncovered center of a clipped element is smaller than the minimum tap size. ([#4811](https://github.com/e2e-inc/e2e/pull/4811))

- Update `fold()`, `pressRemote()`, `foldTools()`, `tvTools()`, and `app.command`/`app.readyUrl` migration messages to accurately describe supported devices and services config. ([#4861](https://github.com/e2e-inc/e2e/pull/4861))

- Fix `context.alert('dismiss')` failing with `ACTION_FAILED` on iOS while a confirmation dialog or an action sheet is up. A sheet that shows no cancel button is dismissed with a tap beside it, so none of its actions runs. A sheet with no cancel button and no room beside it is not dismissed: the call fails with `ACTION_FAILED` and says so. It fails too when another alert or a permission prompt takes the place of the sheet before it is dismissed, and leaves that one alone. ([#4682](https://github.com/e2e-inc/e2e/pull/4682))

- Fix mobile session disposal sometimes returning before the device session closes and temporary video files are removed. ([#4866](https://github.com/e2e-inc/e2e/pull/4866))

- Fix mobile session cleanup stopping after the first failed app clear instead of scrubbing remaining dirty apps. ([#4852](https://github.com/e2e-inc/e2e/pull/4852))

- Fix integer overflow in Android gesture-strip bounds when the display height is negative or the strip inset exceeds the display height. ([#4803](https://github.com/e2e-inc/e2e/pull/4803))

- Fix locators finding nothing of the browser an app opens inside itself on a physical iPhone, such as a sign in session or `SFSafariViewController`. Its page and its Done or Cancel button are listed over the app, and a tap reaches them. ([#4682](https://github.com/e2e-inc/e2e/pull/4682))

- Fix `fill()` on an iOS simulator failing with "the field kept the text it had" for a text of one character that is the field's placeholder, such as `0` in a quantity field whose placeholder is `0`. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix `fill()` on an iOS simulator typing into another text field that lies over the one it was called on. Where two fields overlap, the text goes to the field that the locator found, and the fill fails when a tap does not give that field the focus. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix `fill()` on an iOS simulator failing when the app formats the text into the words of the field's placeholder. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))
  
  `toHaveValue()` reads that text right after the fill.

- Speed up restoring and clearing saved app state on iOS simulators for apps with several preference files. ([#4886](https://github.com/e2e-inc/e2e/pull/4886))

- Fix iOS tap aiming landing on a second overlapping scroll view when the first scroll view covers the element's center. ([#4808](https://github.com/e2e-inc/e2e/pull/4808))

- Fix taps on an iOS simulator taking up to 3 seconds each while a UIKit animation that repeats is running, and up to 400 ms longer each beside any other animation that never ends. ([#4688](https://github.com/e2e-inc/e2e/pull/4688))

- Fix a tap or drag on an iOS simulator leaving a finger down on the screen when the simulator did not take the lift in time. The lift is now sent once more. ([#4791](https://github.com/e2e-inc/e2e/pull/4791))

- Fix locators finding nothing visible of the app for a moment after a system alert was answered on a physical iPhone. A tap on a system alert and `context.alert()` return once the app is in front again. ([#4682](https://github.com/e2e-inc/e2e/pull/4682))

- Fix `screen.back()` on a physical iPhone or iPad leaving the outer screen when a nested navigator shows a navigation bar of its own. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix `screen.keyboard.type()` of a short code on a physical iPhone going on with the runner's keys after the app closed the keyboard on one of its characters. The call now fails there and says how many characters were typed, as it does for any other text. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix `fill()` on a physical iPhone failing with "the field kept the text it had" and leaving a mix of the old and the new text in a field that its keyboard covers. When the focusing tap puts the caret inside the old text, `fill()` now selects what the backspaces left while the keyboard is away. Where it still cannot, the failure says to scroll the field out from under its keyboard first. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix `fill()` on a physical iPhone tapping beside a scroller to select the old text of a field that the scroller cuts off. The four taps went to the middle of the field, which was on whatever is next to the scroller. They now go to the part of the field that shows. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix `screen.keyboard.dismiss()` on a physical iPhone or iPad failing in React Native apps with "this screen has no way to hide the keyboard", and returning before a keyboard that was still on its way up. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix typing on a physical iPhone or iPad going on after the app closed the keyboard partway through a text. `fill()` and `screen.keyboard.type()` now fail and say how many characters were typed, which they leave out for a `sensitive` text. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix typing on a physical iPhone or iPad closing the app's keyboard for a moment and losing characters, as in the boxes of a one-time code. A text of up to 20 taps is typed with the keys of the on-screen keyboard, about 0.28 s for each tap, and `fill()` selects old text of more than four characters to erase it with one key. A longer text, and one with a letter where iOS would correct it, is typed as before. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix `fill()` on a physical iPhone emptying a field and typing its text a second time when the app shows the text as the words of the field's placeholder, such as `john smith` in a field that formats it into its placeholder `John Smith`. The fill passed, and took a few seconds longer. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix `fill()` on a physical iPhone or iPad failing when the app formats the text into the words of the field's placeholder. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix a video with `videoTouches` on a physical iPhone marking every key of a `sensitive` fill, so that the marks spelled the secret. The keys of such a text are now tapped without a mark, and are left to the runner where Xcode can only tap in a way that the test log records. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix a `sensitive` fill on a physical iPhone typing the rest of its text into the next field when the app handed the focus on at a key that the runner typed. The runner now types such a text one character at a time and looks where the focus is before each, and the fill fails once another field has it. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Fix `fill()` on a physical iPhone passing with typographic quotes or a full stop in the field. iOS rewrites a straight quote and a double space when the keys on the screen type them, so a text such as `5'2"` or `3  4` is now compared with the field and typed once more by the runner when iOS changed it. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))

- Speed up `fill()` and `screen.keyboard.type()` on a physical iPhone or iPad by tapping consecutive on-screen keys 80 ms apart instead of about 280 ms. Secrets and text in password fields still go in one key at a time. ([#4794](https://github.com/e2e-inc/e2e/pull/4794))

- Fix slow screen reads on screens with thousands of elements: on Android when many of them take taps, and on iOS while a notification banner or a sign-in browser is over the app. ([#4795](https://github.com/e2e-inc/e2e/pull/4795))

- Speed up locator and custom selector resolution on large mobile trees. ([#4821](https://github.com/e2e-inc/e2e/pull/4821))

- Fix the raw driver's `setLocation` (`context.unstable_raw`) accepting out-of-range coordinates on apksim and iOS XCTest devices. ([#4857](https://github.com/e2e-inc/e2e/pull/4857))

- Fix actions on a control that stays in place waiting out the whole `transition` every time while something else on the screen moves in a loop. The first action after the loop starts still waits once, and the next ones go out right away. ([#4688](https://github.com/e2e-inc/e2e/pull/4688))

- Fix actions on a control that never stops moving, such as a button that glides back and forth or a text field that is pushed up and down, failing with `the element never stopped moving`. Once it has moved steadily for a second, the action goes to where the control is heading. `doubleTap()` and `tap({ count })` with more than one tap still wait for the control to hold still. ([#4688](https://github.com/e2e-inc/e2e/pull/4688))

- Fix a tap or a swipe that an iOS system alert blocks failing without a word about the alert. The failure has the alert's title and says to answer it with `context.alert('dismiss')` or `context.alert('accept')`. ([#4682](https://github.com/e2e-inc/e2e/pull/4682))

- Speed up reading large mobile accessibility snapshots. ([#4845](https://github.com/e2e-inc/e2e/pull/4845))

- Fix locators not finding the banner of a notification on iOS. The banner is listed over the app in front, and a tap on it opens the notification. ([#4682](https://github.com/e2e-inc/e2e/pull/4682))

- Improve mobile device discovery latency so a slow simulator, emulator, or device query does not delay or starve other devices on the same platform. ([#4842](https://github.com/e2e-inc/e2e/pull/4842))

- Fix a malformed reply from an Android device using unbounded memory. ([#4833](https://github.com/e2e-inc/e2e/pull/4833))

- Fix actions on an element found by its test ID failing or timing out when the element's own text keeps changing, such as a row with a counter or a timer. ([#4688](https://github.com/e2e-inc/e2e/pull/4688))

- Speed up multi-match `getByTestId` locator resolution on large mobile screens. ([#4864](https://github.com/e2e-inc/e2e/pull/4864))

- Fix `scrollTo()` dragging until its timeout on a list whose rows change by themselves, such as rows with a timer or a pulsing dot. ([#4688](https://github.com/e2e-inc/e2e/pull/4688))

- Fix element settling treating non-finite bounds as stationary instead of out of reach. ([#4810](https://github.com/e2e-inc/e2e/pull/4810))

- Fix taps timing out with "the element never stopped moving" instead of reporting a disabled, covered, or off-screen element under a short timeout. ([#4850](https://github.com/e2e-inc/e2e/pull/4850))

- Change Android session state `adb` lookup to check `ANDROID_HOME` before `ANDROID_SDK_ROOT`, matching the native driver. ([#4843](https://github.com/e2e-inc/e2e/pull/4843))

- Fix a sideways `swipe()` on a pager starting on a carousel, or another sideways scroller, that covers its centre. ([#4742](https://github.com/e2e-inc/e2e/pull/4742))
  
  On an element that scrolls sideways itself, the swipe now starts on the largest part that no such scroller covers, so it turns a pager with a carousel inside. On any other element it starts at the centre, as before.

- Fix a locator matching the buttons of a system alert that a tap just answered on an iOS simulator. A tap on a system alert returns once the alert is gone and the app is in front again, as `context.alert()` does. ([#4682](https://github.com/e2e-inc/e2e/pull/4682))

- Reject `intent:` and `content:` in `app.linkBase`, match display names case-insensitively in `app.isInstalled()`, and validate `context.setNetwork()` and `context.setClipboard()` arguments before sending commands. ([#4820](https://github.com/e2e-inc/e2e/pull/4820))

- Fail `context.isLocked()` with `UNSUPPORTED_CAPABILITY` on Apple TV and Android TV to match `lock()` and `unlock()`. ([#4822](https://github.com/e2e-inc/e2e/pull/4822))

- Speed up fill verification on large text fields. ([#4823](https://github.com/e2e-inc/e2e/pull/4823))

- Fix extra mobile contexts releasing their device before in-flight work finishes, and make subsequent launches wait until that device is free. ([#4844](https://github.com/e2e-inc/e2e/pull/4844))

- Fix `tap()` on Android pressing a view that lies over the node and takes no click itself, such as a bottom sheet that rests over a row, and landing on the panel of an open drawer when aimed at its dimmed backdrop. The covered node is now refused as covered, and the tap on the backdrop goes beside the panel. ([#4727](https://github.com/e2e-inc/e2e/pull/4727))

- Fix `tap()` on an iOS simulator landing on a scrolling panel that lies over the middle of a node, such as an open drawer over its dimmed backdrop. The tap now goes to the part of the node beside the panel. ([#4727](https://github.com/e2e-inc/e2e/pull/4727))

- Fix `boundingBox()` on iOS reporting the whole frame of a node that the edge of the screen cuts off. It now reports the part that is on the screen, as on Android. ([#4727](https://github.com/e2e-inc/e2e/pull/4727))

- Fix `tap()` on a checkbox whose label holds a link opening the link. The tap now goes to the box of the checkbox when it has one beside its label. ([#4727](https://github.com/e2e-inc/e2e/pull/4727))

- Fix `tap()` and the other touch actions on an iOS simulator pressing what lies on top of a covered node, such as a sheet or a modal backdrop over a button, and missing a node that its parent cuts off. A covered node is now refused as covered, and a cut-off node takes the touch on the part that shows. In landscape and on the home screen, a covered node still takes the tap. ([#4727](https://github.com/e2e-inc/e2e/pull/4727))

- Fix `isVisible()` and `toBeHidden()` on an iOS simulator reading a node as visible when a view around it cuts it off whole, such as a box below the bottom edge of a frame that clips what is in it. Such a node now reads as hidden, except in landscape and on the home screen. ([#4727](https://github.com/e2e-inc/e2e/pull/4727))

- Fix `tap()` and the other touch actions on an iOS simulator refusing a node that the edge of the screen or of its list cuts off, with "is off screen" or "is covered where a tap would land". ([#4727](https://github.com/e2e-inc/e2e/pull/4727))
  
  The touch now lands on the part of the node that shows, when that part is at least 8 points wide and 8 points tall. A thinner sliver still reads as visible, and a touch on it is refused as before, with nothing sent.

- Speed up `clear()` and `fill()` over old text on a physical iPhone or iPad by selecting and deleting it in one step. A password field keeps the keyboard open while it is emptied that way. It still closes for a moment when backspaces have to erase the text, as in a field under the keyboard. ([#4862](https://github.com/e2e-inc/e2e/pull/4862))

- Fix `tap()` and the other touch actions on an iPhone or iPad pressing what lies on top of a covered node, such as a sheet, a modal backdrop or the panel of an open drawer, and missing a node that its parent cuts off. As on a simulator, a covered node is now refused as covered, a cut-off node takes the touch on the part that shows, and a node that a view cuts off whole reads as hidden. In landscape and on the home screen, a covered node still takes the tap and a node that is cut off whole still reads as visible. ([#4727](https://github.com/e2e-inc/e2e/pull/4727))

- Fix `tap()` and the other touch actions on an iPhone or iPad refusing a node that the edge of the screen or of its list cuts off, with "something covers the element". The touch now lands on the part of the node that shows, when that part is at least 8 points wide and 8 points tall. A thinner sliver still reads as visible, and a touch on it is refused as off screen or as covered, with nothing sent. ([#4727](https://github.com/e2e-inc/e2e/pull/4727))

- Fix `tap()` on a physical iPhone pressing a bar that SwiftUI pins over the bottom of a list with `safeAreaInset`, instead of the node under it. The tap is now refused as covered with `ACTION_FAILED`, and a node that is only partly under the bar takes the tap on the part that shows. ([#4763](https://github.com/e2e-inc/e2e/pull/4763))

- Fix `scrollUntilVisible()` on an iPhone or iPad scrolling past its target. The list coasted on after each step and moved further than its own height, so a row could go by between two reads. A swipe of 800 ms or longer now slows to a stop, as on a simulator, and the list rests where it was dragged. ([#4727](https://github.com/e2e-inc/e2e/pull/4727))

- Fix `tap()` and the other touch actions on an iPhone or iPad missing the items of the system share sheet. Their frames were read from the corner of the sheet, so a tap on Copy landed above the sheet and dismissed it. The items now read where they show. ([#4727](https://github.com/e2e-inc/e2e/pull/4727))

- Fix `tap()` on an iOS simulator pressing a view that accessibility does not list when it lies over the node, such as a bar that SwiftUI pins over the bottom of a list. The tap is now refused as covered, except in landscape and on the home screen. ([#4727](https://github.com/e2e-inc/e2e/pull/4727))

- Fix `tap()` and the other touch actions doing nothing on an iOS control that is wider than the part that takes the touch. A compact `UIDatePicker` stretched across its row now opens its calendar on simulators and iPhones, and a SwiftUI menu `Picker` in a form now opens its menu on an iPhone. ([#4755](https://github.com/e2e-inc/e2e/pull/4755))

- Speed up actions and `scrollTo()` on physical iPhones, iPads, and Android phones. After a screen change, they now go ahead once the screen stops moving, as on simulators and emulators, instead of waiting out `transition`. ([#4792](https://github.com/e2e-inc/e2e/pull/4792))
