# Expo + React Native — Shared Working Rules

Single source of truth for how we build **every** Expo + React Native app in this workspace
(`~/dev/seqix` and every future app). Each project's `AGENTS.md` (or `CLAUDE.md` in projects not yet
migrated) imports this file with `@~/.claude/expo/RULES.md`, so app-specific files only need to describe
what is unique to that app — everything general lives here.

**When a rule below is genuinely app-specific in practice, the app's own `AGENTS.md` (or `CLAUDE.md`) overrides it.**
Otherwise, treat these as binding defaults.

---

## 1. Expo SDK & version alignment

- **Pin Expo SDK 54.** SDK 54 has full **Expo Go** parity on iOS and Android, which is how we test
  on real devices without a custom dev client. Do not bump the SDK without an explicit decision.
- **Add/upgrade dependencies with `npx expo install <pkg>`, never `npm install <pkg>@x`.** `expo
  install` picks the version aligned with the installed SDK. Hand-picking versions is the #1 source
  of native inconsistencies (mismatched `react-native`, `reanimated`, `worklets`, etc.).
- **Audio: use `expo-audio`, never `expo-av`** (`expo-av` is removed/deprecated).
- Baseline stack: **React 19** + **React Compiler** (`experiments.reactCompiler: true`),
  `react-native` 0.81.x, `expo-router` v6. Keep the whole Expo dependency set on the SDK-54 line.
- **Read the exact versioned docs before writing code:** <https://docs.expo.dev/versions/v54.0.0/>.
  Expo changes fast — do not rely on memory of older APIs. This is what each repo's `AGENTS.md` pins.

## 2. Project structure & tooling

Standard `src/` layout (add folders only when an app needs them):

```
src/
├── app/          # expo-router routes; _layout.tsx root Stack; +html.tsx web shell
├── components/    # presentational + interactive components
├── hooks/         # stateful stores and state machines
├── lib/           # platform integrations; native-only modules get a .web.ts stub
├── constants/     # static registries / config
├── data/          # typed data objects (optional, per app)
└── i18n/          # translations.ts + index.ts
```

- **Path aliases** (`tsconfig.json`): `@/*` → `./src/*`, `@/assets/*` → `./assets/*`.
- **TypeScript `strict`**, `extends "expo/tsconfig.base"`.
- **Web output `static`**; experiments `typedRoutes` + `reactCompiler`.
- **Identity convention:** bundle id `codes.tanis.<app>`, EAS owner `tanis-team`.
- **Isolate native-only modules behind a `.web.ts` stub** so the native module never enters the web
  bundle. Metro resolves `foo.web.ts` for web and `foo.ts` for native automatically (pattern:
  `lib/iap.ts` + `lib/iap.web.ts` in seqix). Anything that `require()`s a native module that has no
  web implementation (IAP, some audio paths) must follow this.

## 3. Multi-device responsive design (CSS-first)

We **always** build multi-device apps. Priority order when designing: **mobile app first → mobile
web → desktop / large screens.** But the goal is a **100% responsive** app that adapts to
everything, driven by `@media` queries — not separate layouts.

- **On web, all responsive rules are real CSS `@media` in `src/app/+html.tsx`**, targeting `#id`
  selectors. Give the element an `id` prop (RNW maps it to the HTML `id`), then style `#id` in the
  `<style>` block. `#id` has specificity 100, beating RNW's generated class rules (010) — no
  `!important` needed — and it's injected before any JS runs, so **zero layout flash**.
- **Never use JavaScript to detect window width and switch styles on web.** That causes hydration
  flashes. RNW 0.21 **silently ignores `@media` inside `StyleSheet.create`** — don't put it there.
- **Never apply inline styles on web for properties CSS handles** — inline styles have specificity
  1000 and override the CSS. Guard native-only inline styles with `Platform.OS !== 'web'`.
- **Native** (iOS/Android) has no CSS layer. Use `useWindowDimensions()` + an `isTablet` flag when a
  breakpoint is needed; keep it `false` on web so it never competes with CSS:
  ```ts
  // Always false on web — CSS in +html.tsx handles responsive sizing there.
  const isTablet = Platform.OS !== 'web' && width >= 600;
  ```
  `width >= 600` covers iPad Mini 6 (744pt) and excludes large phones (430pt).
