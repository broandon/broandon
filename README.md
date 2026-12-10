<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img alt="Brandon M. Gonzalez. Senior iOS Engineer, Android, AI native. An iPhone lock screen receiving notifications from his apps." src="assets/hero-light.svg" width="100%">
</picture>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/broandon/)
[![Portfolio](https://img.shields.io/badge/inkwellcode.com-111111?style=for-the-badge&logo=safari&logoColor=white)](https://inkwellcode.com)
[![Email](https://img.shields.io/badge/Say_hi-E8532A?style=for-the-badge&logo=icloud&logoColor=white)](mailto:bxmg@icloud.com)

</div>

> [!TIP]
> **Recruiter TL;DR:** 7+ years of production iOS, native Android when the product needs it, and an AI native workflow that actually ships. 4+ years in regulated fintech. Open to remote senior mobile roles.

## `whoami`

```swift
struct Brandon: SeniorEngineer {
    let yearsShipping = ["iOS": 7, "regulatedFintech": 4, "android": 1]
    let stack: Set<Skill> = [.swiftUI, .uiKit, .swiftConcurrency, .kotlin, .jetpackCompose]
    let copilot = ClaudeCode(agents: .parallel, review: .everyChange)
    let languages: [Language] = [.english(.c2), .spanish(.native)]
    let base = Location.mexicoCityArea

    var status: Status { .openToRemote(.seniorMobile) }

    func build(_ idea: Idea) async throws -> App {
        try await idea
            .architected(.clean)
            .tested(with: .swiftTesting)
            .shipped(to: [.appStore, .googlePlay])
    }
}
```

I build apps that feel native down to the physics, without letting the architecture rot along the way. These days that means running a small fleet of Claude Code agents and reviewing every change they make, because "the AI did it" is not a commit message.

## 🗂 The résumé, but you can click it

<details>
<summary><b>🧑‍💻 Bilcom</b> · Senior Mobile Developer (iOS & Android), contractor · <i>08/2025 to now</i><br><sub>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;One engineer, two platforms, zero excuses.</sub></summary>

- Rebuilt **AlinaNutrisport** from UIKit to SwiftUI as the sole iOS engineer: ~1,000 active clients across 3 countries, with food scanning, workout generation, and meal planning
- Built the native **Android** versions of AlinaNutrisport and **Nutrimet** in Kotlin and Jetpack Compose, both live on Google Play at feature parity with iOS
- Shipped LLM features with the Anthropic, OpenAI, and Google APIs: structured output, tool use, and failure handling that degrades gracefully

</details>

<details>
<summary><b>🏦 Procesar (CONSAR)</b> · iOS Development Specialist · <i>06/2022 to 08/2025</i><br><sub>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The one where 70,000 people proved they were themselves from the couch.</sub></summary>

- Built the **biometric verification SDK** (selfie and contactless fingerprint, processed on device) used in eight AFORE pension apps, so 70,000+ AforeMovil users skip the branch visit
- Owned **email OTP authentication** end to end, from SDK API design to integration in Inbursa, Banorte, and AforeMovil
- Shipped App Store releases of all eight apps through Bitbucket Pipelines, helped migrate them from Storyboards to SwiftUI, and onboarded two engineers

</details>

<details>
<summary><b>🏧 Elaniin</b> · iOS Developer · <i>03/2021 to 06/2022</i><br><sub>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Asked for a redesign. Delivered a whole bank.</sub></summary>

- Rebuilt the **Banco Azul** (El Salvador) mobile banking app and shipped it to production in seven months, after the scope grew from a UI refresh to a full rebuild
- Authentication, transactions, and account management in programmatic UIKit, with MVVM feature modules over core banking APIs

</details>

<details>
<summary><b>🚀 Easycode</b> · iOS Developer · <i>02/2019 to 11/2020</i><br><sub>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The training montage: six apps, concept to App Store.</sub></summary>

- Nutrimet, Nutrisim, CoachApp, Kocinarte, Solestra, and Via San Ángel, owning the full iOS cycle on each

</details>

## 🏆 FitRivals

**Your workouts, but with stakes.** Challenge friends 1v1, 2v2, 3v3, or free for all, with Apple Health as the referee.

```mermaid
flowchart LR
    HK["❤️ Apple Health"] -->|background delivery| ENGINE["📱 Score engine<br/>runs on device"]
    ENGINE -->|only the score| FS[("🔥 Firestore")]
    FS --> CF["☁️ Cloud Functions<br/>backfill every day"]
    ENGINE -.->|Swift Testing| CHECK{"final score<br/>matches?"}
    FS -.-> CHECK
```

Your health data never leaves the phone. Only the number you're losing by does.

- Pure SwiftUI for iOS 26, with Liquid Glass and Swift Concurrency
- WidgetKit suite: Heatmap, Battle Status, Today's Score
- Universal Links so challenge invites land exactly where they should, plus a push system tuned for signal, not noise

<sub>🧪 30 TestFlight testers so far. App Store launch coming soon.</sub>

## 🎬 Struck

A backlog for games and TV shows where finishing a title means **scratching it off**. Premium unlocks an AI overview written by Claude as structured output, so the app gets JSON, not vibes:

```json
{
  "title": "The show you just finished",
  "ending": "🔒 unlocks after you scratch it off",
  "themes": ["identity", "memory", "who gets to tell the story"],
  "trivia": ["generated on demand", "spoiler safe until you say so"]
}
```

StoreKit 2 · IGDB · TMDB · modular Clean Architecture · <sub>in development</sub>

## 🛠 Side quests

[inkwellcode.com](https://inkwellcode.com) · [pesoyestrato.com](https://pesoyestrato.com) · the Track Me Money salary timer · Python and Telegram bots. All built with Claude Code, all reviewed by a human who has opinions.

## 🧰 Stack, as a diff

```diff
+ Swift 6 · SwiftUI · UIKit · Combine · Swift Concurrency · SwiftData · Core Data
+ StoreKit 2 · HealthKit · WidgetKit · AVFoundation · Liquid Glass
+ Kotlin · Jetpack Compose
+ Claude Code · Anthropic, OpenAI & Gemini APIs · Structured Output · Tool Use · Foundation Models
+ Clean Architecture · MVVM · VIPER · Coordinators · SPM modules · XCFrameworks
+ Firebase · REST · Keychain · LocalAuthentication
+ Swift Testing · XCTest · XCUITest · Xcode Cloud · Bitbucket Pipelines · TestFlight
- Storyboards (retired with honors)
- Massive View Controller
- "works on my machine"
```

## 💬 FAQ nobody asked, answered anyway

<details>
<summary><b>Are you available?</b></summary>

For the right remote senior mobile role, yes. iOS, or iOS and Android. [Email me](mailto:bxmg@icloud.com) or find me on [LinkedIn](https://www.linkedin.com/in/broandon/).

</details>

<details>
<summary><b>Do you write the code, or does Claude?</b></summary>

Both. Agents draft, I architect and review every change before it ships. The SDKs running in eight pension apps predate my agents, so the fundamentals are mine.

</details>

---

<div align="center"><sub>Built with Swift. Shipped from CDMX. The lock screen is dramatized; the numbers aren't.</sub></div>
