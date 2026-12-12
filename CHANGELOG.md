# Changelog

All notable changes to the Artificum desktop application. Versions follow `vMAJOR.MINOR.PATCH`.

## v1.0.27 - 2026-12-12

### Changed
- Interface wording, translations and the in-app guide were revised across the 16 interface
  languages. Application behaviour, file formats and licence terms are unchanged.
- v1.0.26 was an internal build and was not published.

## v1.0.25 - 2026-12-10

### Changed
- The default model is now DeepSeek Chat (`https://api.deepseek.com`). DeepSeek signs up
  worldwide with an email address, so a fresh install outside China produces documents on the
  first run without editing settings. The Zhipu GLM-4-Flash preset is still there, second in
  the provider list.
- Checkout is PayPal only. Cards still work: PayPal processes them in an embedded frame on the
  checkout page. The Waffo payment webhook has been removed from the site.

### Fixed
- Provider presets are ordered international-first, so the default and the list agree.

## v1.0.13 — 2026-12-09

### Changed
- First-run setup now follows the interface language in all 16 languages. Previously any
  language other than English fell back to the Chinese dialog, which sent German, Japanese,
  French, Spanish and other users to providers that require a Chinese phone number.
- First-run setup offers four international providers with one-click sign-up buttons:
  OpenAI, DeepSeek, Groq and Z.ai. Chinese-side providers (Zhipu, DeepSeek China) are shown
  only when the interface language is Chinese.
- Composer example prompts are localised for 11 languages instead of English/Chinese only.

### Fixed
- Long German and Russian setup copy no longer clips; the dialog height now follows its
  content.

## v1.0.12 — 2026-12-09

### Added
- Bilingual delivery email (English + Chinese) with download link and activation steps.
- Chinese About, FAQ and install pages.
- First-run key guide with one-click sign-up to regional model providers.

## v1.0.11 — 2026-12-08

### Added
- Licence activation bound to one machine, reassignable once on request.
- In-app updater reading the signed release manifest.

## v1.0.10 — 2026-12-07

### Fixed
- Invoice ledger: duplicate rows are excluded from the ledger and listed on the "to review"
  sheet with a reference to the row they duplicate.

## v1.0.9 — 2026-12-06

### Added
- Meeting minutes: decisions, topics and an action list with owner, due date and status.