- **Never hard-code pixel sizes.** Prefer flexbox + percentages + `aspectRatio`, which resolve
  identically at static-prerender, hydration, and on native (`web.output: "static"` prerenders HTML
  in Node where `window` is absent — JS-computed pixel sizes bake a wrong value and then jump).

## 4. Safe areas (mandatory on every screen)

- Every screen must respect device safe areas via **`react-native-safe-area-context`**. This is
  essential for consistent margins across all views.
- **Left and right insets count too**, not just top and bottom. A portrait-locked phone app never
  saw them, but since iOS 27 every app is resizable and the iPhone Duo's inner display ignores the
  portrait lock, so landscape (and the camera cutout's side inset) reaches every app. Add
  `insets.left`/`insets.right` on each screen's root; where the root's background would show as a
  strip beside full-bleed content (a dark document viewer), put them on the content area in that
  content's own colour instead (Foliato's `viewer.tsx`).
- Read `useSafeAreaInsets()` and add the relevant inset to padding, gated behind
  `Platform.OS !== 'web'` (insets are zero on web, where CSS handles spacing). `expo-router/entry`
  already wraps the app in a `SafeAreaProvider`.
- This is **not** a violation of "no JS-computed sizing" — clearing the status bar / Dynamic Island
  / notch is an OS-level device-chrome measurement with no CSS/`@media` equivalent on native.
- **Inside a `presentation: 'modal'` screen, do NOT add `insets.top` blindly.** iOS presents the
  modal as a *page sheet* whose card already starts **below** the status bar, yet
  `useSafeAreaInsets()` still returns the **full-screen** `insets.top` (~44–59px). Adding it there
  double-pads and leaves a huge gap above the header. Android draws the modal edge-to-edge, so there
  `insets.top` **is** needed. Gate the **top** inset to Android in modals:
  ```ts
  paddingTop: (Platform.OS === 'android' ? insets.top : 0) + BASE
  ```
  `insets.bottom` **is** legitimate on both platforms inside the sheet (home indicator), so keep it.
- **The inset IS the margin — don't stack a decorative constant on top of it.** `insets.top`
  already measures the status bar / notch / Dynamic Island. Adding another 24–36px on top leaves
  the first element floating far below the device chrome; it reads as a layout mistake, not as
  breathing room. Add at most ~8px, and only when the element needs to clear a neighbouring
  control. The same applies to `insets.bottom` and the home indicator.

## 5. i18n (mandatory)

- **All user-facing text goes through i18n. Never hard-code a display string.**
- Reactive hook `useStrings()` reads a `language` preference (`'auto'` follows the device locale via
  `expo-localization`), so changing the language re-renders the UI. `getStrings(lang)` is the pure
  variant for tests and non-React code. `src/i18n/index.ts` also exports `LANGUAGES` (the picker
  list) and a default static `t`.
- **Always use `useStrings()` in components** — the static `t` won't react to a language change.
- **Keep the language table in the app's `AGENTS.md` (or `CLAUDE.md`) and `README.md` in sync** whenever you add or
  remove a language (one entry in `translations.ts`, one in `LANGUAGES`, update both tables).
- **Declare `CFBundleLocalizations` en `app.json → ios.infoPlist`** con todos los códigos de idioma
  soportados. El App Store lee los idiomas del bundle nativo (carpetas `.lproj`), no del código JS.
  Como la i18n es puramente JS, sin `CFBundleLocalizations` la sección "Idiomas" del App Store solo
  muestra `en` aunque la app soporte 9 lenguas. Actualiza este array cada vez que añadas o elimines
  un idioma:
  ```json
  "infoPlist": {
      "CFBundleLocalizations": ["es", "en", "fr", "de", "pt", "ja", "zh", "ko", "ru"]
  }
  ```

## 6. Icons & assets (SVG-first)

