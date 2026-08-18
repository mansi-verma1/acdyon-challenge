# DECISIONS.md - Acdyon Frontend Challenge

### 1. Ingestion Strategy & Track Selection
I chose Part 2 (The Premium Home Page) to deliver a clear, responsive visual interface. The product architecture showcased emphasizes real ingestion streaming patterns over fake marketing statistics or unverified user testimonials.

### 2. Time-Limit Trade-offs
* **Trade-off:** Used static simulation blocks for the pipeline monitor instead of setting up a live WebSocket backend.
* **If given 1 week:** I would build an interactive UI playground where users can paste custom RSS feeds and view data transformation steps live in the browser.

### 3. AI Tool Usage & Verification
* **AI Usage:** Used AI to generate layout markup structure and handle canvas confetti event triggers.
* **Verification:** I manually inspected mobile responsiveness at 390px width and desktop styling at 1440px to ensure zero horizontal scroll and high typography contrast.