# Mission: test Pearl as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real iOS Simulator where the app is already
installed and open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## The app: Pearl (iPhone)
Pearl turns photos of class notes into flashcards and quizzes for PA (physician
assistant) and NP (nurse practitioner) students, and lets them study in rooms with
classmates. Four tabs at the bottom: **Desk** (today's studying), **Library** (study
sets), **Rooms** (studying with classmates) and **You** (account and settings).

Things that are not bugs of the app on this Simulator:
- It has **no camera**. When the app wants a photo, use the sample page if it offers
  one, or choose a picture from the photo library.
- It has **no Apple ID**, so Sign in with Apple can't finish. Try it once and report
  what the app tells you, then carry on signed out. Don't report the missing Apple ID.
- The app is **English only**. Don't report missing translations.

## Tools (only these)
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
- If a gesture prints "The input was refused. No input was sent.", the tool has already tried
  it four times. Take a screenshot, wait with `sleep 5`, and try once more. It is the
  simulator's input tool, not the app: if it keeps refusing, note it once as a test
  limitation and carry on with what still works (`relaunch`, screenshots).
- To scroll a list that sits between other blocks (for example a transcript above a docked
  card), swipe inside that list: `gesture.sh swipe X Y1 X Y2` with both points in the list.
  `scroll down` swipes in the middle of the screen, which may land on something else.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use
  `success+<persona>@simulator.amazonses.com` if an e-mail is ever needed.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (scroll, go back, another button) until you
  get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 35 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. First launch and onboarding until the main screen.
2. The persona's goal (personas.json, `goal`).
3. **The bottom of every page.** On each tab, and on each screen you open inside a tab,
   scroll to the very end. Report any text, card or button that is hidden under the tab
   bar or the home bar, or that you can't scroll far enough to read or tap. Say which
   tab and screen, and what is covered.
   On iOS 26 the tab bar floats over the page as glass and may shrink while you scroll.
   Content passing under it while you scroll is by design. What must hold is the end:
   once a page is scrolled as far as it goes, its last line, card or button must sit
   fully above the tab bar, readable and tappable. Note your device's iOS version
   (the first line of your report) so findings can be compared.
4. Layout on THIS device: cut text, buttons hidden by the keyboard, notch or home bar,
   large text sizes, dark mode contrast.
5. Studying: flip and swipe flashcards, answer quiz questions, look at the results screen.
   Leave a quiz half way (close it, or `relaunch`), then open the same quiz again: report
   whether it picks up where you left off, and whether any question comes back twice.
6. Error and empty states: no network answer, empty lists, wrong input.
7. Accessibility: when `screen.py` ends with an `accessibility check` line (controls with no
   name, touch targets under 44 pt), look at those controls on the screenshot. Report
   each kind once, with the screens where you saw it: minor, unless it stops a task.
   The app widens many tap areas beyond what is drawn (a 40 pt button takes taps across
   44 pt), so a size from that line alone is not a finding: report a touch target only when
   a tap near its visible edge misses.
8. At the largest text sizes on a small phone the main buttons of a page may sit at the end
   of the page instead of in a bar at the bottom. Check that every sentence can be read in
   full and every button can be reached by scrolling.
9. The status bar: scroll each tab page and check that nothing reads through the clock,
   battery or tab bar.

## If you are the `store` persona
You are not testing in this run: you take Pearl's App Store screenshots on an iPhone 16 Pro
Max in light mode. Every `screen.py` call also keeps a full-resolution copy, so all you do
is reach each screen and call `screen.py` when it looks its best: no keyboard, no alert or
banner, nothing half-way through an animation (`sleep 2` first). If one is not right,
take it again under the next number. The six screens, in this order:
1. **Check the Reading with a flagged word.** Get Started → Desk → Scan Notes → Try the
   Sample Page → wait for the reading to finish (`sleep 5`, screenshot, repeat) → Check the
   Reading. The photo is on top, the transcript below and a card about a flagged word at
   the bottom.
2. **The new study set's page.** Finish the check (Keep the Rest as Read, or settle each
   flag), let the set be made, then open the set's page (in Library if needed): its title,
   its counts and its Flashcards / Quiz buttons.
3. **A flashcard showing its answer.** Flashcards → tap the card to flip it.
4. **A quiz question answered right, with its Why card.** Quiz → pick the right answer
   (if you miss, go on to the next question and try again) → Check Answer. The quiz
   scrolls to the Why card on its own: wait, then capture.
5. **The Sample room's home.** Rooms tab → the Sample room.
6. **The Sample room's standings board.** From the Sample room, its standings (the board
   of points).
Budget: up to 60 actions. Your report lists, for each of the six, the screenshot number
that is the best take (or "not reached" and why). Don't report bugs unless one blocks a
screenshot.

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