- **App icons are authored as SVG** in `assets/`, compiled to PNG per platform with **`make icon`**
  (requires `rsvg-convert`). One SVG source produces every size the platforms need:
  - `icon.svg` → iOS `icon.png` (1024) + `favicon.png` (64)
  - Android adaptive: `icon-android-foreground.svg` / `-background.svg` / `-monochrome.svg` (1024)
  - `splash-icon.png` (512) — transparent, composites over `expo-splash-screen`'s `backgroundColor`
- Any generated per-platform asset (icons, splash, etc.) should be regenerable from an SVG source
  via a Makefile target — never hand-edit the PNGs.
- **Web gotcha:** `@expo/vector-icons` fonts must be injected as `@font-face` in `+html.tsx`
  (pointing at fonts under `public/`). Without the static injection, iOS/Safari renders empty boxes
  because `expo-font`'s runtime injection lands too late.

## 7. Buttons & interactivity (mandatory)

- **No exceptions: every button/pressable in the app ALWAYS has both an `onPress`/onClick handler
  AND a `:hover` effect on web.** Add an `:active` (pressed) state too. A button that does nothing on
  hover (web) or has no press handler is a bug, not a style choice — treat it as incomplete.
- Hover/active styling is web-only CSS in `+html.tsx` on the button's `#id` (applied before JS →
  no flash). Native gets its press feedback from the `Pressable`/touchable itself.
- **Native-first form controls, themed web fallback.** For interactive controls (selects, pickers,
  date/time inputs…), prefer the **platform-native control on iOS/Android** — it inherits the OS
  affordances, wheels/sheets, accessibility and dark mode for free — and use the **native web
  control (`<select>`, `<input>`) styled with CSS** on web (RNW can't reach a form control's chrome
  via style props, so theme it via `#id` in `+html.tsx`). **Don't hand-roll a cross-platform widget
  out of `Pressable`s** to fake one control everywhere: it drifts from each platform's conventions
  and loses native behaviour. Pattern: `LanguagePicker` (seqix) — web `<select>` (`#lang-select`
  CSS), Android inline dropdown, iOS row → bottom-sheet wheel. Same idea as the `.web.ts` split in
  §2: one component, per-platform implementation.

## 8. Code style

- **UTF-8, 4-space indent, LF line endings.** The canonical `.editorconfig`:
  ```ini
  [*]
  indent_style = space
  indent_size = 4
  line_ending = lf
  charset = utf-8
  trim_trailing_whitespace = true
  insert_final_newline = true

  [*.md]
  trim_trailing_whitespace = false

  [Makefile]
  indent_style = tab
  ```
- **Prettier** (`.prettierrc`): 4-space indent, single quotes, semicolons, `trailingComma: "all"`,
  `printWidth: 100`. `.prettierignore` excludes `node_modules/`, `dist/`, `.expo/`, `assets/`.
- **ESLint** via `eslint-config-expo` (`expo lint`).

## 9. Testing (test everything testable)

- **Every new feature or behaviour change ships with tests.** Preset: **`jest-expo`** (`make test`).
  Specs live in `__tests__/` next to the code and are excluded from the app `tsc` (Babel
  transpiles them).
- **Prefer extracting logic into pure functions and unit-testing those.** It avoids the flakiness of
  rendering hooks under React 19's strict `act()`. Keep hooks as thin orchestration over pure
  helpers (e.g. `normalizeEntries`/`insertScore`, `normalizeProgress`, `classifyMove`).
- **Native-only paths can't run under jest** (IAP via `expo-iap`, audio playback). Cover the
  underlying logic instead: the web stub, clamp/options/timing/theme helpers, i18n resolution, data
  validation, merge/sort logic.

## 10. Makefile (single entry point for every action)

Every app action is a Makefile target — this is the interface, not raw `npm`/`npx`. Standard set:

| Target | Purpose |
|---|---|
| `install` | `npm install` + `npx playwright install chromium` |
| `run` / `web` | Start the web app |
| `android` / `ios` | Start on emulator / simulator |
| `android-device` | Build a standalone release-signed APK + install on a USB device |
| `lint` / `lint-fix` | ESLint (+ auto-fix) |
| `format` | Prettier over `src/` and `scripts/` |
| `test` / `test-coverage` | Jest (+ coverage) |
| `build` | Export static web build |
| `build-android` / `build-ios` | Release AAB locally / EAS iOS build + submit |
| `icon` / `sounds` | Regenerate assets from source |
| `screenshots` | Visual-QA sweep (see §11) |
| `clean` | Remove build artifacts and cache |

