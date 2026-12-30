# Changelog

All notable changes to the Artificum desktop application. Versions follow `vMAJOR.MINOR.PATCH`.

The authoritative current release, byte count and SHA-256 are published at <https://artificumhub.com/api/release/setup>. GitHub release notes are historical documentation and may lag behind the manifest.

## Windows v1.2.1 - 2026-12-30

- Add Traditional Chinese labels to supported exported reports.
- Flag more mismatches in Office drafts, including status changes across records and unsupported quantities.
- Adjust the floating assistant's expand and collapse animation on high-refresh displays.
- Keep device replies separate from document saves. Saving a draft still requires confirmation.

[Release notes and SHA-256](releases/windows-v1.2.1.md) | [Download](https://artificumhub.com/download/)

## Windows v1.2.0 - 2026-12-29

- Combine CSV and Excel sheets and review rows with matching keys in an editable export.
- Switch display languages while retaining work in progress.
- Connect to a local Ollama model or opt in to Atlas for supported assistant tasks.
- Try the five-invoice export without signing in.

[Release notes and SHA-256](releases/windows-v1.2.0.md) | [Download](https://artificumhub.com/download/)

## Windows v1.1.0 - 2026-12-24

- The official Windows download now opens a per-user Setup installer. No manual archive extraction is required.
- Program files and local workspace data are stored separately. Uninstalling the app preserves workspace data.
- The native installer and the Microsoft Store package have distinct release channels. GitHub distributes release documentation and links to the official installer.

[Release notes and SHA-256](releases/windows-v1.1.0.md) | [Download](https://artificumhub.com/download/)

## Windows v1.0.17 - 2026-12-22

- Security update: removed development-only sign-in test bypasses from packaged Windows builds; email sign-in is required before entering the workspace.
- Stability fix: resolved a Microsoft .NET Framework message on exit.
- Store launcher fix: verifies the bundled local models and version marker on first launch, repairs a missing or truncated bundled model, and does not reinitialize models on repeat launches.

[Current release manifest](https://artificumhub.com/api/release/setup) · [Official Windows download](https://artificumhub.com/download/)

## Windows v1.0.15 - 2026-12-21

- Email sign-in now offers a new code when the previous one expires.
- An incorrect verification code is selected for replacement automatically, and more pasted code formats are accepted.

Historical entry. Current release manifest: <https://artificumhub.com/api/release/setup>

## Windows v1.0.14 - 2026-12-21

- Switch between Staff and Build workflow with less delay and a single active highlight.
- Improved email session saving on Windows and fixed a stalled Pro price display.
- Open Subscription from your profile and Referrals from Settings.

Historical entry. Current release manifest: <https://artificumhub.com/api/release/setup>

## Earlier releases

These historical entries use a different version sequence. Check the [current manifest](https://artificumhub.com/api/release/setup) before installing.

## v1.0.35 - 2026-12-13

### Changed
- The desktop app is now free to download. Pro is an optional one-time purchase made inside
  the app; there is no subscription and no automatic renewal.
- Checkout now uses one "去支付" / "Continue to payment" button followed by a dedicated payment
  method page. The first purchase screen no longer shows two payment buttons with the same
  error message.
- The purchase window and settings were simplified: common settings are separated from the
  full settings list, and the purchase screen follows the lighter plan-card layout.
- The website is now an introduction and download channel only. Web checkout is removed;
  `/checkout` redirects to `/download`.
- Added a Microsoft Store MSIX build channel in addition to the direct download.

### Fixed
- Fixed the desktop payment API being blocked by Cloudflare.
- Fixed the purchase screen's payment entry so choosing Pro leads to the payment method page
  instead of showing the same provider error on both buttons.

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
- Machine-bound licence activation was introduced in this early build; current licensing is account-based and devices are managed in the app under Account and devices.
- In-app updater reading the signed release manifest.

## v1.0.10 — 2026-12-07

### Fixed
- Invoice ledger: duplicate rows are excluded from the ledger and listed on the "to review"
  sheet with a reference to the row they duplicate.

## v1.0.9 — 2026-12-06

### Added
- Meeting minutes: decisions, topics and an action list with owner, due date and status.
