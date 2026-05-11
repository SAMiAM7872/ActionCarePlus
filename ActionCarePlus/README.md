# ActionCare+

**iOS Symptom Tracker & Health Guidance App**
Developer: Samuel Stewart | Spring 2026 | Software Engineering II

> ⚠️ **Medical Disclaimer:** ActionCare+ is for informational purposes only. Results are NOT a substitute for professional medical advice, diagnosis, or treatment. Always consult a licensed healthcare provider. In a medical emergency, call 911.

---

## Overview

ActionCare+ is a fully offline iOS application that accepts user-entered symptoms, runs an on-device heuristic classifier across 50 medical conditions, and returns prioritized care recommendations — all privately, with no data ever leaving the device.

---

## Features

- 25-symptom checklist + free-text keyword input
- Heuristic classifier covering **50 conditions** across **9 medical categories**
- Top 3 predicted conditions with normalized confidence scores (0–100%)
- Color-coded urgency tiers: **Self-Care** (green) · **Doctor Visit** (orange) · **Emergency** (red)
- **5 specific actionable steps** per condition
- Symptom history log (Core Data, fully on-device)
- Symptom trend bar chart (top 8 most frequent symptoms)
- 3-slide onboarding tutorial with medical disclaimer
- **Fully offline** — zero network requests, zero data transmitted

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Swift 5.9 |
| UI Framework | SwiftUI |
| Classifier Interface | Core ML (heuristic stub — forward-compatible with `.mlmodel`) |
| Persistence | Core Data |
| Architecture | MVVM |
| Minimum iOS | 16.0 |
| Xcode | 15.0+ |

---

## Repository Structure

```
ActionCarePlus/
├── README.md
├── Documentation/
│   └── ActionCarePlus_SRS_v1.0.docx      ← Software Requirements Specification
├── Source/
│   ActionCarePlus/
│   ├── ActionCarePlusApp.swift
│   ├── ContentView.swift
│   ├── Models/
│   │   ├── SymptomClassifierStub.swift    ← Heuristic classifier (50 conditions)
│   │   ├── SymptomData.swift              ← Symptoms, urgency, recommendations
│   │   ├── PersistenceController.swift
│   │   ├── SymptomEntry+CoreDataClass.swift
│   │   └── SymptomEntry+CoreDataProperties.swift
│   ├── ViewModels/
│   │   └── SymptomViewModel.swift
│   └── Views/
│       ├── HomeView.swift
│       ├── SymptomInputView.swift
│       ├── ResultsView.swift
│       ├── HistoryView.swift
│       ├── SettingsView.swift
│       ├── TrendChartView.swift
│       └── OnboardingView.swift
├── Deployment/
│   └── INSTALL.md                         ← Build & setup instructions
└── UserDocumentation/
    └── USER_GUIDE.md                      ← End-user help file
```

---

## Quick Start

See [Deployment/INSTALL.md](Deployment/INSTALL.md) for full setup instructions.

```bash
git clone https://github.com/SAMiAM7872/ActionCarePlus.git
```

1. Open `ActionCarePlus.xcodeproj` in Xcode 15+
2. Select a simulator — **iPhone 15 Pro** or later recommended
3. Press **Cmd + R**

No third-party dependencies, no API keys, no network configuration required.

---

## Classifier Architecture

The prediction engine is in `ActionCarePlus/Models/SymptomClassifierStub.swift`. It implements the Core ML model interface using heuristic scoring patterns for 50 conditions across 9 categories:

| Category | Conditions |
|---|---|
| Respiratory | Common Cold, Flu, COVID-19, Strep Throat, Tonsillitis, Bronchitis, Pneumonia, Sinusitis, Allergies, Whooping Cough |
| Respiratory/Chronic | Asthma, COPD, Pleurisy, Pulmonary Embolism |
| ENT | Ear Infection, Pink Eye, Laryngitis, Mononucleosis |
| Gastrointestinal | Gastroenteritis, Food Poisoning, Acid Reflux, IBS, Appendicitis, Peptic Ulcer, Gallstones, Celiac Disease |
| Neurological | Migraine, Tension Headache, Cluster Headache, Vertigo, Meningitis, Concussion |
| Musculoskeletal | Fibromyalgia, Arthritis, Lower Back Strain, Tendinitis, Gout, Sciatica |
| Infectious/Systemic | UTI, Anemia, Dehydration, Anxiety/Panic Attack, Lyme Disease, Shingles, Chickenpox, Measles |
| Cardiovascular/Metabolic | Hypertension, Hypoglycemia, Hypothyroidism, Hyperthyroidism, Heat Exhaustion |
| Dermatological | Eczema, Psoriasis, Contact Dermatitis, Hives |

To replace the heuristic stub with a trained `.mlmodel`: add your `SymptomClassifier.mlmodel` to the project and remove `SymptomClassifierStub.swift`. No other source files require changes.

---

## Documentation

| Document | Location |
|---|---|
| Software Requirements Specification (SRS) v1.0 | `Documentation/ActionCarePlus_SRS_v1.0.docx` |
| Build & Installation Instructions | `Deployment/INSTALL.md` |
| User Guide | `UserDocumentation/USER_GUIDE.md` |

---

## Privacy

All symptom data is stored exclusively on the user's device using Core Data. ActionCare+ makes zero network requests and transmits no data of any kind.

---

## Developer

Samuel Stewart — [GitHub: SAMiAM7872](https://github.com/SAMiAM7872)
Software Engineering II · Spring 2026