- The Makefile is **tab-indented** (`.editorconfig` enforces this for `Makefile`).
- **Pin `JAVA_HOME` to JDK 21** with `:=` (not `?=`) so an sdkman-exported `JAVA_HOME` can't win:
  `export JAVA_HOME := $(HOME)/.sdkman/candidates/java/21.0.11-zulu`.

## 11. Screenshots QA target

`make screenshots` boots the web build and drives headless Chromium (Playwright) through the app at
every device size, writing PNGs under `screenshots/<device>/`. It starts/stops its own dev server.

**Canonical device matrix (13)** — keep this list in every app's `scripts/screenshot-devices.js`:

| Slug | Device | Viewport |
|---|---|---|
| `desktop` | Desktop | 1440×900 |
| `mobile-browser` | Mobile browser (generic) | 400×850 |
| `iphone-small` | iPhone SE | preset |
| `iphone-large` | iPhone 14 | preset |
| `iphone-largest` | iPhone 14 Pro Max | preset |
| `ipad-mini` | iPad Mini 6 | 744×1133 (the 600px breakpoint justifier) |
| `ipad` | iPad (gen 7) | preset |
| `ipad-pro` | iPad Pro 12.9″ | 1024×1366 (the 1024px breakpoint) |
| `android-small` | Galaxy S9+ | preset |
| `android-medium` | Pixel 5 | preset |
| `android-large` | Pixel 7 | preset |
| `android-tablet-7` | Android tablet 7″ | 600×960 |
| `android-tablet-10` | Galaxy Tab S4 | preset |

The sweep should cover every functional screen/scenario of the app across all 13 devices.

## 12. Heavy-targets policy

**Never run heavy Makefile goals on your own initiative** — only when the user explicitly asks for
it in that turn:

- `screenshots` (minutes-long, regenerates hundreds of PNGs, needs the dev server port free)
- `android-device` / `build-android` (prebuild + Gradle)
- `build-ios` / any EAS build (remote, billable)

**To verify a change, prefer lightweight checks:** `make test`, `make lint`, `npx tsc --noEmit`, or
`make run` + driving a single scenario with an ad-hoc Playwright script.

## 13. Docs & git

- **Keep `README.md` in sync** whenever a change affects how a developer builds, runs, tests, or
  ships the app (a new Makefile target, a new required local tool, a language-table change, a change
  to what `make screenshots` covers). Not every commit — but anything on that scale.
- End commit messages with the `Co-Authored-By: Claude ...` trailer.

## 14. Store listing text — never mention the sibling platform

- **Never write "available on Android/iOS" (or any reference to the other platform) inside any
  App Store Connect field** (`description`, `whats_new`/release notes, `subtitle`, `keywords`).
  This happened for real on Foliato 1.0.0: the ASO doc's `full_description` ended with a sentence
  like "disponible en Android e iOS" / "available on Android and iOS", written once to feed both
  App Store Connect and Google Play Console — pasting it verbatim into the iOS listing got that
  version rejected.
- Even split across the two per-store files §15 describes, when drafting the "available in N
  languages, light/dark mode, …" style closing sentence, keep it **platform-agnostic** — drop the
  "on Android and iOS" clause entirely rather than writing one sentence for both stores. Play
  doesn't reject for mentioning iOS, but keeping the copy identical across stores avoids
  re-introducing the Apple-unsafe version later.
- Applies to every future app in this workspace, not just Foliato — check any store-listing doc
  for this pattern before submitting a new app's first listing or an update.

## 15. Store listing docs — one file per store, not one shared file

- Keep ASO copy in **two separate files**, `doc/store-listing-app-store.md` and
  `doc/store-listing-google-play.md`, instead of a single combined doc. Each file holds only the
  fields that console actually has (App Store's `keywords`/`subtitle`/`promotional_text` don't
  exist in Play; Play's `short_description`/`full_description` aren't App Store fields), in that
  console's own field order, so copying a field into App Store Connect or Play Console is a direct
  copy-paste from the matching file with no risk of grabbing the wrong store's text or a field
  that store doesn't have.
