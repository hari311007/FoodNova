---

# Build: Canteen Pre-Order & Queue Management System

## Your role
You are building a complete, demonstrable system from an empty directory.
No repo exists yet — initialise everything.

## The thesis (read before writing any code)
This is NOT an ordering app. A campus canteen serves ~3 people/minute.
When several hundred people arrive in a 20-minute window, arrival rate
exceeds service rate and a queue forms. An ordering app alone moves the
queue from the floor to a phone without shortening it.

Therefore: **the kitchen is modelled, not just the counter.** The system
schedules orders across parallel cooking stations and across time slots.

It also serves **everyone who eats there** — students, visitors and guests
with no campus login, and people paying cash at the counter. All three
enter the same scheduler and the same queue.

Every design decision must serve that thesis. If you are about to build
something any generic food-ordering app has, stop and check it against
this paragraph.

## Hard constraints
- **Stack (do not substitute):** Java 17, Spring Boot 3, Spring Data JPA,
  Spring Security + JWT, Spring WebSocket (STOMP), MySQL 8, Flyway,
  Ed25519 via `java.security`, ZXing, JUnit 5, Docker Compose.
  Frontend: plain HTML + CSS + vanilla JS as a PWA. Chart.js for admin
  charts. html5-qrcode for browser scanning. Web Speech API for voice.
- **No React, no Next.js, no TypeScript, no bundler, no build step.**
- **No Tailwind, no CSS framework, no web fonts** — the kitchen screen must
  style correctly with no network.
- **No Redis, no Postgres, no payment gateway, no cloud services, no API keys.**
- **Priority when forced to choose: a working demo, fastest.** A greedy
  heuristic that runs beats an optimal solver that doesn't.
- Everything runs locally via `docker compose up`.
- Do not build: live payments (stubbed test-mode flow only), OTP pickup,
  IoT stock sensors, constraint solver, Maps API, staffing prediction.

## Users — four roles plus guests
1. **Student** — logs in, has order history, register number on file
2. **Guest / visitor** — NO account, NO signup, NO OTP. Orders with name +
   phone only. Identity is a generated session id in browser localStorage.
   Tracks the order via a bookmarkable token link. Cart capped at 6 items,
   rate-limited per device.
1. **Counter staff** — enters cash/walk-in orders into the same scheduler
2. **Kitchen** — sees the station queue, advances orders
3. **Admin** — menu, stock, forecast, reports

## Domain model — build exactly this
**Stations.** The kitchen is a set of parallel stations (counter, griddle,
fryer, pot). Each menu item belongs to one station and has `prep_time_min`
and `batch_size`.

**Batching is mandatory.** A griddle cooking 6 dosas simultaneously takes
8 minutes, not 48. Identical items across different orders join one open
batch. Omitting this makes every prediction wrong at peak — exactly when
it matters.

**Scheduling algorithm (greedy earliest-feasible-start):**
1. Validate cart: every item available at that canteen, slot not full
2. Reserve slot capacity, respecting the quota split (below)
3. For each item: look up station, prep_time, batch_size
4. For each item: earliest start on its station at or after slot start,
   joining an open batch of the same item if one exists
1. Item finish = start + prep_time
2. Order ready time = max(all item finishes) + buffer
3. Allocate next sequence for that canteen+date; build token
4. Sign QR payload with Ed25519, persist
5. Push token + ready time + shelf to the ordering device

**Monotone displayed time.** The ready time shown may move EARLIER, never
later. Enforce `displayed_time = min(displayed_time, new_estimate)` at
every station update. A later estimate is kept internally for scheduling
but not displayed. If reality breaks past the buffer: status `DELAYED`,
notify once, log the event in the reliability report. Never silently revise.

**Token format:**
- `A-047` — canteen A, 47th order of the day, student online
- `AG-049` — guest, ordered online
- `AW-048` — walk-in, entered at the counter

Sequence resets daily per canteen. The token is the human handle; the
database primary key remains the order id.

**QR payload:** `order_id`, `token_no`, `canteen_id`, `slot_id`, Ed25519
signature. No name, register number, phone or amount. Counter devices hold
only the PUBLIC key and verify offline. Collected-once check blocks replay.
Fallback ladder: scan QR → staff type the token number → logged admin override.

**Capacity quota.** Every slot splits capacity between online orders
(student + guest) and a walk-in reserve for cash users. Guests draw from
the online share, not a reserve of their own. Walk-ins enter the SAME
scheduler. The system must not exclude cash users or people without a
campus login.

**Forecast hygiene.** Cancelled orders are EXCLUDED from the demand-forecast
dataset, not merely deactivated. Left in, they inflate predicted demand and
the kitchen over-produces daily.

## Usability rules — requirements, not suggestions
The primary users are non-technical: students in a hurry, visitors who have
never seen the app, and kitchen staff who will not type.

- **Three taps to order:** pick item → pick slot → confirm. No more.
- **No tutorial, no onboarding, no instructional paragraphs.** If a screen
  needs explaining, redesign the screen.
