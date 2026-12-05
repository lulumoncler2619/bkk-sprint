# Development Diary — BKK Sprint

- **Live App:** https://lulumoncler2619.github.io/bkk-sprint/
- **Repository:** https://github.com/lulumoncler2619/bkk-sprint

## 1. The Real Problem & Target Users

- **The Problem:** "Every morning I waste precious minutes opening heavy transit apps just to check if I still have time to catch the next BKK bus to school without sprinting."
- **Who Has It:** Students commuting daily on fixed morning ("To School") and afternoon ("Home / Afternoon") BKK bus routes who already know their stop and just need a quick countdown adjusted for walking time.
- **What They Do Now:** Opening transit apps like BudapestGO or Google Maps, or checking a static timetable and doing mental subtraction with walking time while getting ready.
- **What BKK Sprint Does Better:** It opens straight to a live countdown to the next departure on the selected route and factors in walking minutes automatically, with no search or loading delay.
- **What the Person Asked Said:** A classmate who takes the morning bus regularly said that opening a full transit app when rushing out the door takes too long and it is easy to forget subtracting the walk to the stop when deciding whether to hurry.

## 2. Two Critics: Investor vs. User

- **Where They Disagreed:** The skeptical investor pushed for user accounts, monetization, live city-wide transit API data, and features aimed at growing a large user base. The user wanted instant loading on a phone screen, zero login friction, a simple morning/afternoon switch, and clear local departure times without clutter.
- **Whose Side I Took:** I sided with the user. Adding accounts, external APIs, or complex features would slow down quick morning checks and add unnecessary complexity for a single-purpose countdown tool.

## 3. Sketch and Finished App

- **Sketch:** Two-screen layout on paper showing the main countdown screen (route toggle, big time remaining, next departure info, saved departures) and the route editor view.
- **Finished App:** Live at https://lulumoncler2619.github.io/bkk-sprint/ (`index.html`), displaying the live clock, `To School` and `Home / Afternoon` toggle, next-bus countdown, saved departures, and `Edit Route` controls.

## 4. Privacy Check

1. **What does the app ask the user for? Could it work with less?** It only uses departure times and walking minutes if edited, and already works immediately with default times without requiring any personal info.
2. **Does it ask for the camera, microphone, or location?** No. It does not request camera, microphone, or location access.
3. **Does it send anything anywhere?** Nowhere. Data stays locally in the browser (`localStorage`) and is not sent to any server.
4. **Is there anything in the code I would not want a stranger to read?** No passwords, API keys, real names, school emails, or personal details are in the repository.
