# react-native-css — before/after captures

Device captures backing my open pull requests against
[nativewind/react-native-css](https://github.com/nativewind/react-native-css).

Each pair is shot on the same device, in the same run, differing only in the build of the
package under test.

## `images/3.1.0-rc.0/`

- **before** — the published `react-native-css@3.1.0-rc.0`, plus what my test app needs from
  my other patches to run: the `native` and `native-internal` subpath exports, PR 459,
  cascade-layer ranking, and a shim that compiles a class-qualified `:root` inert.
- **after** — the same app with my open pull requests applied.

Captured on an Android 16 emulator (API 36), 1140×2400 @ 480dpi. Every frame carries a
`build-probe marker=` line read off the device: `gallery-minimum` names the `before` build and
`absent` the `after` one, and the capture harness refuses a frame whose marker disagrees with
the variant it claims.

`pr-389-…-before.png` is cropped to the render error's header.

## `images/`

Pairs captured on `react-native-css@3.0.7`, against each pull request's earlier revision. They
stay so the earlier revisions of my evidence comments still render; each pull request's current
comment shows its `3.1.0-rc.0` pair, or says why it has none.

`pr-422-…-before.png` is cropped to its error surface — the stack frames below it carried
absolute paths from my working tree.

## `images/example-app/`

- **before** — the library's own example app, built against `main`: at the pull request's base, or, where its
  comment says so, at the `main` its head merges into.
- **after** — the same app built against the pull request's head, or against that `main` with the pull request
  merged in.

Release builds of the app, so each APK carries its own bundle. Captured on an Android 16 emulator (API 36),
1140×2400 @ 480dpi. Each run first proves which build the device holds — a property the fix changes, read off
the device's view tree, or the JavaScript bundle of the installed APK, compared byte for byte with the build's —
and refuses one that disagrees with the variant it claims.

A recording stacks the two sides' screen recordings, `before` on the left, each cut to the same window after one
trigger and played at 25 frames a second; its two source videos, cropped as the GIF is, are in
`captures/example-app/`.

## `images/example-app-ios/`

- **before** — the library's own example app, built against `main`.
- **after** — the same app built against `main` with the pull request merged in.

Release builds for an iPhone 12 Pro Max on iOS 27.0.1, made with Xcode 27.1, so both sides also carry what the
example needs to build and launch there: `expo` 57.0.31 and the UIKit scene life cycle. Each capture first reads
the installed app's build number off the device and refuses one that disagrees with the variant it claims. iOS
hands back a frame in Display P3 when it holds wide-colour content, so every frame is converted to sRGB through
its own profile before it is cropped.

## `images/issue-*`

An open issue's rule on the library's own example app: what the library draws, and below it what CSS says. `main` at
8511143, release build with React Native 0.86.3: an Android 16 emulator and an iPhone 12 Pro Max, iOS 27.2.1. The moving ones play at 25 frames a second.

| Issue | The rule | Screen |
| --- | --- | --- |
| [#512](https://github.com/nativewind/react-native-css/issues/512) | `@container (width > 10em)` | [Android](images/issue-512-container-em-bound.png) · [iOS](images/issue-512-container-em-bound-ios.png) |
| [#513](https://github.com/nativewind/react-native-css/issues/513) | `@container style(--theme: dark)` | [Android](images/issue-513-container-style-query.png) · [iOS](images/issue-513-container-style-query-ios.png) |
| [#514](https://github.com/nativewind/react-native-css/issues/514) | `@media (prefers-contrast: more)`, high-contrast text on (Android), Increase Contrast on (iOS) | [Android](images/issue-514-prefers-contrast.png) · [iOS](images/issue-514-prefers-contrast-ios.png) |
| [#515](https://github.com/nativewind/react-native-css/issues/515) | `@media (min-device-width: 1px)` | [Android](images/issue-515-device-width.png) · [iOS](images/issue-515-device-width-ios.png) |
| [#516](https://github.com/nativewind/react-native-css/issues/516) | `width: 50dvw` | [Android](images/issue-516-dynamic-viewport-width.png) · [iOS](images/issue-516-dynamic-viewport-width-ios.png) |
| [#518](https://github.com/nativewind/react-native-css/issues/518) | `margin: var(--space)` over `12px 48px` | [Android](images/issue-518-margin-through-variable.png) · [iOS](images/issue-518-margin-through-variable-ios.png) |
| [#519](https://github.com/nativewind/react-native-css/issues/519) | `aspect-ratio: 0 / 0` | [Android](images/issue-519-aspect-ratio-zero.png) · [iOS](images/issue-519-aspect-ratio-zero-ios.png) |
| [#520](https://github.com/nativewind/react-native-css/issues/520) | `color: hsla(var(--primary))` over `0 84.2% 60.2% / 60%` | [Android](images/issue-520-hsla-percentage-alpha.png) · [iOS](images/issue-520-hsla-percentage-alpha-ios.png) |
| [#521](https://github.com/nativewind/react-native-css/issues/521) | `.a, .b::wat { color: red }` | [Android](images/issue-521-unknown-pseudo-element.png) · [iOS](images/issue-521-unknown-pseudo-element-ios.png) |
| [#523](https://github.com/nativewind/react-native-css/issues/523) | `translate: var(--offset)` over `120px 1cap` | [Android](images/issue-523-partly-converted-variable.png) · [iOS](images/issue-523-partly-converted-variable-ios.png) |
| [#526](https://github.com/nativewind/react-native-css/issues/526) | `transition-timing-function: var(--steps)` over `steps(4)` | [Android](images/issue-526-steps-through-variable.gif) · [iOS](images/issue-526-steps-through-variable-ios.gif) |
| [#528](https://github.com/nativewind/react-native-css/issues/528) | `transition-property: var(--properties)` over `--brand, width` | [Android](images/issue-528-dashed-ident.gif) · [iOS](images/issue-528-dashed-ident-ios.gif) |
| [#529](https://github.com/nativewind/react-native-css/issues/529) | `flex-direction: var(--direction)` over `Row` | [Android](images/issue-529-keyword-case.png) · [iOS](images/issue-529-keyword-case-ios.png) |
| [#533](https://github.com/nativewind/react-native-css/issues/533) | `transition-property: var(--missing), height` | [Android](images/issue-533-unresolved-list-item.gif) · [iOS](images/issue-533-unresolved-list-item-ios.gif) |
| [#551](https://github.com/nativewind/react-native-css/issues/551) | `animation-iteration-count: var(--count)` over `2px` | [Android](images/issue-551-custom-property-unit.gif) · [iOS](images/issue-551-custom-property-unit-ios.gif) |
| [#552](https://github.com/nativewind/react-native-css/issues/552) | `border: var(--border)` over `6px, solid`, `border-inline-width: var(--width)` over `red` | [Android](images/issue-552-invalid-through-variable.png) · [iOS](images/issue-552-invalid-through-variable-ios.png) |
| [#553](https://github.com/nativewind/react-native-css/issues/553) | `transform: matrix(…)`, `transform: translate3d(…)` | [Android](images/issue-553-matrix-and-3d.png) · [iOS](images/issue-553-matrix-and-3d-ios.png) |
| [#596](https://github.com/nativewind/react-native-css/issues/596) | `border: 10px solid light-dark(…)`, in the dark scheme | [Android](images/issue-596-light-dark-border.png) · [iOS](images/issue-596-light-dark-border-ios.png) |
