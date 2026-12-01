# Changelog

Everything worth knowing about a release of Arandu Signature is recorded here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and
the versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

A published module version is immutable: Go serves it from the proxy forever, so
a release is corrected by another release and never by moving a tag.

## [Unreleased]

## [0.6.2] - 2026-12-01

### Changed

- The line may be set at 11 px. The floor of its font size was 12 px, so a
  footer that follows the family's small-screen type (12.5 px, and 11 px under
  360 px) could not get below 12 px without an `!important` of its own. The floor
  is 11 px now; the line still takes the size of its parent when that is larger,
  and a page that sets nothing gets the same 12 px or more as before.

## [0.6.1] - 2026-11-30

### Fixed

- Portuguese reads "Desenvolvido por … em …" again, as every product of the
  family and every hand-written line say; 0.6.0 had changed the second word to
  "com" (owner's decision, 30/11/2026). The other nine languages are unchanged.

## [0.6.0] - 2026-11-21

### Added

- The line speaks ten languages: French, English, Spanish, Portuguese (Brazil),
  German, Italian, Arabic, Chinese (simplified), Japanese and Russian. The
  constants `French`, `Spanish`, `German`, `Italian`, `Arabic`, `Chinese`,
  `Japanese` and `Russian` join `PortugueseBR` and `English`.
- `Language(tag)` maps a page's BCP 47 tag (`fr-CA`, `pt_BR`, `zh-Hans-CN`) to
  the language drawn; `Languages()` lists them; `Sentence(tag)` answers the
  text before, between and after the marks, with `RTL` and the `lang` tag.
- Arabic is drawn right to left (`dir="rtl"`) in the page, the e-mail table and
  the native widget. Every rendering carries a `dir` attribute.
- `native.Options.Lang` takes the screen's language tag; the About screen's
  "Version" label follows it.

### Changed

- Portuguese reads "Desenvolvido por … com …": the second word was "em".
- `Config.Lang`, `Props.Lang` and `EmailProps.Lang` take any language tag. A
  language the line has no words for, and traditional Chinese, is English, and
  `New` refuses only a tag that is not shaped like a BCP 47 tag. It used to
  refuse everything but `pt-BR` and `en`.
- A language with a closing word (Chinese, Japanese) draws it after the Arandu
  mark, and a piece of text that is empty draws no element.
- The `lang` attribute of the Chinese line is `zh-Hans`.

## [0.5.2] - 2026-11-19

### Changed

- The README names the licence's file after the module it configures,
  `config/signature.go`, as every section of an application's `config/` is.

## [0.5.1] - 2026-11-19

### Fixed

- `signature-license -domain` keeps every host when the flag is repeated. It
  was a plain string flag, so a second `-domain` replaced the first and the
  licence missed the site's main host. Each value may still list hosts
  separated by commas; hosts are lowercased and kept once.

### Changed

- The README places the licence constant in `config/partnership.go`, the
  project's own configuration, instead of `bootstrap/app.go`.

## [0.5.0] - 2026-11-17

### Added

- `Email(EmailProps)`, `EmailText(EmailProps)` and `EmailStyle()`: the line for
  an e-mail's foot. A table in inline styles, "Desenvolvido por", the HYZIS
  mark, "em" and the Arandu mark, each mark a link with alternative text and a
  fixed size, fetched as a PNG from the site's own origin (`EmailProps.Origin`).
  The stylesheet swaps the marks for their light counterparts in the dark theme
  (`prefers-color-scheme` and Outlook.com's `data-ogsc`) and stacks the four
  cells, centred, under 620 px. Off unless `Enabled` or licensed, as the web
  line is.
- Four view assets for it (`HyzisMailLightAsset`, `HyzisMailDarkAsset`,
  `AranduMailLightAsset`, `AranduMailDarkAsset`): the two marks rendered from
  the SVGs in the muted ink of a letter (`EmailInk`, `EmailInkDark`) at three
  times the size they are drawn at.

### Changed

- `Kyse` and `Email` read the licence and validate the configuration in one
  place. What `Kyse` draws does not change.

## [0.4.1] - 2026-11-15

### Changed

- Requires hesape v0.109.0 and framework v0.71.0.

## [0.4.0] - 2026-11-15

### Changed

- `Middleware` leaves a request alone when it carries `YPY-Request: true`, where
  it used to read the header of the old library, so a page fetched by the script
  is not rewritten and a whole page still gets its line back.
- Requires the releases that carry YPY, and the README and the package skill
  teach the wiring an application has today.

## [0.3.0] - 2026-11-02

### Added

- `native.LineProps` (an alias of `Options`) and its `Layout(c, *State)`: the
  line as a widget for any screen, centred across the room it is given and
  taking none when the project does not sign. The sign-in screen's foot is one
  place for it, the About screen another; the `Enabled` contract holds on both.
- Each mark announces itself ("HYZIS", "Arandu") as a pressable control.
- Tests: golden pictures of the line in both schemes at 390 dp, and a press on
  each mark opening its site within a 44 dp area.

### Changed

- The native half requires Ayra v0.9.1 (it was v0.2.0). Translucent ink now blends
  in sRGB, as the browser does.
- A mark answers a press within 44 dp each way (`TouchArea`), up from 40, and the
  line itself takes only its figures and 4 dp around them instead of a 40 dp
  box. `About` places its signature with `LineProps.Layout`.
- A mark drawn smaller than its 96 px source is resampled by area to the pixels it
  covers and laid on them one to one, so its edges are sharp on a plain screen
  and on a dense one; before, the compositor scaled it and dropped rows.

## [0.2.1] - 2026-11-01

### Added

- `Stylesheet()`, the line's `<link>` for a layout's `<head>`, and
  `Props.HeadStylesheet`, which draws the line without carrying its own link
  into the body. On a licensed project the middleware puts the link back in
  `<head>` when a page still signs but lost it.
- `Props.Size` (`SizeSmall`, `SizeLarge`) and the `--arandu-signature-scale`
  custom property for the marks' height on the web; `Options.Height` in the
  native package, the Arandu mark keeping its 17-to-20 proportion.
- `AboutProps.Back` and `AboutProps.Eyebrow`, for the app's own way back and
  small title, and `AboutProps.Placement` (`AtFoot`, the default, or
  `AfterContent`, centred right after the description). `Name` is optional
  when `Mark` already carries the wordmark.
- `OpenURL` opens the address through UIKit on iOS.

## [0.2.0] - 2026-11-01

### Added

- Partnership licences: `Config.License` and `Config.AppURL`, and
  `Options.License` and `Options.Host` in the native package. A licence HYZIS
  signs for the project's domain and term forces the signature on, ignoring
  `Enabled`; an invalid or expired one is logged and ignored. `Verify` reads
  one; `localhost` and loopback addresses match any licence.
- `Module.Middleware()`: on a licensed project, puts the line back before
  `</body>` on any whole HTML page that lacks its `data-arandu-signature`
  marker.
- `cmd/signature-license`: generates HYZIS's key (`-genkey`) and issues
  licences.

### Changed

- The line carries the `data-arandu-signature` marker, and its stylesheet
  keeps it visible against common hiding rules.

## [0.1.0] - 2026-11-01

### Added

- `signature.Kyse(Props)` and `signature.New(Config)`: the line "Desenvolvido
  por [HYZIS] em [Arandu]" for a Kyse layout, each mark a link to its site, in
  the surrounding ink, with its stylesheet and both marks registered as view
  assets. Off unless `Enabled`; Portuguese by default, English on request.
- `native.Line`, `native.About` and `native.OpenURL`: the same line for an Ayra
  app, with 40 dp mark targets, the About screen it belongs on, and opening the
  system browser on Android (ACTION_VIEW), in a browser build (js/wasm) and on
  the desktop. iOS draws the marks without a link for now.
