# SheSafe: Women's Safety App for Apple Watch

> "I've had this idea since I was young. Women deserve a way to call for help without anyone noticing."
> Sai Praneeth Medisetti, Creator

---

## The Story Behind SheSafe

From a young age, I always thought about women's safety. In a dangerous moment, reaching for a phone, unlocking it, finding an app, and pressing a button takes too long. Too many steps. Too much visibility.

That one thought stayed with me for years: what if help was just a quick flick of the wrist away?

When AI tools became powerful enough to help me bring ideas to life, I finally built it. I worked with Claude (by Anthropic) to develop SheSafe, my first Apple Watch app. The idea, the concept, and the interaction design are mine. Claude helped me write the Swift code and structure the project.

SheSafe is at an early stage, but it runs on Apple Watch and the core SOS flow works. This is just the beginning.

---

## What SheSafe Does

In a dangerous situation, without taking out your phone and without looking at your wrist, you give the Digital Crown three quick flicks.

The watch taps your wrist on each flick, starts a 5-second silent countdown, and then calls your emergency contact. If it was a false alarm, one tap cancels it.

No unlocking. No searching. No typing.

**Why flicks and not presses?** watchOS does not let third-party apps detect presses of the Digital Crown. SheSafe instead listens for short, quick turns of the crown and counts each one as an input. Three inputs within 2 seconds trigger the SOS.

---

## Features

- **Triple crown-flick detection:** three quick crown flicks within 2 seconds trigger SOS
- **Haptic feedback:** the watch taps your wrist on each flick so you know it registered
- **5-second countdown:** time to cancel if it was accidental
- **Auto emergency call:** calls your saved contact using the watch's phone capability
- **One-tap cancel:** abort at any point during the countdown
- **Emergency contact storage:** saves a name and number locally on the watch
- **Four screens:** Idle, Countdown, Calling, and Cancelled, with animated transitions

---

## Tech Stack

| Technology | Usage |
|------------|-------|
| Swift | Core programming language |
| SwiftUI | All screens and animations |
| watchOS 10+ | Target platform |
| WKCrownDelegate | Digital Crown rotation detection |
| WKInterfaceDevice | Haptic feedback |
| WKExtension | Emergency call via the tel:// URL scheme |
| UserDefaults | Local emergency contact storage |

---

## Project Structure

```
SheSafe/
├── SheSafe Watch App/
│   ├── SheSafeApp.swift             # App entry point
│   ├── ContentView.swift            # The 4 screens (Idle, Countdown, Calling, Cancelled)
│   ├── EmergencyManager.swift       # SOS logic, countdown timer, contact storage
│   └── CrownPressDetector.swift     # Triple crown-flick detection (WKCrownDelegate)
├── SheSafe Watch AppTests/          # Unit test target (starter tests)
└── SheSafe Watch AppUITests/        # UI test target (starter tests)
```

---

## How to Run

### Requirements
- Mac with macOS 13 (Ventura) or later
- Xcode 15 or later
- Apple Watch (Series 4 or later) running watchOS 10+, or the Xcode Watch Simulator

### Steps

```bash
# 1. Clone the repo
git clone https://github.com/saipraneeth2/SheSafe_WatchOS.git

# 2. Open in Xcode
cd SheSafe_WatchOS
open SheSafe.xcodeproj
```

3. Select your target device (Watch Simulator or a paired Apple Watch)
4. Press Cmd + R to build and run

Note: the phone call only works on a real Apple Watch, not in the simulator. All screens and animations work in the simulator.

---

## Testing

The project includes Xcode's unit and UI test targets with starter tests. Writing full tests is on the roadmap, covering:

- Flick counting and the 2-second window in `CrownPressDetector`
- Countdown, cancel, and contact storage in `EmergencyManager`
- The full SOS flow from first flick to call
- Accidental triggers: how often normal crown scrolling sets off an SOS

Run the existing tests with Cmd + U in Xcode.

---

## Roadmap

- [ ] Full automated test suite (see Testing)
- [ ] Live GPS location sharing with the emergency contact
- [ ] Loud alarm mode: optional siren when SOS triggers
- [ ] Multiple emergency contacts called in priority order
- [ ] Shake detection as an alternative trigger for users who cannot use the crown
- [ ] Apple Watch complication: a shield icon on the watch face
- [ ] iOS companion app to manage contacts and settings
- [ ] App Store release

---

## Built With AI Assistance

SheSafe was conceived, designed, and directed by me, Sai Praneeth Medisetti. The Swift and SwiftUI code was developed with help from Claude by Anthropic, while I was learning watchOS development.

- **Idea, concept, and interaction design:** Sai Praneeth Medisetti
- **Code:** AI-assisted development using Claude by Anthropic
- **Purpose:** make women safer, one flick of the wrist at a time

---

## License

MIT License: free to use, learn from, and build on.

---

## Acknowledgements

- Anthropic and Claude for helping me write the Swift code and structure this project
- Apple for watchOS and the WKCrownDelegate API
- Every woman who deserves to feel safer

---

SheSafe: because safety should not require looking at your phone.
