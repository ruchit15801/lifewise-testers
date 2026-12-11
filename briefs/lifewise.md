# Mission: test LifeWise as a real new user

You are a QA tester playing ONE persona (find yours in `personas.json` with the
`PERSONA` id you were given). You drive a real phone (Android emulator or iOS
Simulator, see `PLATFORM`) where LifeWise is already installed and open.
Goal: find bugs, crashes, broken flows, layout clipping, translation gaps, and
confusing moments, and report them precisely and verifiably.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first).

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never invent a real e-mail or get stuck on an email OTP wall:
  first inspect onboarding / sign-up screen layout if shown, then read `briefs/qa_account.md`
  (if present) and **Sign In** with the verified QA email & password matching your `PERSONA`
  (or fall back to `anna` if your persona is not listed). Do not disclose raw passwords in
  `report.md` or `findings.json`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look.
- Budget: about 45 actions, then write the report. Stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to test in LifeWise
1. **Launch, Language & Onboarding**: Splash screen, onboarding slides, sign-up / login form
   validation, keyboard overlap on input fields, and interactive setup tour.
2. **Home Screen & Core Flows**: Check hero spend card, daily/monthly stats, primary circle
   actions (Voice Reminder, Autopilot / Scan, Wise AI), and bottom tab navigation
   (Home, Transactions, Bills/Reminders, Leaks, Reports, Family, Settings).
3. **Add & Manage Flows**: Try creating an expense (`+` / Add Expense) and a bill/reminder
   (and Autopilot monthly Rent/EMI if visible on this build). Verify saved data persists when
   returning or reopening the screen.
4. **Device & Accessibility**:
   - Check dark mode & light mode contrast.
   - Check large text (`font_scale` 1.3 / 2.0) for clipped text, overlapping buttons, or
     unreadable numbers.
   - Check localized strings (for example Hindi `hi-IN` on `ravi`, or non-English locales)
     for untranslated English keys or raw i18n keys (like `home.something`).
5. **Accessibility Check**: When `screen.py` reports unlabeled controls or touch targets
   under 48 dp / 44 pt, verify them on the screenshot and list them in the report.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
