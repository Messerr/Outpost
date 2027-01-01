## Outpost

A native SwiftUI application for monitoring homelab infrastructure and self-hosted services.

## Overview

Outpost aims to provide a central dashboard for monitoring service availability,
response times, and health across a personal homelab.

## Status

Early development — v0.1 First Contact.

## Requirements

- iOS 18.6+
- Xcode 27.3
- SwiftUI

## Getting Started

1. Clone the repository.
2. Open `Outpost/Outpost.xcodeproj`.
3. Select an iPhone simulator.
4. Build and run the application.

## Testing

The project uses Swift Testing for unit tests and XCUIAutomation with Swift Testing for UI tests.

Run tests using Command + U in Xcode with the shared `Outpost` scheme.

From the repository root, build without signing:

```sh
xcodebuild \
  -project Outpost/Outpost.xcodeproj \
  -scheme Outpost \
  -configuration Debug \
  -destination 'platform=iOS Simulator,name=iPhone 18 Pro,OS=27.2' \
  CODE_SIGNING_ALLOWED=NO \
  build
```

Run the unit and UI test suites using the same command as CI:

```sh
xcodebuild \
  -project Outpost/Outpost.xcodeproj \
  -scheme Outpost \
  -configuration Debug \
  -destination 'platform=iOS Simulator,name=iPhone 18 Pro,OS=27.2' \
  -parallel-testing-enabled NO \
  CODE_SIGNING_ALLOWED=NO \
  test
```

The destination requires the iPhone 18 Pro simulator with the iOS 27.2 runtime.
To use another installed simulator, run `xcodebuild -showdestinations -project
Outpost/Outpost.xcodeproj -scheme Outpost` and replace the destination above.
If multiple Xcode versions are installed, select Xcode 27.3 using `DEVELOPER_DIR`.

## Continuous Integration

The [iOS CI workflow](.github/workflows/ci.yml) builds the app and runs the unit
and UI tests for pull requests targeting `main`, pushes to `main`, and manual
workflow runs. It uses the `xcode-27` runner, explicitly selects Xcode 27.3, and
tests on an iPhone 18 Pro simulator running iOS 27.2 with code signing disabled.
No signing secrets are required.

Review the [Actions runs](https://github.com/Messerr/Outpost/actions/workflows/ci.yml)
and verify that the latest pull request commit passes before merging.

## Roadmap

- Service management
- HTTP health checks
- Local persistence
- Service dashboard
- Response time and uptime history
