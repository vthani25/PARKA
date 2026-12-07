# PARKA

**A wristband with one big button, linked to an Android app that tracks medication, freezing, and daily life with Parkinson's.**

[Watch the demo](https://tinyurl.com/parkademo)

## Why we built it

More than 10 million people worldwide live with Parkinson's disease. Two problems show up again and again:

- **Missed or late medication.** In one 2017 study, 58% of patients did not follow their medication plan.
- **Freezing of gait.** Over 40% of patients freeze, when the feet suddenly stop moving, which can cause dangerous falls.

## What PARKA does

**The wristband**
- One large button that is easy to press with a tremor.
- Vibrates when a dose is due. Press the button to mark the dose as taken.
- Hold the button to start a **haptic metronome** that helps people take the next step during a freeze. Rhythmic cues have been shown to help with walking.
- Soft silicone wristband with a Velcro strap instead of a buckle.

**The app**
- **Medication scanning:** take a photo of a pill bottle and on-device OCR reads the name and details. You confirm before anything is saved.
- **"I'm awake" notification:** tap it each morning and the app recalculates the day's alarms.
- **Daily check-in:** a digital version of a "perfect day" scoreboard. Pick what to track, such as sleep or exercise, and rate each day.
- **Reports:** share results with caregivers and doctors.
- **Hospital card:** a one-page summary of medications, allergies, and flags like DBS, to show staff during an emergency admission.
- **Voice navigation:** the whole app can be used by voice.
- **Accessible design:** large buttons, high contrast, adjustable text size, screen reader labels, and the Atkinson Hyperlegible font.

## How it works

| Part | Technology |
|---|---|
| Wristband | ESP32 microcontroller with Bluetooth Low Energy, real-time clock, flash storage, vibration motor |
| App | React Native and TypeScript, built for Android in Android Studio |
| Pill scanning | On-device OCR |
| Voice | Speech transcription with a fixed list of app commands |
| Data | Stored on the phone. No accounts. |

When a dose is logged, the band timestamps it with its real-time clock, saves it to flash storage, and syncs it to the app over Bluetooth.

## Safety and privacy

- PARKA never gives medical advice or suggests changing a dose.
- The pill scanner only proposes a name. You confirm it.
- Voice commands match a fixed list, and the app reads back anything that changes data.
- Health data stays on the phone.

## Status

PARKA is a working prototype. We are testing it with people living with Parkinson's and improving it from their feedback.

## Run the app

```bash
npm install
npx react-native run-android
```

You need Android Studio and an Android device or emulator. The band can be simulated inside the app if you don't have the hardware.

## Team

Evelyn, Ganavi, and Thanishkka
Built for the Congressional App Challenge.