- Originated on Foliato at the 1.1.0 listing update (splitting what had been a single
  `doc/store-listing.md`) — apply the same split to every app in this workspace, including new
  ones started from this boilerplate.
- Shared material that isn't a per-field copy block (the "where does each field go" operational
  notes, the keyword research writeup, the §14 platform-mention rule above) can stay in whichever
  of the two files makes more sense, or get its own third doc, per app's judgment — the two-file
  split is about the copy-paste blocks, not a ban on any shared prose.

## 16. Migrating SDK 54 → 57 (done on Foliato, 2026-09-06)

Foliato was the pilot. Everything below is what **actually happened**, not what the changelogs
promised — several widely-cited breaking changes turned out not to apply, and several things that
broke are in no changelog at all.

**§1's SDK 54 pin is superseded for any app that wants Expo Go**: Expo Go now ships SDK 57. Apps
with custom native config (Foliato's `withPdfDocumentTypes`) never had Expo Go parity anyway.

### Target versions

| Package | SDK 54 | SDK 57 |
|---|---|---|
| `expo` | ~54.0.x | **~57.0.20** (see the Hermes floor below) |
| `react-native` | 0.81.x | 0.86.3 |
| `react` / `react-dom` | 19.1.0 | 19.2.3 |
| `expo-router` | ~6.0.x | **~57.0.19** — the package was renumbered to track the SDK; there is no 7.x on npm |
| `eslint-config-expo` | ~10.0.0 | **~57.0.2** — renumbered too, no longer on the 10.x line |
| `react-native-reanimated` / `react-native-worklets` | 4.1.x / 0.5.x | 4.5.1 / **0.10.1** |
| `typescript` | ~5.9.x | **~6.0.3** (a major, but it caused zero errors on Foliato) |
| `jest-expo` | ~54.0.0 | ~57.0.5 |
| `react-native-web` / `async-storage` | 0.21 / 2.2.0 | **unchanged** |

**Pin `expo` at ≥57.0.17.** SDK 56 made Hermes V1 the default engine and shipped a memory
regression triggered *by importing `react-native-reanimated`* — fixed in 57.0.9, with a second
startup regression fixed in 57.0.17. Every app here uses Reanimated.

### What actually broke

1. **`StyleSheet.absoluteFillObject` is gone** in RN 0.86 — removed from both the typings and the
   runtime when the implementation moved to `StyleSheetExports.js`. `absoluteFill` is now a frozen
   plain object, so `...StyleSheet.absoluteFill` is an exact drop-in for spreading.
2. **`useColorScheme()` is no longer nullable and now returns `'unspecified'`** as a third value.
   Any `useColorScheme() ?? undefined` stops narrowing and leaks `'unspecified'` into a
   `'light' | 'dark'` parameter. Map it explicitly. This hits every app with a light/dark theme.
3. **`eslint-config-expo@57` enables `react-hooks/set-state-in-effect`** (eslint-plugin-react-hooks
   v6). It flags the extremely common "reset derived state when the input changes" effect — 13
   sites in Foliato, all pre-existing and working. The fix is React's documented
   *adjust-state-during-render* pattern: compare against a previous-value state in the render body,
   and leave the effect holding only the external work (the async call, the timer, the parent
   notification). Where nothing but the input wrote the state, delete the state and compute it
   during render. **Budget real time for this** — it is a behavioural refactor, not a lint tweak,
   and no amount of `tsc`/jest proves it did not regress a screen.
4. **`react-native-worklets` 0.10 touches its native module at import time** (`loadUnpackers` on an
   undefined module) and throws under jest. Anything that transitively imports Reanimated — for
   Foliato, `react-native-sortables` — takes down the whole suite, even specs that only exercise
   pure helpers. **Reanimated's own `mock.js` is not the workaround**: it re-imports the real index
   and hits the identical chain. Stub the *importing library* instead, the same way icon sets are
   already stubbed in `jest-setup.ts`.
5. **`expo install --fix` appends new config plugins to the END of `app.json`'s `plugins` array**,
   i.e. *after* the app's own `./plugins/*`. On Foliato it added `expo-font`, `expo-sharing` and
   `expo-status-bar`. Plugin order is applied order — move local plugins back to last so they keep
   overriding the generated native config.
6. **Installing in steps leaves the dependency tree incoherent.** After `expo install expo@^57`
   plus two `--fix` passes, `expo-modules-core` was nested under `node_modules/expo/` instead of
   hoisted, and `jest-expo`'s `setup.js` does a bare `require('expo-modules-core')` — **all 50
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
  `make install` after an SDK bump — do it deliberately.
- **`scripts/screenshot-devices.js`'s warm-up `page.goto` inherits Playwright's 30s default.** On
  slow hardware the first Metro compile after `--clear` exceeds it, and the sweep dies before
  taking a single shot. **Always compile the bundle first** (`curl` the `entry.bundle` URL, which
  has no timeout) and only then start the sweep.
- **That script leaks the browser when it fails**: `main()` catches, sets `process.exitCode`, and
  never calls `browser.close()`, so any failure becomes a process that lives forever at 0% CPU with
  Chromium attached. Never wait on its PID unbounded — always bound the wait.

### Always run `npm audit` after the upgrade

The dependency churn re-baselines the advisory list. On Foliato it surfaced a **HIGH** in
`pdfjs-dist` (GHSA-hq66-cqwq-w95j, arbitrary JS execution when opening a malicious PDF), fixed by
a non-major bump. Do that as its **own commit**, never inside the SDK jump — a viewer library's
internals are a separate axis of failure from the SDK.

### Debt this migration leaves for the next SDK

- `expo-file-system`'s `File.write()` is queued to become **async** (its changelog's "Unpublished"
  section). Sync `file.write(bytes)` still works on 57.
