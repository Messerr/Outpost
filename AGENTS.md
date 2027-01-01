# Outpost development conventions

## Purpose and scope

Build a polished native SwiftUI homelab monitoring app that demonstrates professional
engineering and is enjoyable to build and discuss in interviews. The owner is an
experienced iOS developer; communicate as a technical collaborator.

Work incrementally from the existing GitHub issues and their acceptance criteria.
Inspect the repository, current branch, working tree, issue, and PR state before
changing code. Do not generate the entire application or expand the milestone scope.
The v0.1 First Contact milestone covers service management, local persistence,
on-demand HTTP checks, and a native dashboard. Background polling, discovery,
authentication, accounts, and cloud sync are outside this milestone.

## Architecture and implementation

- Organize code by feature as features emerge; keep shared domain types independent
  of SwiftUI. Introduce shared layers only when concrete usage warrants them.
- Use dependency injection at actual boundaries such as networking and persistence.
  Avoid speculative protocols, frameworks, and unnecessary abstractions.
- Discuss meaningful architectural decisions and tradeoffs with the owner before
  implementing them. Make routine implementation choices autonomously.
- Prefer modern Swift concurrency, explicit actor ownership, cancellation, and
  Sendable value types where appropriate. Keep UI updates on the main actor.
- Preserve a native SwiftUI experience with accessibility, Dynamic Type, light/dark
  appearance, useful empty/error states, and previews as UI features are introduced.
- Never commit secrets, credentials, personal homelab endpoints, or user-specific
  Xcode files. Use fictional endpoints in documentation and screenshots.

## Toolchain and validation

- Xcode 27.3; minimum deployment target iOS 18.6.
- Project: `Outpost/Outpost.xcodeproj`; shared scheme: `Outpost`.
- Use Swift Testing for unit tests and Swift Testing with XCUIAutomation for UI tests.
- Add meaningful deterministic tests for domain behavior and failure cases; inject
  dependencies instead of relying on live networks, wall-clock timing, or sleeps.
- Run checks appropriate to the change. Follow README.md for command-line build and
  test commands and `.github/workflows/ci.yml` for the current CI destination.
- Report what was verified and any limitations honestly. CI must pass for the latest
  PR commit before merge; an older successful run does not validate new changes.

## GitHub workflow and collaboration

- Use focused issue-based feature branches and reviewable commits. Preserve unrelated
  local changes; never force-push or discard work without explicit authorization.
- Open focused pull requests linking the issue, describing behavior and tradeoffs,
  and recording validation. Include screenshots for visible UI changes.
- Review correctness, scope, concurrency, accessibility, test coverage, and acceptance
  criteria before merge. Keep issue, milestone, and project-board state accurate.
- Keep documentation aligned with implemented behavior. Explain decisions clearly
  and concisely, and keep the owner involved in architectural choices.
