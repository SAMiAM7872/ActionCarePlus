# INSTALL.md — ActionCare+

## Requirements

| Requirement | Version |
|---|---|
| Xcode | 15.0 or later |
| Swift | 5.9 or later |
| iOS Deployment Target | 16.0 or later |
| macOS (for development) | Ventura 13.0 or later |

No third-party package dependencies. ActionCare+ uses only Apple frameworks: SwiftUI, Core ML, Core Data, and Combine.

---

## Clone the Repository

```bash
git clone https://github.com/SAMiAM7872/ActionCarePlus.git
cd ActionCarePlus
```

---

## Open in Xcode

1. Open `ActionCarePlus.xcodeproj` in Xcode 15 or later.
2. Select your target device or simulator from the scheme dropdown (top toolbar).
3. Recommended simulator: **iPhone 15 Pro** or **iPhone 17 Pro Max** running iOS 17+.

---

## Build & Run

1. Press **Cmd + R** or click the **Run** button in Xcode.
2. The app will compile and launch in the selected simulator or connected device.
3. No additional build steps, scripts, or configuration required.

---

## Core Data Model

The `ActionCarePlus.xcdatamodeld` file defines the `SymptomEntry` entity. Core Data automatically creates the SQLite database on first launch — no manual migration is needed for a fresh install.

---

## Classifier File

The prediction engine is located at:

```
ActionCarePlus/Models/SymptomClassifierStub.swift
```

This file implements the Core ML model interface using heuristic scoring for 50 medical conditions. To replace it with a trained `.mlmodel`:

1. Add your `SymptomClassifier.mlmodel` file to the Xcode project.
2. Delete or exclude `SymptomClassifierStub.swift`.
3. Rebuild — no other source files require changes.

---

## Running on a Physical Device

1. In Xcode, navigate to **Signing & Capabilities**.
2. Select your Apple Developer Team.
3. Ensure the Bundle Identifier is unique (e.g., `com.yourname.ActionCarePlus`).
4. Connect your iPhone and select it as the build target.
5. Press **Cmd + R** to build and deploy.

---

## No Network Configuration Required

ActionCare+ is fully offline. No API keys, server configuration, or network setup is needed.