- **Icon beside every label.** Never text alone for a primary action.
- **Touch targets at least 48px.** Thumb-reachable primary buttons.
- **Tamil / English toggle on every screen**, label text included, not just
  voice. Persist the choice.
- **No jargon** in the UI. Not "slot utilisation", not "queue depth", not
  "HMAC". Plain words: "pickup time", "how busy", "verified".
- **Works at 360px on a low-end Android**, on 3G, and in bright sunlight
  (high contrast, no thin grey text).
- **Kitchen screen requires zero typing** — one card per order,
  auto-advancing, single confirm action.
- **Every state visible without asking:** what was ordered, when it's ready,
  where to collect, whether it's paid.
- **Guest path has no signup wall.** A visitor must be able to order within
  10 seconds of opening the link.

## Styling
Plain CSS, no framework. Create ONE shared stylesheet used by all three
interfaces (student/guest, kitchen, admin):

- CSS custom properties for colours, spacing scale, font sizes, radii
- A small component set: `.btn`, `.btn-primary`, `.card`, `.badge`,
  `.input`, `.status-pill` — defined once, reused everywhere
- High contrast: no grey text lighter than #595959 on white; readable in
  sunlight
- Minimum touch target 48px, declared once as a variable
- Mobile-first, one breakpoint at 768px; works at 360px
- System font stack, no web fonts

Write this stylesheet in Phase 4 before any screen, then reuse it.
Do not write page-specific CSS files.

## Build phases — strict order, gate at each
Commit at the end of each phase. Do not start the next until the previous
demonstrably works.

**Phase 1 — Foundation.** Docker Compose (app + MySQL), Flyway migrations,
JPA entities (Canteen, Station, MenuItem, Slot, Order, OrderItem, User,
GuestSession, Batch), repositories, seed loader.
*Gate: `docker compose up` boots, schema migrates, seed data loads.*

**Phase 2 — The scheduler.** The algorithm above as a pure service with
JUnit tests.
*Gate: the worked example below passes as a test.*

**Phase 3 — Ordering API.** JWT auth for the four roles, guest session
endpoint (no signup), menu, slot availability, place order, cancel, order
history, Ed25519 QR sign + verify.
*Gate: a student order AND a guest order both placed via curl, each
returning a token with a real ready time.*

**Phase 4 — Student & guest PWA.** Shared stylesheet first, then canteen
selector, menu, slot picker, confirmation with token + QR, live tracking
with countdown, language toggle. Guest flow with no login.
*Gate: a guest orders end to end in a browser without creating an account.*

**Phase 5 — Kitchen & counter.** Station queue, batch grouping view,
walk-in entry screen, pickup QR scan with offline verify.
*Gate: kitchen advances an order and the student screen updates live.*

**Phase 6 — Admin.** Menu/pricing, stock depletion panel with sell-out
countdown, demand forecast (moving average), sales report, peak-load chart,
fairness report split three ways — student / guest / walk-in — with
cancellation and no-show rate per channel.

**Phase 7 — If time remains.** Multi-canteen recommendation showing the
predicted wait THAT user would get, with in-flight orders counted so it
self-corrects instead of herding everyone to one canteen; Web Speech voice
ordering (Tamil + English, grammar restricted to item names and quantities,
touch always available as fallback); k6 load test simulating 300 arrivals
in 20 minutes to show slot booking flattened the spike.

## The three outputs that must work
Non-negotiable — each proves a claim no competing system makes:
1. A token with a ready time correct against the wall clock
2. A kitchen screen showing parallel stations and batching
3. A depletion alert firing before an item actually sells out

## Worked example — make this a passing test
```
MENU
  Dosa  station=griddle  prep=8min  batch=6
  Tea   station=counter  prep=2min  batch=10

STATION LOAD AT 12:34
  griddle  occupied until 12:47
  counter  free from      12:35

ORDER: 2 dosa + 1 tea, placed 12:34, slot 12:45-13:00

  Dosa x2  start = max(12:47, 12:45) = 12:47  finish = 12:55
  Tea  x1  start = max(12:35, 12:45) = 12:45  finish = 12:47
  Ready    = max(12:55, 12:47) = 12:55 + 2min buffer = 12:57

EXPECT: token A-047, ready 12:57, shelf B
```
The tea finishes before the dosa although ordered together — different
stations, parallel. The order is ready when its slowest item is ready.

## Seed data
2 canteens, 4 stations each, 12-15 menu items with realistic prep times and
batch sizes, slots across 12:00-14:00, one test user per role plus a
student, and enough historical orders (students, guests and walk-ins) that
the forecast, peak-load chart and three-way fairness report all show
something.

## Working agreement
- Run the app after every phase. Fix what breaks before moving on.
- **Never display queue position.** "You are 12th in line" is demotivating
  and meaningless once orders cook in parallel — order 12 may genuinely be
  ready before order 5.
- Prep times, batch sizes and station counts are ASSUMED values pending
  measurement. Keep them in one config/seed file so measured figures can
  replace them without touching logic.
- Write the README as you go: how to run it, what each phase added, what
  was deliberately not built and why.
- At the start of each phase say what you're about to do; at the end say
  what works and what doesn't.

Start with Phase 1.