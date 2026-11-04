---
# Written from the local README (2026-10-23). The gallery is device
# screenshots (added 2026-11-04). Add the demo video when it exists.
title: LockIN
slug: lockin
tagline: Study-to-unlock iOS app built on Screen Time
tags: [Swift, SwiftUI, SwiftData, FamilyControls, DeviceActivity, XCTest]
role: Solo project. Design, iOS app, extensions, and tests
dates:
  start: 2026-06
status: in-progress
links:
  source: https://github.com/newwavejacob-web/LockIN
cover:
  src: ../../assets/projects/lockin/cover.png
  alt: LockIN title card
gallery:
  - src: ../../assets/projects/lockin/home.png
    alt: LockIN's Study tab showing 0s banked, earned today 0s of a 1h cap, and a Start drill button
    caption: The Study tab. Banked time and progress toward the daily cap.
  - src: ../../assets/projects/lockin/drill-question.png
    alt: A GRE geometry question about the perimeter of a pizza slice with five answer choices
    caption: A drill question, weighted toward your weakest topics.
  - src: ../../assets/projects/lockin/drill-explanation.png
    alt: A multi-select GRE statistics question marked incorrect, with a worked explanation of the median
    caption: Every answer comes with an explanation.
  - src: ../../assets/projects/lockin/block-setup.png
    alt: The Block tab asking for Screen Time access, with a Get started button
    caption: Blocking starts by asking for Screen Time access.
  - src: ../../assets/projects/lockin/blocking-setup.png
    alt: Blocking setup sheet showing Screen Time not authorized, an app picker, and a Lock apps now button
    caption: The blocking setup sheet.
  - src: ../../assets/projects/lockin/screen-time-prompt.png
    alt: iOS system alert asking to allow LockIN to access Screen Time
    caption: The iOS Screen Time permission prompt.
  - src: ../../assets/projects/lockin/screen-time-allow.png
    alt: iOS Allow Access to Screen Time sheet with an Allow with Face ID button
    caption: iOS confirms the grant with Face ID.
  - src: ../../assets/projects/lockin/choose-apps.png
    alt: The iOS Family Controls picker listing app categories like Social, Games, and Entertainment
    caption: Picking apps and categories to block.
  - src: ../../assets/projects/lockin/blocked-apps.png
    alt: The Block tab showing 2 apps locked, 3m 45s banked, and Unlock buttons for TV and Imprint
    caption: Locked apps, each with its own Unlock.
  - src: ../../assets/projects/lockin/shield.png
    alt: LockIN's branded shield over a blocked app, reading Locked by LockIN with a Close & go study button
    caption: A blocked app shows LockIN's own shield.
  - src: ../../assets/projects/lockin/redeem.png
    alt: The redeem screen for Imprint with 6m 30s banked and 1, 2, 5, and 10 minute unlock buttons
    caption: Spending banked minutes on one app. It relocks after that much use.
# video:
#   embed: https://www.youtube-nocookie.com/embed/<id>
#   title: Shield → drill → spend → automatic relock on a real device
next:
  - Finish the on-device verification pass for the branded shield and per-app usage unlocks.
  - First-run onboarding, a settings screen for the economy tunables, and a larger question bank (more GRE, then SAT and LSAT).
  - Request Apple's Family Controls distribution entitlement for all four bundle IDs, then ship a TestFlight build.
draft: false
---

## Overview

LockIN is a native iOS app that puts your distracting apps behind iOS Screen Time and makes you study to get them back. Answering GRE questions correctly banks unlock minutes. You spend them on one app at a time, and the app locks itself again once you've used it for that long. The OS enforces the locks, so they survive killing the app and rebooting the phone.

## Architecture

```mermaid
flowchart TB
  subgraph App["LockIN app (SwiftUI + SwiftData)"]
    UI[Home / Drill / Stats / Block screens] --> M[AppModel]
    M -->|1. debit| P
    M -->|2. only if the debit succeeded| B[BlockerController]
  end
  subgraph P["PrepCore (Swift package, Foundation only)"]
    L[Append-only ledger] --- E[EarnEngine + daily cap]
  end
  B --> MS[ManagedSettings shields]
  B --> DA[DeviceActivity usage threshold]
  DA --> X[Monitor extension re-shields]
  S[Shield extensions] -->|token + notification| M
```

The app has three layers, and dependencies only point inward. **PrepCore** is a Swift package that imports no system frameworks: questions, grading, the append-only ledger, the earn engine, and the unlock controller, covered by 30 XCTest cases. The **app** (SwiftUI and SwiftData) talks to one `AppModel` object. The **blocker** layer holds all the Screen Time code: the app's `BlockerController` plus three extensions, a Device Activity Monitor and two shield extensions.

## What I built

Everything. This is a solo project:

- PrepCore: the ledger, the difficulty-scaled earn engine with its daily cap, the unlock controller with spend and refund, stats, and the 30 tests.
- The SwiftUI app: a rolling drill that favors weak topics, a stats screen, and the redeem flow built around the app you tapped.
- Screen Time integration: per-app shields, usage-based relocks, and a reconcile pass that runs every time the app comes to the foreground.
- The branded shield and the shield → drill handoff through App Group storage and a local notification.

## Hard problems & decisions

### Debit first, touch the OS second

Spending minutes has two steps that can fail independently: the ledger debit and the OS unlock. LockIN always debits first and lifts a shield only if the debit succeeded. If the OS then refuses to schedule the relock, the debit is refunded against the same session ID. The two can never disagree in the user's favor.

### The balance is derived, never stored

The balance is the sum of an append-only ledger. Each entry also stores the balance after it, used for O(1) reads and as an integrity check. An append-only log means the app and an extension can both add entries without losing updates. The daily cap clamps the sum of the day's earnings, so the question that crosses the cap gets partial credit and later answers earn nothing.

### iOS never says how much time is left

Relocks use a `DeviceActivity` usage threshold, so the clock only runs while the app is actually open. iOS has no API that reports progress toward a threshold, which forced two decisions. The UI says "relocks after N min of use" instead of showing a countdown. And "Lock now" forfeits unused time, because there's no honest way to compute a partial refund.

### The OS callbacks are unreliable

`intervalDidEnd` sometimes fires late or not at all, and `eventDidReachThreshold` is flaky on some iOS 26 builds. Every time the app comes to the foreground, it re-reads the unlock records from the App Group and re-shields anything whose activity has ended or whose end-of-day safety deadline has passed. That reconcile is the real guarantee; the extension callbacks are best effort.

### Extensions can't open the app

iOS gives shield extensions no supported way to launch their parent app. The shield button saves the blocked app's token to App Group storage and posts a local notification. Tapping it, or opening LockIN within 30 minutes, goes straight into the drill with that app as the target.

## Results

The study and economy core is finished, with 30 passing XCTest cases. Locking, redeeming, and automatic relock were verified on a physical device on 2026-07-02. The branded shield, the shield → drill handoff, and per-app usage unlocks are built and compile; verifying them on a device is the next step. Nobody else can install it yet: Family Controls apps need a distribution entitlement that Apple grants by hand for each bundle ID, and that hasn't been requested yet.
