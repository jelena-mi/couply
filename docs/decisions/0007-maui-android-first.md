# ADR 0007: Mobile client in .NET MAUI

## Context

Couply is mobile-first, and one developer builds both the API and the app. Developing the API for long without a real client would risk designing it around assumptions.

## Decision

- The app is built with .NET MAUI and targets Android first. iOS support follows later because building iOS applications requires access to a Mac with Apple's build tools.
- The first version is built in Phase 5, right after the first shared feature.
- The app uses .NET MAUI 11 and the server uses .NET 11. Each can be upgraded independently because they communicate through an HTTP API.

## Alternatives considered

- **Flutter or React Native.** Larger communities and ecosystems, but a second language and toolchain next to .NET.
- **Separate native apps.** Greater control over platform-specific functionality, but requires maintaining separate client implementations for Android and iOS.

## Consequences

- Both the mobile client and the server use C# and the .NET ecosystem, reducing the number of languages and frameworks the developer needs to learn.
- The community is smaller than for Flutter or React Native.
- MAUI versions have a shorter support period than the matching .NET versions, so the app needs regular upgrades.
- [Secure storage](https://learn.microsoft.com/en-us/dotnet/maui/platform-integration/storage/secure-storage) requires platform-specific handling. On Android, restored encrypted values may become unreadable, while on iOS, Keychain entries may persist after uninstallation. Authentication credentials must be handled safely during backup, restoration and reinstallation.

## Open questions (Phase 5)

- Do the app and the API share one project with request and response classes?
- How does an invitation link open the app?
- Which features work offline?
