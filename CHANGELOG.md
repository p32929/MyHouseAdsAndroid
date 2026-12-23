# Changelog

What changed in each version of MyHouseAdsAndroid, newest first. 1.0.1 and 1.0.2 are dated by their GitHub releases; 2.0.0 has a tag (and the same number in `build.gradle.kts`) but no release, so it is dated by its tag.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Docs: README rewritten in plain English, with a share and support footer that follows light and dark theme, a join OpenStore row and a "You might also like" row of other apps. OpenStore links now use the new address, openstore.cc.cd.

## [2.0.0] - 2026-11-16

### Added

- Light and dark screenshots, a sample ads JSON file and a new sample app.
- Docs: a Sponsor button (Buy Me a Coffee) and a support section in the README.

### Changed

- Rewritten in Kotlin with a new Material 3 look that takes its colours from your app's theme, so it looks right in light and dark mode. Class and method names and the JSON format stay the same.
- Now uses AndroidX, needs Android 5.0 (API 21) or newer, and builds on JitPack with JDK 17.

### Fixed

- Status bar icons and padding in the sample app.
- Docs: a payment link and the contact email in the README pointed nowhere.

### Removed

- The Picasso image library is no longer needed.

## [1.0.2] - 2019-06-17

### Added

- Star ratings on the ads.

## [1.0.1] - 2019-06-16

### Added

- First version: a banner ad and a full-screen interstitial ad for your own apps, loaded from a JSON file you host, with placeholder images while they load and checks for missing data.
