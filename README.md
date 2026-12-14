### Hi, I'm Antoine 👋

Senior Software Engineer at [@NoRedInk](https://github.com/NoRedInk), working mostly on the backend in **Haskell**, **Ruby** and **Rust**, and on the frontend in **Elm**. I like building stuff and typed functional programming.

Before that, I built iOS apps in **Swift**.

#### ⚓ Écluse: my main project, in production since 2017

[**Écluse**](https://ecluse.ovh) tells drivers around Saint-Malo when the bridge over the lock of the [Rance tidal power station](https://en.wikipedia.org/wiki/Rance_Tidal_Power_Station) will lift, and how long it takes to cross the dam right now. Forecasts account for the tide, maintenance works and prefectural decrees.
[App Store](https://apps.apple.com/fr/app/%C3%A9cluse/id1243391144) (4.2★, 43 ratings) · [Google Play](https://play.google.com/store/apps/details?id=com.adauguet.ecluse) · source is private, happy to walk through it.

<p>
  <img src="img/ecluse-now.jpg" width="220" alt="Écluse: whether the bridge may lift now, with live travel times across the dam">
  <img src="img/ecluse-forecasts.png" width="220" alt="Écluse: hourly forecasts of bridge lifts, with low tide hints">
  <img src="img/ecluse-info.png" width="220" alt="Écluse: data sources and the travel time measurement points">
</p>

| Component | Stack |
| --- | --- |
| **Backend** (2025–) | **Rust**: axum, sqlx + PostgreSQL, Redis, tokio. Rewrite of the Go backend, shipped in 2025 |
| Backend (2018–2025) | **Go**: Gin, PostgreSQL, Redis, Google Maps |
| Tide predictions | Harmonic analysis of Saint-Malo's tide (constituent tables ported from UTide), calibrated on [SHOM REFMAR](https://data.shom.fr) tide gauge data |
| Decree watcher | Daily scan of the prefecture's official gazette (PDF → `pdftotext`) to flag decrees that change the lock's service |
| Travel times | Apple Maps Server API, both directions across the dam |
| Ops | Daily job: tide data, decrees, App Store / Google Play reviews |
| iOS app | Swift |
| Android app | Kotlin |
| Admin | Elm |

#### 🕐 Timezone Clock: a Zoom App

[**zoom-timezone-clock**](https://github.com/adauguet/zoom-timezone-clock) stamps each participant's local time on their own video, so a meeting across time zones shows who is starting their day and who should be in bed. Built with Elm and the Zoom Apps Layers API, served from Cloudflare Workers, and [published on the Zoom Marketplace](https://timezoneclock.app).

#### 📇 CoRépertoire

[**notebook**](https://github.com/adauguet/notebook): a shared address book where everyone maintains their own contact details and their contacts' address books update automatically (2020–2021).

- **API**: Haskell (Scotty), PostgreSQL, Redis
- **Web app**: Elm
- **CardDAV server**: Go, syncing contacts into the iPhone's native Contacts app
- **Mobile apps**: Swift (SwiftUI), Kotlin (Jetpack Compose)

#### 📦 Published Elm packages

- [**elm-pbkdf2**](https://package.elm-lang.org/packages/adauguet/elm-pbkdf2/latest/): PBKDF2 key derivation (RFC 2898) in pure Elm
- [**elm-spanned-string**](https://package.elm-lang.org/packages/adauguet/elm-spanned-string/latest/): split a string into highlighted and plain spans, e.g. to bold search matches

#### 🛠 Side projects

- [**math-quiz**](https://github.com/adauguet/math-quiz): multiplication-table practice app, full-stack Elm with [Lamdera](https://lamdera.com)
- [**lamdera-google-maps**](https://github.com/adauguet/lamdera-google-maps): Google Maps in Elm through Web Components ([live demo](https://lamdera-google-maps.lamdera.app/))
- [**elm-sql-parser**](https://github.com/adauguet/elm-sql-parser): SQL parser built on a Pratt parser
- [**elm-minesweeper**](https://github.com/adauguet/elm-minesweeper): the classic game ([play it](https://adauguet.github.io/elm-minesweeper))
- [**advent-of-code**](https://github.com/adauguet/advent-of-code): Advent of Code solutions in Elm

#### 🤝 Open source contributions

- [exercism/swift](https://github.com/exercism/swift/pulls?q=is%3Apr+author%3Aadauguet+is%3Amerged): fixes to exercise instructions (merged)
- [emersion/go-webdav#236](https://github.com/emersion/go-webdav/pull/236): serve `DAV:principal-URL` on CalDAV/CardDAV principals (Go, in review)
