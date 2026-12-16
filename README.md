# StudySpot

A mobile-first, interactive demonstrator for university library study-room booking, based on the StudySpot CSE304 Human Computer Interface Figma design.

## Run

Open `index.html` in a browser or serve this directory using any static web server. No build step, external dependency, signup or API is required.

## Demo tasks

1. **Book a room:** Find a room → choose 14:00, 3–4 people and Screen → Show free rooms → Room B2 → Book this room → Confirm booking.
2. **Extend a booking:** Open My bookings → Extend booking → Extend to 15:30 → Back to Home. The updated time persists locally.
3. **Recovery:** Choose 16:00 to demonstrate no results. Room C1 demonstrates a simulated booking conflict; select See other rooms to recover. Unavailable choices are identified by text.

Use **Reset demo** to start again. The sample timetable, booking data and conflicts are simulated; this is not integrated with a real library booking system. Booking state is stored in the browser only. User-facing example names are fictitious.

## Credits

StudySpot interface and original Figma design: Rastee Mohammad. The HTML/CSS/JavaScript implementation was developed with ChatGPT using the supplied Figma screenshots and project brief.

For GitHub Pages, serve the root of the default branch in Settings → Pages.

## Logic checks

`node tests/flow.test.cjs` checks the demo's navigation, sample-data filters, recovery, booking and extension logic with a lightweight DOM/storage test harness. It is not a substitute for browser-based or real-user testing.