- `@expo/vector-icons` is announced for deprecation in favour of per-family
  `@react-native-vector-icons/*`, with a codemod. Not forced in 57.
- Android `predictiveBackGestureEnabled` and `Modal`'s `statusBarTranslucent` both deserve a
  re-look now that edge-to-edge is mandatory — but neither is verifiable off-device.

### Order of operations that worked

1. Commit a green baseline and tag it. Record the exact test/suite counts — that number is the
   success criterion, and "still compiles" is not one.
2. `npx expo install expo@^57.0.17`, then `npx expo install --fix` until it reports nothing.
3. `rm -rf node_modules package-lock.json && npm install` (see breakage 6).
4. `npx expo-doctor@latest` — it passed 21/21 on Foliato even while jest was fully red, so treat it
   as necessary, never sufficient.
5. `tsc` → lint → jest, in that order. Commit here: this is a working SDK 57 without the lint
   refactor, and it is the checkpoint worth bisecting back to.
6. The `set-state-in-effect` refactor as its own commit.
7. A single-device web sweep (§12's `SCREENSHOT_DEVICE=<one>`), never the full matrix.
8. **A device pass is still mandatory.** Steps 1–7 prove it compiles, type-checks and renders on
   web. They prove nothing about native: the new architecture, the Reanimated/worklets bump and any
   WebView-hosted content are all invisible to them.

## 17. Migrating SDK 57 → 58 (done on Foliato, 2026-10-30)

Same procedure as §16, and it held: baseline tag, `npx expo install expo@^58.0.0 --fix`, then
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
7. **Playwright's Chromium again** (§16's trap): the clean install bumped it, run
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
- `react-native-sortables`' jest mock (§16 breakage 4) was kept, not re-tested.
- The new `SceneDelegate`: prebuild generates one subclassing `ExpoAppSceneDelegate`, which
  forwards cold-start `connectionOptions.urlContexts` and warm `openURLContexts`, so "Open with"
  is structurally fine. Only TestFlight proves it.
- Android: R8 was already on for Foliato; local config plugins applied unchanged.
- `npm audit`: nothing actionable, only build tooling (`zod` inside `@expo/cli`, `deepmerge`),
  and npm's "fix" is a downgrade to SDK 51.
