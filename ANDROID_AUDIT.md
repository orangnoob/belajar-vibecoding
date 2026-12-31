# Android Conversion Audit — Vibe Academy

## Source inventory

- Repository source: `Vibecoding.html` (single-file HTML application).
- The source contains inline CSS and one JavaScript application bundle; no additional source assets or backend configuration are present in the repository.
- The HTML source is copied verbatim to `Android/app/src/main/assets/index.html`; the original root file remains unchanged.

## Feature inventory

The source currently defines:
- 3 learning modules and 6 lessons.
- 12 assessment questions, with answer validation, scoring, elapsed-time tracking, best-score tracking, per-question explanations, and incorrect-answer filtering.
- Lab Prompt with goal/platform/tone/detail controls, technical constraints, acceptance criteria, edge-case toggles, plan-first option, random example, reset, prompt preview, clarity score, and copy action.
- 15 glossary entries with search and links to related lessons.
- Learning progress, checkpoint answers, release checklist, reset confirmation, and local persistence through `localStorage` key `vibe-academy-v1`.
- Responsive layouts, in-page navigation, keyboard focus styles, reduced-motion handling, toast feedback, code examples, and copy-to-clipboard actions.

## Android integration decisions

- Kotlin `ComponentActivity` hosts the original HTML through AndroidX `WebViewAssetLoader` at a secure local HTTPS origin. This preserves the existing HTML/CSS/JavaScript rather than reimplementing features in native UI.
- JavaScript and DOM storage are enabled for the existing interactive app. The secure local HTTPS origin also supports browser APIs that require a secure context, including the Clipboard API.
- HTTP(S) navigation outside the reserved local asset host is handed to an external browser; the bundled local site stays inside the app. Direct file/content access from WebView is disabled.
- The app requests INTERNET for the existing Google Fonts resources. Core learning content is bundled locally and loads without a web server.
- The source HTML is not rewritten as part of this conversion.

## Verification still required

A successful Android build confirms packaging and compilation, not complete runtime parity. Device/emulator testing is still required for WebView storage, clipboard, timers, responsive layout, and external links. Any future change to the root `Vibecoding.html` must also be copied to the Android asset.
