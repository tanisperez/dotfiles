---
name: expo-sdk-upgrade
description: Field notes from the Expo SDK upgrades already done in this workspace (54 → 57 and 57 → 58, on Foliato and Seqix): what actually broke, what did not, the traps when verifying, and the order of operations that worked. Use when bumping the Expo SDK of an app, planning an upgrade, or debugging something that broke right after one: "sube a SDK 59", "migra a la última SDK de Expo", "upgrade Expo".
---

# Expo SDK upgrades

Notes from real upgrades, not from the changelogs. Start from the most recent section: its
procedure is the one that last held. Record what the new upgrade hits as a new section at the end.

## SDK 54 → 57 (done on Foliato, 2026-09-06)

Foliato was the pilot. Everything below is what **actually happened**, not what the changelogs
promised, several widely-cited breaking changes turned out not to apply, and several things that
broke are in no changelog at all.

**RULES §1's SDK 54 pin is superseded for any app that wants Expo Go**: Expo Go now ships SDK 57. Apps
with custom native config (Foliato's `withPdfDocumentTypes`) never had Expo Go parity anyway.

### Target versions

| Package | SDK 54 | SDK 57 |
|---|---|---|
| `expo` | ~54.0.x | **~57.0.20** (see the Hermes floor below) |
| `react-native` | 0.81.x | 0.86.3 |
| `react` / `react-dom` | 19.1.0 | 19.2.3 |
| `expo-router` | ~6.0.x | **~57.0.19**, the package was renumbered to track the SDK; there is no 7.x on npm |
| `eslint-config-expo` | ~10.0.0 | **~57.0.2**, renumbered too, no longer on the 10.x line |
| `react-native-reanimated` / `react-native-worklets` | 4.1.x / 0.5.x | 4.5.1 / **0.10.1** |
| `typescript` | ~5.9.x | **~6.0.3** (a major, but it caused zero errors on Foliato) |
| `jest-expo` | ~54.0.0 | ~57.0.5 |
| `react-native-web` / `async-storage` | 0.21 / 2.2.0 | **unchanged** |

**Pin `expo` at ≥57.0.17.** SDK 56 made Hermes V1 the default engine and shipped a memory
regression triggered *by importing `react-native-reanimated`*, fixed in 57.0.9, with a second
startup regression fixed in 57.0.17. Every app here uses Reanimated.

### What actually broke

1. **`StyleSheet.absoluteFillObject` is gone** in RN 0.86, removed from both the typings and the
   runtime when the implementation moved to `StyleSheetExports.js`. `absoluteFill` is now a frozen
   plain object, so `...StyleSheet.absoluteFill` is an exact drop-in for spreading.
2. **`useColorScheme()` is no longer nullable and now returns `'unspecified'`** as a third value.
   Any `useColorScheme() ?? undefined` stops narrowing and leaks `'unspecified'` into a
   `'light' | 'dark'` parameter. Map it explicitly. This hits every app with a light/dark theme.
3. **`eslint-config-expo@57` enables `react-hooks/set-state-in-effect`** (eslint-plugin-react-hooks
   v6). It flags the extremely common "reset derived state when the input changes" effect, 13
   sites in Foliato, all pre-existing and working. The fix is React's documented
   *adjust-state-during-render* pattern: compare against a previous-value state in the render body,
   and leave the effect holding only the external work (the async call, the timer, the parent
   notification). Where nothing but the input wrote the state, delete the state and compute it
   during render. **Budget real time for this**, it is a behavioural refactor, not a lint tweak,
   and no amount of `tsc`/jest proves it did not regress a screen.
4. **`react-native-worklets` 0.10 touches its native module at import time** (`loadUnpackers` on an
   undefined module) and throws under jest. Anything that transitively imports Reanimated, for
   Foliato, `react-native-sortables`, takes down the whole suite, even specs that only exercise
   pure helpers. **Reanimated's own `mock.js` is not the workaround**: it re-imports the real index
   and hits the identical chain. Stub the *importing library* instead, the same way icon sets are
   already stubbed in `jest-setup.ts`.
5. **`expo install --fix` appends new config plugins to the END of `app.json`'s `plugins` array**,
   i.e. *after* the app's own `./plugins/*`. On Foliato it added `expo-font`, `expo-sharing` and
   `expo-status-bar`. Plugin order is applied order, move local plugins back to last so they keep
   overriding the generated native config.
6. **Installing in steps leaves the dependency tree incoherent.** After `expo install expo@^57`
   plus two `--fix` passes, `expo-modules-core` was nested under `node_modules/expo/` instead of
   hoisted, and `jest-expo`'s `setup.js` does a bare `require('expo-modules-core')`, **all 50
   suites failed with one root cause**. Finish with `rm -rf node_modules package-lock.json &&
   npm install`; keeping the lockfile reproduces the bad layout, because lockfile v3 encodes it.

### What did NOT break (don't pre-emptively "fix" these)

- **`@expo/vector-icons`**: the v14→v15 glyph rename/codepoint churn is real, but if the app is
  already on 15.x it is already absorbed. Check the installed version before planning work.
- **Expo Router's decoupling from React Navigation** (SDK 56) is a no-op for app code that never
  imported `@react-navigation/*` directly. Grep before reaching for the codemod.
- **The iOS 16.4 minimum** (SDK 56) is already satisfied by any app pinning `deploymentTarget:
  "16.4"` in `expo-build-properties`.
- **New Architecture** was already the default in SDK 54; if the app never set `newArchEnabled:
  false`, there is nothing to migrate.
- **React Compiler** is still opt-in in 57. Keep `experiments.reactCompiler: true`.
- **`expo-file-system/legacy`** still ships. What became fatal is the **root re-export**:
  `readAsStringAsync` imported from `'expo-file-system'` now *throws at runtime*, not warns. The
  explicit `/legacy` subpath is the supported path.
- **Metro's package-exports workaround is still required.** `unstable_enablePackageExports = false`
  was re-tested on 57 with the new `@expo/metro` layer and the failure reproduces verbatim:
  `TypeError: Cannot destructure property '__extends' of 'tslib.default' as it is undefined`,
  raised from the first module importing `pdf-lib`, killing the root render so the app never
  paints. Do not remove it in any app that bundles pdf-lib for web.

### Environment traps (cost more wall-clock than the SDK itself)

- **A clean `npm install` bumps `playwright` through its caret range**, and the new version demands
  a Chromium build that is not in `~/.cache/ms-playwright`. `make screenshots` dies with
  "Executable doesn't exist" until `npx playwright install chromium` runs again. Nobody re-runs
  `make install` after an SDK bump, do it deliberately.
- **`scripts/screenshot-devices.js`'s warm-up `page.goto` inherits Playwright's 30s default.** On
  slow hardware the first Metro compile after `--clear` exceeds it, and the sweep dies before
  taking a single shot. **Always compile the bundle first** (`curl` the `entry.bundle` URL, which
  has no timeout) and only then start the sweep.
- **That script leaks the browser when it fails**: `main()` catches, sets `process.exitCode`, and
  never calls `browser.close()`, so any failure becomes a process that lives forever at 0% CPU with
  Chromium attached. Never wait on its PID unbounded, always bound the wait.

### Always run `npm audit` after the upgrade

The dependency churn re-baselines the advisory list. On Foliato it surfaced a **HIGH** in
`pdfjs-dist` (GHSA-hq66-cqwq-w95j, arbitrary JS execution when opening a malicious PDF), fixed by
a non-major bump. Do that as its **own commit**, never inside the SDK jump, a viewer library's
internals are a separate axis of failure from the SDK.

### Debt this migration leaves for the next SDK

- `expo-file-system`'s `File.write()` is queued to become **async** (its changelog's "Unpublished"
  section). Sync `file.write(bytes)` still works on 57.
