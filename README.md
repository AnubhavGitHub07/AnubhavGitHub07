<!--
  GitHub Profile README — Anubhav Dwivedi
  Adaptive Xcode-style SwiftUI header (dark & light), active OneBusAway open-source
  contributions, featured iOS/full-stack projects, and technical stack.
-->

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/header-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/header-light.svg" />
  <img src="./assets/header-dark.svg" width="100%" alt="Anubhav.swift — Xcode editor and SwiftUI preview header for Anubhav Dwivedi" />
</picture>

</div>

<br />

Hi, I'm **Anubhav Dwivedi** — a 3rd-year B.Tech CSE student currently working as an **iOS Developer Intern**.

I primarily build native iOS applications using **Swift** and **SwiftUI**, while exploring **full-stack development and AI/ML**. I'm also an active open-source contributor at [**OneBusAway**](https://github.com/OneBusAway), working on improving iOS reliability, concurrency, and real-world public transit experiences.

<br />

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/mlh-winner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/mlh-winner-light.svg" />
  <img src="./assets/mlh-winner-dark.svg" width="100%" alt="MLH HackBase 2.0 (2026) — Hackathon Winner" />
</picture>

</div>

<br />

---

## Open-Source Contributions

### [OneBusAway](https://github.com/OneBusAway) — Real-Time Public Transit Platform (iOS)

> Actively contributing to [`onebusaway-ios`](https://github.com/OneBusAway/onebusaway-ios) and [`otpkit`](https://github.com/OneBusAway/otpkit) — diagnosing root-cause bugs, filing detailed issue reports, and shipping unit-tested fixes across UIKit/SwiftUI lifecycles, concurrency, WidgetKit, and GTFS transit scheduling.

`Swift` · `SwiftUI` · `UIKit` · `WidgetKit` · `CoreLocation` · `Swift Concurrency` · `Swift Testing / XCTest`

#### Selected Merged Pull Requests

| Repository | Pull Request | Engineering Focus |
| :--- | :--- | :--- |
| `onebusaway-ios` | [#1980](https://github.com/OneBusAway/onebusaway-ios/pull/1980) | Guarded `RootInterfaceSwap` against overlapping mid-session UIKit reloads using `NSMapTable` weak window tracking and 7 regression tests |
| `onebusaway-ios` | [#2007](https://github.com/OneBusAway/onebusaway-ios/pull/2007) | Unified shared `WidgetKinds` constants across targets and wired `ResolvedRegionPersister` to reload Control Center bookmark controls on region change |
| `onebusaway-ios` | [#2022](https://github.com/OneBusAway/onebusaway-ios/pull/2022) | Anchored `ScheduleForRoute` stop times to GTFS noon − 12h to fix DST ±1h shifts, overnight `>24h` trips, and midnight transition edge cases |
| `otpkit` | [#166](https://github.com/OneBusAway/otpkit/pull/166) | Refreshed stale `CLLocationManager` fixes with 30s freshness checks, concurrent caller coalescing, cancellation safety, and a reset-during-lookup guard |
| `otpkit` | [#167](https://github.com/OneBusAway/otpkit/pull/167) | Replaced misleading `"Current location"` fallback in `TripPlannerViewModel` with localized `"Choose starting point"` prompts across all 13 locales and added Swift Testing coverage |
| `otpkit` | [#168](https://github.com/OneBusAway/otpkit/pull/168) | Eliminated wall-clock timeout flakiness in `LocationManagerTests` concurrency and cancellation suites under stalled CI runners |

↳ **[Browse all my OneBusAway PRs (merged & open) →](https://github.com/search?q=org%3AOneBusAway+author%3AAnubhavGitHub07+is%3Apr&type=pullrequests)**

---

## Featured Projects

### TraverseVPN — Native iOS VPN Application

> End-to-end native iOS VPN engineering spanning tunnel connectivity, subscription infrastructure, and app reliability.

`Swift` · `SwiftUI` · `WireGuardKit` · `Network Extension` · `Firebase` · `RevenueCat`

- Engineered core VPN connection lifecycle and tunnel management using **WireGuardKit** and iOS **Network Extension**.
- Built subscription, entitlement, and paywall flows powered by **RevenueCat**.
- Integrated **Firebase** authentication, Firestore data sync, analytics, and crash reporting across native and backend services.
- Implemented attribution, deep linking, and stability improvements across the iOS client.

<br />

### SOLACE — AI-Powered Safety & Support App

> Native iOS app supporting women experiencing abuse through discreet SOS workflows, AI companionship, and legal guidance.

`Swift` · `SwiftUI` · `Python` · `FastAPI` · `MongoDB Atlas` · `Google Gemini`

- Built the native iOS experience in **Swift** and **SwiftUI** with a focus on discretion and accessibility.
- Implemented covert SOS triggering workflows powered by **image steganography**.
- Built an empathetic conversational AI companion and legal guidance pipeline using **Google Gemini** and **RAG** over **MongoDB Atlas**.
- Developed supporting backend APIs and retrieval services with **Python** and **FastAPI**.

---

## Technical Stack

| Domain | Technologies |
| :--- | :--- |
| **iOS & Apple** | `Swift` `SwiftUI` `UIKit` `WidgetKit` `CoreLocation` `WireGuardKit` `Network Extension` `XCTest` `Xcode` |
| **Frontend** | `React` `Next.js` `TypeScript` `JavaScript` `Tailwind CSS` `HTML/CSS` |
| **Backend** | `Python` `FastAPI` `Node.js` `Express.js` `REST APIs` |
| **Databases** | `Firebase` `Firestore` `MongoDB` `PostgreSQL` `MySQL` |
| **AI & Search** | `Google Gemini` `LLM APIs` `RAG` `MongoDB Vector Search` |
| **Tooling** | `Git` `GitHub` `Docker` `Postman` `CI/CD` |

---

## 👀 Got Something Interesting?

Always open to meaningful collaborations, open-source contributions, and conversations around software engineering.

**Looking to collaborate or have something interesting to discuss?**

📩 [Email Me](mailto:anubhavcodes7@gmail.com) · 💻 [GitHub](https://github.com/AnubhavGitHub07)
