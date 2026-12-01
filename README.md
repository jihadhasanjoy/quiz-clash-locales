# quiz-clash-locales

Translations and remote config for the Quiz Clash app
(jihadhasanjoy/QuizClash). Phones download them at launch, so texts, new
languages and ad settings change without an app release. Same layout as
medicine-reminder-locales.

**Two branches:** the store app's release builds read `main`; the test app
(`com.quizclash.app.test`) and every debug build read `dev`. Try changes on
`dev`, then merge to `main` to reach users.

## Files

| File | What |
|---|---|
| `locales/<code>.json` | App texts; `en` is the source, every key in every language |
| `languages.json` | Languages offered (`code`, `nativeName`, `rtl`, `script`: latin, indic, arabic, cjk) |
| `manifest.json` | Version and file hashes; rebuild after every change |
| `app-config.json` | Ad settings, ad units and update rules (below) |

After changing anything:

```sh
node scripts/validate.mjs && node scripts/validate-config.mjs && node scripts/build-manifest.mjs
```

A new language needs no app release: add `locales/<code>.json` and its
entry in `languages.json`. The app's own copy of the texts
(`src/core/i18n/locales` in the app) is the offline base; keep new keys in
both.

## app-config.json

| Field | Meaning |
|---|---|
| `adFreeTrialDays` | Days without ads after onboarding for a new player (0: none) |
| `rewardedAdFreeHours` | Hours without ads per watched video (0: no video offer) |
| `interstitial.enabled` | Full-screen ads between matches on or off |
| `interstitial.firstSession` | Allow them in the player's very first session |
| `interstitial.minMatches` | Matches between two full-screen ads (1–50) |
| `interstitial.minMinutes` | Minutes between two full-screen ads (0–240) |
| `interstitial.maxPerDay` | Most full-screen ads a day (0–100) |
| `interstitial.skipAfterLosses` | No ad after this many losses in a row (0: off) |
| `minVersion` | Older than this (`"1.2.0"` or `"1.2.0-7"`): update required |
| `latestVersion` | Older than this: a new version is offered |
| `storeUrlProd` | Store app: where Update now goes (keep `storeUrl` the same) |
| `storeUrlDev` | Test app: its Firebase App Distribution invite link |
| `bannerUnit`, `interstitialUnit`, `rewardedUnit` | AdMob units of the app's own account; empty: built-in or test ads |

Every field is optional; a missing one keeps the app's built-in value
(Firebase Remote Config, then the app's `.env`). Debug builds and the test
app always show Google's test ads. Ad units must belong to the AdMob
publisher in `scripts/validate-config.mjs` (`ADMOB_PUBLISHER`, the same as
the app's `.env`); the app ignores any other.