- `@expo/vector-icons` is announced for deprecation in favour of per-family
  `@react-native-vector-icons/*`, with a codemod. Not forced in 57.
- Android `predictiveBackGestureEnabled` and `Modal`'s `statusBarTranslucent` both deserve a
  re-look now that edge-to-edge is mandatory, but neither is verifiable off-device.

### Order of operations that worked

1. Commit a green baseline and tag it. Record the exact test/suite counts, that number is the
   success criterion, and "still compiles" is not one.
2. `npx expo install expo@^57.0.17`, then `npx expo install --fix` until it reports nothing.
3. `rm -rf node_modules package-lock.json && npm install` (see breakage 6).
4. `npx expo-doctor@latest`, it passed 21/21 on Foliato even while jest was fully red, so treat it
   as necessary, never sufficient.
5. `tsc` → lint → jest, in that order. Commit here: this is a working SDK 57 without the lint
   refactor, and it is the checkpoint worth bisecting back to.
6. The `set-state-in-effect` refactor as its own commit.
7. A single-device web sweep (RULES §12's `SCREENSHOT_DEVICE=<one>`), never the full matrix.
8. **A device pass is still required**, because steps 1–7 prove it compiles, type-checks and renders on
   web. They prove nothing about native: the new architecture, the Reanimated/worklets bump and any
   WebView-hosted content are all invisible to them.

## SDK 57 → 58 (done on Foliato, 2026-10-30)

Same procedure as SDK 54 → 57, and it held: baseline tag, `npx expo install expo@^58.0.0 --fix`, then
`rm -rf node_modules package-lock.json && npm install`. The first `--fix` died on an ERESOLVE
against the old tree (`@expo/ui` peer of expo-router 58); the clean install is what resolves it.
`--fix` also writes `"expo": "^58.0.0"`: put it back to a tilde on the installed patch.

Versions it landed on: RN 0.88.1, React 19.3.0, expo-router ~58.0.28, reanimated 4.7.1, worklets
0.13.0, gesture-handler ~3.3.0 (a major), react-native-webview 14.0.1 (a major), jest 30,
eslint-config-expo ~58.0.4. TypeScript unchanged. Node must be 22.13+, 24.3+ or 26+.

### What actually broke

1. **The web page stopped hydrating, silently.** Expo Router 58 hands `+html.tsx` the bundle
   `<script>` tags, the CSS and react-native-web's stylesheet through `useServerDocumentContext()`
   (`headNodes`, `bodyNodes`, `htmlAttributes`, `bodyAttributes`). A custom `+html.tsx` that only
   renders `<body>{children}</body>` serves a perfectly prerendered page with no script: it looks
   right, no button works, and no console says why. Every app here has a custom `+html.tsx`.
2. **`unstable_enablePackageExports = false` no longer builds.** SDK 58 packages publish subpaths
   only through "exports" (`@expo/log-box/LogBox`, `expo/dom/global`). Turn exports back on and
   fix whatever the global switch was protecting at the specific request instead (for pdf-lib:
   resolve `tslib` to its CJS build only when the origin is a pdf-lib package).
3. **`InteractionManager` is removed** from `react-native`. `requestIdleCallback` /
   `cancelIdleCallback` are the replacement and are typed globals.
4. **`File.write()` is async.** `writeSync()` is the drop-in for the old behavior.
5. **react-native-webview 14.0.1's typings make every prop `never`**: the class is declared
   `WebView<P = undefined>` and `WebViewProps & undefined` is `never` (13.x had `P = {}`). Pass the
   argument explicitly, `useRef<WebView<object>>` and `<WebView<object> ...>`.
6. **A package with an `import`/`require` exports map can land in the bundle TWICE** once exports
   are on: `import 'pkg'` resolves to its ES build, while a deep `pkg/cjs/...` path (or a `require`)
   stays in CJS. Two copies of the same classes, and `instanceof` between them fails. Foliato hit it
   with `@cantoo/pdf-lib` (signing a protected PDF failed on the phone only, jest maps everything to
   CJS). Pin such a package to one build in `resolveRequest`, and check the bundle Expo Go loads
   (`curl` its manifest's `launchAsset.url`, `grep` the module paths) rather than trusting jest.
7. **Playwright's Chromium again** (the SDK 54 → 57 trap): the clean install bumped it, run
   `npx playwright install chromium`.

Seqix (2026-12-07) hit three more:

8. **`expo-iap` 4.x does not build on SDK 58**: the Android library fails on AGP 9 with
   `Unresolved reference 'BuildConfig'`. `expo install --fix` leaves it alone because it is not an
   Expo package. Move to `expo-iap` 6.x (ChessCounter already ran it). The app's wrapper needed no
   change, and a purchase owned on the account still restores. Only a native build shows this.
9. **`react-test-renderer` must match `react` exactly.** The clean install picked 19.3.1 for it
   against React 19.3.0 and npm stopped with ERESOLVE. Pin it to the exact React version, no caret.
10. **`requestIdleCallback` is not everywhere** (item 3): some web browsers (older Safari) and the
    jest environment lack it. Guard it and fall back to `setTimeout(run, 0)`, returning the
    matching cancel function:
    ```ts
    function afterIdle(run: () => void): () => void {
        if (typeof requestIdleCallback === 'function') {
            const id = requestIdleCallback(run);
            return () => cancelIdleCallback(id);
        }
        const id = setTimeout(run, 0);
        return () => clearTimeout(id);
    }
    ```

### Traps for verifying it

- **Web routes are async by default now**, so a module a tool screen imports no longer loads at
  the root. "The home screen renders" proves nothing about a library only a tool uses: open that
  screen and use it.
- **Never `pkill -f` the dev server by a pattern that also appears in your own command line**
  (`pkill -f "expo start --web --port 8084"` inside a command that later runs `expo start ...
  --port 8084` kills the shell running it). Use `fuser -k <port>/tcp`.

### What did NOT break

- Jest 30: same suite and test counts, nothing to change.
- `react-native-sortables`' jest mock (SDK 54 → 57 breakage 4) was kept, not re-tested.
- The new `SceneDelegate`: prebuild generates one subclassing `ExpoAppSceneDelegate`, which
  forwards cold-start `connectionOptions.urlContexts` and warm `openURLContexts`, so "Open with"
  is structurally fine. Only TestFlight proves it.
- Android: R8 was already on for Foliato; local config plugins applied unchanged.
- `npm audit`: nothing actionable, only build tooling (`zod` inside `@expo/cli`, `deepmerge`),
  and npm's "fix" is a downgrade to SDK 51.
