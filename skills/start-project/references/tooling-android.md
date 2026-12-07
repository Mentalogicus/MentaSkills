# Tooling: Android

Topics to settle for an Android app. They name the decision, never a fixed answer: recommend from the project and current practice. Ask high-leverage choices one question at a time; routine defaults may be proposed together as one confirm-or-override question. Skip topics that do not apply (such as Sync or Networking when there is no backend) and say why in `tools.md`.

| Topic | What to settle |
| --- | --- |
| Devices | Phones, tablets, foldables, Wear OS, Android TV |
| Minimum SDK | The oldest Android version supported, and the target SDK |
| Language | Kotlin (or Java for an existing codebase) |
| UI framework | Jetpack Compose or Views |
| Design system | Material 3, or a custom one |
| Architecture | How screens, state and logic are organized (ViewModel with unidirectional data flow, MVI…) and the modules |
| Dependency injection | Hilt, Koin, by hand |
| Build | Gradle with Kotlin DSL, version catalog (`libs.versions.toml`) |
| Local storage | Room, DataStore, files; online only or offline first |
| Sync | How local data meets the server's, when there is one: who wins a conflict, how deletes travel |
| Networking | Retrofit, Ktor client, a client generated from the API contract |
| Shared code with iOS | None, or Kotlin Multiplatform for the logic |
| Unit tests | JUnit, and the libraries around it |
| UI tests | Compose UI tests, Espresso, screenshot tests, none for now |
| Lint and format | Android Lint, ktlint, detekt |
| Distribution | Google Play tracks, Firebase App Distribution; who holds the Play Console account |
| Localization | String resources, which languages |
