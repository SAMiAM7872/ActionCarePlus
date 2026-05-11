# USER_GUIDE.md — ActionCare+

> **Medical Disclaimer:** ActionCare+ is for informational purposes only. Results are NOT a substitute for professional medical advice, diagnosis, or treatment. Always consult a licensed healthcare provider. In a medical emergency, call 911.

---

## Overview

ActionCare+ is an iOS symptom tracker and health guidance app. Enter your symptoms, receive a ranked list of possible conditions with confidence scores, and get five actionable steps for each — all privately, on your device.

---

## Getting Started

### First Launch — Onboarding

When you open ActionCare+ for the first time, a three-slide tutorial will appear:

1. **Welcome** — Introduction to the app.
2. **Track Your Symptoms** — How the checklist and text entry work.
3. **Medical Disclaimer** — Important safety information. Read this carefully.

Tap **Next** to advance through slides, or **Skip** to go directly to the app. You can replay onboarding anytime from **Settings → Replay Onboarding**.

---

## Key Screens

### Home

The Home screen shows:
- Your most recent symptom entry (condition, urgency badge, date, symptoms).
- A **Start New Assessment** button to begin a new check-in.

If no entries exist yet, the card will show "No entries yet."

### Check-In (Symptom Input)

1. **Select symptoms** from the 25-symptom chip grid by tapping each one. Selected symptoms are highlighted in blue. A counter at the top shows how many are selected.
2. **Or describe symptoms** in the text field below the grid (e.g., "I have a sore throat and feel tired"). The app will keyword-parse your text and add matching symptoms.
3. Tap **Analyze Symptoms** to run the classifier.

You can use the checklist, the text field, or both together.

### Results

Results show the top 3 most likely conditions ranked by confidence percentage. For each condition:

- **Confidence bar** — visual indicator of likelihood.
- **Urgency badge** — color-coded tier:
  - 🟢 **Self-Care** — manageable at home.
  - 🟠 **Doctor Visit** — see a healthcare provider soon.
  - 🔴 **Emergency** — seek immediate medical attention.
- Tap any result card to **expand** it and see the urgency level and 5 specific recommended actions.

Tap **Start New Assessment** at the bottom to reset and start over.

### History

The History screen shows all past check-in entries, newest first. Each entry displays:
- Top predicted condition
- Urgency badge
- Date and time
- Symptoms selected

Tap **Clear All History** at the bottom to delete all stored entries (a confirmation dialog will appear).

### Settings

| Option | Description |
|---|---|
| Clear All History | Permanently deletes all stored symptom entries |
| View Symptom Trends | Opens the bar chart of your most frequent symptoms |
| Medical Disclaimer | Full disclaimer text |
| Privacy Policy | Full privacy policy — all data stays on your device |
| Replay Onboarding | Re-runs the first-launch tutorial |
| Version | Current app version (1.0.0) |

---

## Symptom Trend Chart

Navigate to **Settings → View Symptom Trends** to see a bar chart of your top 8 most frequently reported symptoms across all history entries. This view updates automatically as you add new check-ins.

---

## Troubleshooting

**Q: The Analyze button is grayed out.**
Select at least one symptom from the grid, or type something in the text field, before tapping Analyze.

**Q: Results don't match what I expected.**
The classifier uses heuristic scoring patterns. It covers 50 conditions but is not a trained medical model. Results are suggestions only — always consult a doctor for a proper diagnosis.

**Q: History is empty after restarting the app.**
If you tapped "Clear All History," entries are permanently deleted. This cannot be undone.

**Q: The text input didn't detect my symptoms.**
The text parser uses keyword matching (e.g., "tired" maps to Fatigue, "throat" maps to Sore Throat). Try selecting symptoms manually from the chip grid for best results.

**Q: How do I replay the onboarding tutorial?**
Go to **Settings → Replay Onboarding**. The app will restart the tutorial on next launch.

---

## Privacy

- All data is stored exclusively on your device using Core Data.
- ActionCare+ makes zero network requests. Nothing is transmitted anywhere.
- Delete all data at any time via **Settings → Clear All History**.

---

## FAQ

**Is ActionCare+ a medical diagnosis tool?**
No. It is an informational reference tool. Results are not diagnoses. Always consult a licensed healthcare professional.

**Does the app require internet access?**
No. ActionCare+ is fully offline. It works with no network connection.

**Can I use this for children?**
ActionCare+ is designed for general adult use. Consult a pediatrician for children's health concerns.

**How many conditions does the app cover?**
The classifier covers 50 medical conditions across 9 categories: Respiratory, Respiratory/Chronic, ENT, Gastrointestinal, Neurological, Musculoskeletal, Infectious/Systemic, Cardiovascular/Metabolic, and Dermatological.

**Will my data be backed up to iCloud?**
No. Core Data is configured for local-only storage. iCloud sync is not enabled.
