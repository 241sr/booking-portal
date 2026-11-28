# PROMPTS.md — AI Collaboration, Bug Log & Full Transcript

**Project:** Real-Time Seat Booking System  
**Tech Stack:** Supabase (PostgreSQL + Auth + RLS + Realtime Broadcast) + Single-File HTML/JS Frontend (GitHub Pages)  
**Focus:** Enforcing strict backend guarantees (**G1–G5**) under concurrent load.

---

## Executive Summary: Key AI Mistakes & Edge Cases Caught

This section summarizes the real bugs, AI-generated code issues, and production edge cases caught during testing—along with how each was diagnosed and fixed.

| # | Issue / AI Mistake | Root Cause | Fix Implemented |
|---|---|---|---|
| 1 | **SQL Editor Syntax Error (`42601`)** | AI included frontend JavaScript SDK examples in the same response as the PostgreSQL schema; pasting everything into Supabase SQL Editor failed at `// Browse events`. | Separated SQL DDL/RPCs from JS client code and saved the clean database setup in `schema.sql`. |
| 2 | **Invalid Request URL on Auth** | Pasted the Data API endpoint ending in `/rest/v1/` into `SUPABASE_URL`, causing the SDK to send requests to `.../rest/v1/auth/v1/signup`. | Stripped `/rest/v1/` so `SUPABASE_URL` uses only the base project URL. |
| 3 | **`Create Event` Button Unresponsive** | AI named the inline button handler `onclick="createEvent()"`, which silently collided with the browser's built-in `document.createEvent()` DOM method. | Renamed both the button attribute and JS function to `handleCreateEvent()`. |
| 4 | **Sign-In Stopped Working (`SyntaxError`)** | Accidental deletion of a closing brace `}` while editing `handleCreateEvent()` caused `Uncaught SyntaxError: Unexpected end of input`, preventing the `<script>` from loading. | Inspected DevTools Console, restored the missing closing brace, and verified clean script execution. |
| 5 | **Stale Seat Counts Across Concurrent Users** | `placeHold()` returned early on error without refreshing the UI, and there was no cross-tab sync—leaving Account 2 viewing stale `20 / 20` availability even after Account 1 held 12 seats. | Added `loadAll()` inside the error handler, added **Supabase Realtime Broadcast** for instant cross-window updates, and added a 3-second polling fallback for TTL expirations. |
| 6 | **Live Refresh Resetting Seat Input to `1`** | Re-rendering `#events-list` every 3 seconds overwrote `<input>` elements while users were typing a seat count. | Added an active-element guard (`document.activeElement?.id?.startsWith("seats-")`) at the top of `loadEvents()` and preserved typed values via `savedInputs`. |
| 7 | **Idle Session Expiry Breaking `Log Out`** | After ~30 minutes idle, the JWT expired; `sb.auth.signOut()` failed silently and left the UI stuck on the logged-in screen until manual refresh. | Wrapped `sb.auth.signOut().catch(() => {})` and forced `handleSession(null)` so logout always resets the UI. |
| 8 | **Email Confirmation Blocking Test Logins** | Supabase enables "Confirm email" by default on new projects, blocking instant sign-up for automated grading scripts. | Disabled **Confirm email** under Supabase **Authentication → Providers → Email**. |
| 9 | **Expired Holds Still Showing Action Buttons** | Because the backend uses lazy expiry, `loadMyBookings()` read raw `HELD` status and kept rendering **Confirm Booking** and **Cancel** buttons even after the countdown showed `EXPIRED`. | Computed `effectiveStatus` client-side by comparing `expires_at <= Date.now()` before rendering badges and buttons. |
| 10 | **Scope Creep Check (Admin vs. User Roles)** | Considered splitting Admin/User roles, which would block evaluators testing with a single fresh account and risk violating G4. | Built a strictly **read-only Organiser Ledger** (`get_event_ledger` RPC) restricted server-side to `created_by = auth.uid()`, with zero ability to modify other users' bookings. |

---

## Verification Summary (G1–G5)

All five required guarantees were verified against the live deployment using browser console test scripts:

* **G1 (No Oversell):** Fired 10 simultaneous `create_hold` RPC calls for full capacity via `Promise.all` → exactly **1 succeeded**, **9 rejected** with `Not enough seats available (0 remaining)`.
* **G2 (Holds Auto-Release):** Verified expired holds immediately stopped counting toward capacity via lazy expiry-on-read/write once the 2-minute TTL elapsed.
* **G3 (Idempotent Confirm):** Retried `confirm_hold` twice with the same `idempotency_key` → both returned the exact same booking ID (`status: 'CONFIRMED'`), `Exact same booking returned? true`.
* **G4 (Owners Only):** Attempted `confirm_hold` and `cancel_booking` from Account 2 using Account 1's hold ID → both blocked server-side with `Forbidden: hold/booking not found or does not belong to you`.
* **G5 (Exact Reconciliation):** Verified `available = capacity - active_holds - confirmed_bookings` across holds, confirmations, cancellations, expirations, and inside the live Organiser Ledger.

---

## Full Chronological Development Transcript (29 Turns)

| Phase | Turns | Milestones Covered |
|---|---|---|
| **Phase 1** | Turns 1–9 | Challenge breakdown, Supabase vs. alternatives, G1–G5 guarantees, PostgreSQL schema & RPCs, plain-English glossary, SQL setup & API keys |
| **Phase 2** | Turns 10–14 | Single-file `index.html` build, fixing invalid URL path, resolving `createEvent()` DOM collision, fixing missing closing brace `SyntaxError` |
| **Phase 3** | Turns 15–22 | Account roles clarification, live seat count sync, Supabase Realtime Broadcast, G1 race-condition test, G3 idempotency & G4 ownership tests |
| **Phase 4** | Turns 23–29 | Idle session logout fix, disabling email confirmation, input-reset guard, read-only Organiser Ledger with live refresh, expired-hold UI fix, final gap check |

---

### Phase 1: Architecture, Tech Stack & Database Setup (Turns 1–9)

#### Turn 1: Understanding the Challenge (Web App vs. Android App)
**User Prompt:**
> What does this mean? Are they asking to create an Android app, or is a web app sufficient?

**AI Response Summary:**
* A hosted web application (frontend + backend) accessible via a public URL is what they want—not an Android app.
* The core challenge is **backend concurrency and data integrity (G1–G5)**:
  * **G1:** Database-level concurrency control (`SELECT ... FOR UPDATE` or atomic conditional `UPDATE`).
  * **G2:** Automatic TTL hold expiry (lazy expiry-on-read/write or background sweeper).
  * **G3:** Idempotent confirmation using a unique `idempotency_key`.
  * **G4:** Server-side ownership verification on confirm/cancel.
  * **G5:** Exact reconciliation (`available = capacity - active_holds - confirmed_bookings`).
* Recommended a real relational database like PostgreSQL (Supabase, Neon, or Render) over lightweight scripts.

---

#### Turn 2: Evaluating Supabase (Open Source & Free Tier)
**User Prompt:**
> So Supabase is fine? Is it open source or free?

**AI Response Summary:**
* Yes—Supabase is open-source (Apache 2.0 / MIT) with a free tier (500 MB Postgres database, unlimited API requests, 50,000 MAUs, no credit card required).
* Gives real PostgreSQL (for `FOR UPDATE` RPCs), built-in Auth, and Row Level Security (RLS) so a single-file HTML/JS frontend can connect directly via the JS SDK.
* Note: Free projects pause after 7 days of inactivity, so ping the app weekly during grading.

---

#### Turn 3: Comparing Free Database Alternatives with More Storage
**User Prompt:**
> What are other alternatives that might give us more storage?

**AI Response Summary:**

| Platform | Engine | Free Storage | Open Source? | Key Catch |
|---|---|---|---|---|
| **TiDB Cloud (Starter)** | MySQL-compatible | 5 GiB/DB (25 GiB total) | Yes (core) | Database only (no built-in auth/API). |
| **Turso** | SQLite (libSQL) | 5 GB total (100 DBs) | Yes | Database only; no `SELECT FOR UPDATE`. |
| **Prisma Postgres** | PostgreSQL | 2 GB (50 DBs) | Postgres is OSS | Capped at 200k ops/month; DB only. |
| **Neon** | PostgreSQL | 1 GB/project (20 GB) | Yes | Scales to zero after 5 mins; auto-wakes. |
| **Aiven** | PostgreSQL / MySQL | 1 GB | Yes (engine) | ~20 direct connections; no built-in pooling. |

* **Decision:** Stayed with Supabase since 500 MB easily holds 100,000+ booking rows (<30 MB) and includes Auth + RLS out of the box.

---

#### Turn 4: Detailed Breakdown of All 7 Rules & 5 Guarantees
**User Prompt:**
> Hi, could you explain each condition in detail?

**AI Response Summary:**
* Broke down the 7 functional requirements (Accounts, Create Event, Browse, Hold with TTL, Idempotent Confirm, Cancel/Expire, My Bookings) and how each of G1–G5 is enforced in PostgreSQL.
* Recommended treating the `bookings` table as the single source of truth rather than mutating a separate `remaining_seats` column, preventing reconciliation drift (G5).

---

#### Turn 5: PostgreSQL Schema, RLS Policies & RPC Functions (G1–G5)
**User Prompt:**
> Yes

**AI Response & Code Added (`schema.sql`):**
```sql
-- 1. Events Table
CREATE TABLE public.events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name TEXT NOT NULL,
  capacity INTEGER NOT NULL CHECK (capacity > 0),
  created_by UUID NOT NULL REFERENCES auth.users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- 2. Bookings / Holds Table (Single source of truth)
CREATE TABLE public.bookings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_id UUID NOT NULL REFERENCES public.events(id) ON DELETE CASCADE,
  user_id UUID NOT NULL REFERENCES auth.users(id),
  seats INTEGER NOT NULL CHECK (seats > 0),
  status TEXT NOT NULL CHECK (status IN ('HELD', 'CONFIRMED', 'CANCELLED', 'EXPIRED')),
  expires_at TIMESTAMPTZ,
  idempotency_key TEXT UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  confirmed_at TIMESTAMPTZ
);

CREATE INDEX idx_bookings_event_status ON public.bookings(event_id, status, expires_at);
CREATE INDEX idx_bookings_user ON public.bookings(user_id);

-- Row Level Security (G4: Owners Only)
ALTER TABLE public.events ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.bookings ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Authenticated users can view events"
  ON public.events FOR SELECT TO authenticated USING (true);

CREATE POLICY "Authenticated users can create events"
  ON public.events FOR INSERT TO authenticated WITH CHECK (auth.uid() = created_by);

CREATE POLICY "Users can view own bookings"
  ON public.bookings FOR SELECT TO authenticated USING (auth.uid() = user_id);

-- RPC: Place a Hold (G1 Row Lock + G2 Lazy Expiry + G5 Exact Math)
CREATE OR REPLACE FUNCTION public.create_hold(
  p_event_id UUID,
  p_seats INTEGER,
  p_ttl_seconds INTEGER DEFAULT 120
)
RETURNS public.bookings
LANGUAGE plpgsql SECURITY DEFINER AS $$
DECLARE
  v_user_id UUID := auth.uid();
  v_capacity INTEGER;
  v_used INTEGER;
  v_hold public.bookings;
BEGIN
  IF v_user_id IS NULL THEN RAISE EXCEPTION 'Authentication required'; END IF;
  IF p_seats <= 0 THEN RAISE EXCEPTION 'Seats must be greater than 0'; END IF;

  SELECT capacity INTO v_capacity FROM public.events WHERE id = p_event_id FOR UPDATE;
  IF NOT FOUND THEN RAISE EXCEPTION 'Event not found'; END IF;

  UPDATE public.bookings SET status = 'EXPIRED'
  WHERE event_id = p_event_id AND status = 'HELD' AND expires_at <= now();

  SELECT COALESCE(SUM(seats), 0) INTO v_used
  FROM public.bookings WHERE event_id = p_event_id AND status IN ('HELD', 'CONFIRMED');

  IF (v_used + p_seats) > v_capacity THEN
    RAISE EXCEPTION 'Not enough seats available (% remaining)', (v_capacity - v_used);
  END IF;

  INSERT INTO public.bookings (event_id, user_id, seats, status, expires_at)
  VALUES (p_event_id, v_user_id, p_seats, 'HELD', now() + make_interval(secs => p_ttl_seconds))
  RETURNING * INTO v_hold;

  RETURN v_hold;
END;
$$;

-- RPC: Confirm a Hold (G2 Expiry + G3 Idempotency + G4 Owner Check)
CREATE OR REPLACE FUNCTION public.confirm_hold(
  p_hold_id UUID,
  p_idempotency_key TEXT
)
RETURNS public.bookings
LANGUAGE plpgsql SECURITY DEFINER AS $$
DECLARE
  v_user_id UUID := auth.uid();
  v_booking public.bookings;
BEGIN
  IF v_user_id IS NULL THEN RAISE EXCEPTION 'Authentication required'; END IF;
  IF p_idempotency_key IS NULL OR trim(p_idempotency_key) = '' THEN
    RAISE EXCEPTION 'Idempotency key is required';
  END IF;

  SELECT * INTO v_booking FROM public.bookings WHERE id = p_hold_id FOR UPDATE;
  IF NOT FOUND OR v_booking.user_id <> v_user_id THEN
    RAISE EXCEPTION 'Forbidden: hold not found or does not belong to you';
  END IF;

  IF v_booking.status = 'CONFIRMED' AND v_booking.idempotency_key = p_idempotency_key THEN
    RETURN v_booking;
  END IF;

  IF v_booking.status <> 'HELD' THEN
    RAISE EXCEPTION 'Hold cannot be confirmed (current status: %)', v_booking.status;
  END IF;

  IF v_booking.expires_at <= now() THEN
    UPDATE public.bookings SET status = 'EXPIRED' WHERE id = p_hold_id;
    RAISE EXCEPTION 'Hold has expired';
  END IF;

  UPDATE public.bookings
  SET status = 'CONFIRMED', idempotency_key = p_idempotency_key, confirmed_at = now()
  WHERE id = p_hold_id RETURNING * INTO v_booking;

  RETURN v_booking;
END;
$$;

-- RPC: Cancel a Hold or Booking (G4 Owner Check + G5 Safe State Transition)
CREATE OR REPLACE FUNCTION public.cancel_booking(p_booking_id UUID)
RETURNS public.bookings
LANGUAGE plpgsql SECURITY DEFINER AS $$
DECLARE
  v_user_id UUID := auth.uid();
  v_booking public.bookings;
BEGIN
  IF v_user_id IS NULL THEN RAISE EXCEPTION 'Authentication required'; END IF;

  SELECT * INTO v_booking FROM public.bookings WHERE id = p_booking_id FOR UPDATE;
  IF NOT FOUND OR v_booking.user_id <> v_user_id THEN
    RAISE EXCEPTION 'Forbidden: booking not found or does not belong to you';
  END IF;

  IF v_booking.status NOT IN ('HELD', 'CONFIRMED') THEN
    RAISE EXCEPTION 'Cannot cancel booking with status: %', v_booking.status;
  END IF;

  UPDATE public.bookings SET status = 'CANCELLED' WHERE id = p_booking_id RETURNING * INTO v_booking;
  RETURN v_booking;
END;
$$;
```

---

#### Turn 6: Plain-English Glossary of Technical Terms
**User Prompt:**
> Most of the terms you are using I am not familiar with. Maybe I already know the process, but I don't know what it is called.

**AI Response Summary:**
* Translated Concurrency, Race Condition, Row Lock (`FOR UPDATE`), Atomic Update, TTL, Lazy Expiry, Background Sweeper, Idempotency Key, UUID, Reconciliation, RPC, and RLS into plain-English analogies (ticket counters and UPI retries).

---

#### Turn 7: Step-by-Step Supabase Project Setup
**User Prompt:**
> Yes. For that, do we need a frontend UI first to test?

**AI Response Summary:**
* Walked through creating the Supabase project (South Asia — Mumbai), running the SQL setup, disabling email confirmation, and copying the Project URL and `anon` public key before building `index.html`.

---

#### Turn 8: Fixing SQL Editor Syntax Error (JS Mixed into SQL)
**User Prompt:**
> I have pasted all the code you have given. *(Attached screenshot of `ERROR: 42601: syntax error at or near "//"` at line 227)*

<!-- Optional Screenshot: ![SQL Editor Error](screenshots/turn08-sql-error.png) -->

**AI Response Summary:**
* Identified that the frontend JavaScript SDK snippet from Section 3 had been pasted at the bottom of the SQL Editor. Removed everything from `// Browse events` onward so the script ended at `$$;`, and the SQL ran cleanly.

---

#### Turn 9: Locating Supabase Project URL & Public (Anon) Key
**User Prompt:**
> Where can I find the public (anon) key?

**AI Response Summary:**
* Directed to **Project Settings → API Keys / Data API** (or the **Connect → App Frameworks** shortcut) and ensured only the public/publishable key is used in frontend code—never `service_role`.

---

### Phase 2: Frontend Build & Initial Bug Fixes (Turns 10–14)

#### Turn 10: Complete Single-File Frontend (`index.html`)
**User Prompt:**
> Once I have those two keys ready, shall we build the single-file `index.html`?

**AI Response Summary:**
* Generated the complete single-file `index.html` using the Supabase JS SDK (`@supabase/supabase-js@2`) with Sign In / Sign Up, Create Event, Live Events list, My Holds & Bookings with live countdown timers, and in-memory `idempotencyKeys` per hold.

---

#### Turn 11: Fixing `Invalid path specified in request URL`
**User Prompt:**
> Why is this happening? *(Attached screenshot of login error toast + `index.html` line 133)*

<!-- Optional Screenshot: ![Invalid Path Error](screenshots/turn11-invalid-path.png) -->

**AI Response & Fix:**
* Line 133 had `/rest/v1/` appended to `SUPABASE_URL`. Removed it so the Supabase SDK constructs `/auth/v1/` and `/rest/v1/` paths properly:
```javascript
const SUPABASE_URL = "https://kafbgvclntphwqluqsba.supabase.co";
```

---

#### Turn 12: Bug Fix — `Create Event` Button Not Responding (DOM Collision)
**User Prompt:**
> I am not able to click Create. The Create button is not responding. *(Attached screenshot)*

<!-- Optional Screenshot: ![Create Event Bug](screenshots/turn12-create-event.png) -->

**AI Response & Fix:**
* `onclick="createEvent()"` resolved to the built-in browser `document.createEvent()` method instead of the user-defined function. Renamed both to `handleCreateEvent()`:
```html
<button onclick="handleCreateEvent()">Create Event</button>
```
```javascript
async function handleCreateEvent() {
  // ...
}
```

---

#### Turn 13 & Turn 14: Fixing `Uncaught SyntaxError: Unexpected end of input`
**User Prompt (Turn 13):**
> Now the Sign In option is not working.

**User Prompt (Turn 14):**
> *(Attached DevTools Console screenshot showing `Uncaught SyntaxError: Unexpected end of input` at line 360 and `signIn is not defined`)*

<!-- Optional Screenshot: ![Syntax Error Console](screenshots/turn14-syntax-error.png) -->

**AI Response & Fix:**
* A closing curly brace `}` had been accidentally deleted during the `handleCreateEvent()` edit, preventing the `<script>` tag from parsing. Restored the closing brace and verified both Log In and Create Event worked.

---

### Phase 3: Concurrency, Realtime Sync & Verification (Turns 15–22)

#### Turn 15: Clarification — Event Creator vs. Booker Accounts
**User Prompt:**
> I am just asking a doubt: do the person who creates an event and the person who books need to be different?

**AI Response Summary:**
* No—any signed-in account can create events and book seats. Separate accounts are only needed when testing **G4** (unauthorized confirm/cancel) and **G1** (multi-user race conditions).

---

#### Turn 16: Bug Fix — Stale Seat Count Across Two Concurrent Accounts
**User Prompt:**
> See, I am testing in 2 different accounts. It doesn't show the live count even after clicking Hold? *(Attached side-by-side screenshot showing `8/20` on left and `20/20` on right with `Not enough seats available (8 remaining)` toast)*

<!-- Optional Screenshot: ![Stale Count Test](screenshots/turn16-stale-count.png) -->

**AI Response & Fix:**
* Confirmed **G1** worked at the DB level (`8 remaining` rejection), then fixed the stale UI by calling `loadAll()` inside the error branch of `placeHold()` and adding a 3-second polling interval:
```javascript
if (error) {
  loadAll(); // Immediately refresh stale seat count on screen
  return showToast(error.message, true);
}
```
```javascript
setInterval(() => {
  if (currentUser && document.activeElement.tagName !== "INPUT") {
    loadAll();
  }
}, 3000);
```

---

#### Turn 17: Instant Live Updates via Supabase Realtime Broadcast
**User Prompt:**
> Is it possible to automatically show 8 remaining without clicking anything in the second account?

**AI Response & Code Added (`index.html`):**
* Added a Supabase Realtime Broadcast channel so any Hold, Confirm, Cancel, or Create Event immediately signals all other open windows to refresh:
```javascript
const liveChannel = sb.channel("live-seats", {
  config: { broadcast: { self: false } }
});

liveChannel
  .on("broadcast", { event: "refresh" }, () => {
    if (currentUser) loadEvents();
  })
  .subscribe();

function notifyOtherUsers() {
  liveChannel.send({ type: "broadcast", event: "refresh", payload: {} });
}
```

---

#### Turn 18: Testing Concurrent Race Conditions (G1 Console Script)
**User Prompt:**
> If we do this, I think we cannot test for concurrent booking—like if 5 seats are available and my friend and I click at the same time.

**AI Response & Test Script:**
* Explained that Realtime has ~100–300ms latency and evaluators test concurrency directly via API scripts. Provided a browser console script firing 10 simultaneous `create_hold` RPC calls:
```javascript
(async () => {
  const { data: events } = await sb.rpc("get_events_with_availability");
  const eventId = events[0].id;
  const results = await Promise.all(
    Array.from({ length: 10 }, () =>
      sb.rpc("create_hold", { p_event_id: eventId, p_seats: 5, p_ttl_seconds: 120 })
    )
  );
  console.log({
    succeeded: results.filter(r => !r.error).length,
    failed: results.filter(r => r.error).length,
    sampleError: results.find(r => r.error)?.error.message
  });
})();
```
* **Result:** `{ succeeded: 1, failed: 9, sampleError: "Not enough seats available (0 remaining)" }`.

---

#### Turn 19 & Turn 20: Hold Locking Semantics & Rules Review
**User Prompt (Turn 19):**
> If there are 5 seats and I put all 5 on hold, can another request bypass the hold and book them instantly?

**User Prompt (Turn 20):**
> Hey, don't mind—please list those rules and guarantees once again.

**AI Response Summary:**
* Confirmed no bypass is possible: active holds count against capacity (`active_holds + confirmed_bookings <= capacity`), and User B can only book if User A cancels or the 2-minute TTL expires. Reviewed all 7 app rules and G1–G5.

---

#### Turn 21 & Turn 22: Testing & Verifying G3 (Idempotency) & G4 (Owners Only)
**User Prompt (Turn 21):**
> How do I test G3 (Confirm is idempotent) and G4 (Owners only)?

**User Prompt (Turn 22):**
> So is this working? *(Attached two DevTools Console screenshots showing G3 and G4 test outputs)*

<!-- Optional Screenshot: ![G3 & G4 Console Verification](screenshots/turn22-g3-g4-pass.png) -->

**Test Scripts Run & Verified:**
```javascript
// G3 Idempotency Test (PASSED: Exact same booking returned? true)
(async () => {
  const { data: holds } = await sb.from("bookings").select("*").eq("status", "HELD").limit(1);
  const holdId = holds[0].id;
  const sameKey = crypto.randomUUID();
  const first = await sb.rpc("confirm_hold", { p_hold_id: holdId, p_idempotency_key: sameKey });
  const second = await sb.rpc("confirm_hold", { p_hold_id: holdId, p_idempotency_key: sameKey });
  console.log("Exact same booking returned?", first.data?.id === second.data?.id && !second.error);
})();

// G4 Ownership Test from Account 2 (PASSED: Both blocked with Forbidden)
(async () => {
  const VICTIM_HOLD_ID = "PASTE_ACCOUNT_1_HOLD_ID_HERE";
  const stealConfirm = await sb.rpc("confirm_hold", {
    p_hold_id: VICTIM_HOLD_ID, p_idempotency_key: crypto.randomUUID()
  });
  const stealCancel = await sb.rpc("cancel_booking", { p_booking_id: VICTIM_HOLD_ID });
  console.log("Confirm attack:", stealConfirm.error?.message);
  console.log("Cancel attack:", stealCancel.error?.message);
})();
```

---

### Phase 4: Edge Cases, Organiser Ledger & Final Polish (Turns 23–29)

#### Turn 23: Fixing Three Real-World Edge Cases
**User Prompt:**
> Before that, I noticed three things: (1) After leaving the tab idle ~30 mins, Hold stopped responding and Log Out stayed on the same page until refresh; (2) New users are sent an email confirmation link; (3) Live refresh resets my typed seat number back to 1.

**AI Response & Fixes:**
1. **Idle Logout Fix:**
```javascript
async function signOut() {
  await sb.auth.signOut().catch(() => {});
  handleSession(null);
  showToast("Logged out");
}
```
2. **Email Confirmation:** Toggled **Confirm email** OFF in Supabase **Authentication → Providers → Email**.
3. **Seat Input Reset Guard:** Added `if (document.activeElement?.id?.startsWith("seats-")) return;` at the top of `loadEvents()`.

---

#### Turn 24 & Turn 25: Read-Only Organiser Ledger (Without Breaking G4)
**User Prompt (Turn 24):**
> Can we add separate Admin and User roles, and an admin dashboard showing who held, booked, or cancelled and at what time? Please give me an honest answer if I am going overboard.

**User Prompt (Turn 25):**
> Okay, let's create that dashboard—only the event creator can see it, and even the event creator cannot interfere with bookings.

**AI Response & SQL Added (`schema.sql`):**
* Advised against separate Admin/User roles (would add friction for evaluators) and instead implemented a strictly read-only `get_event_ledger` RPC enforced server-side (`v_creator <> auth.uid()`):
```sql
CREATE OR REPLACE FUNCTION public.get_event_ledger(p_event_id UUID)
RETURNS TABLE (
  booking_id UUID, user_email TEXT, seats INTEGER,
  effective_status TEXT, created_at TIMESTAMPTZ,
  confirmed_at TIMESTAMPTZ, expires_at TIMESTAMPTZ
)
LANGUAGE plpgsql SECURITY DEFINER AS $$
DECLARE v_creator UUID;
BEGIN
  IF auth.uid() IS NULL THEN RAISE EXCEPTION 'Authentication required'; END IF;
  SELECT created_by INTO v_creator FROM public.events WHERE id = p_event_id;
  IF NOT FOUND OR v_creator <> auth.uid() THEN
    RAISE EXCEPTION 'Forbidden: only the event creator can view this ledger';
  END IF;

  RETURN QUERY
  SELECT
    b.id AS booking_id,
    u.email::TEXT AS user_email,
    b.seats,
    CASE WHEN b.status = 'HELD' AND b.expires_at <= now() THEN 'EXPIRED' ELSE b.status END AS effective_status,
    b.created_at, b.confirmed_at, b.expires_at
  FROM public.bookings b
  JOIN auth.users u ON u.id = b.user_id
  WHERE b.event_id = p_event_id
  ORDER BY b.created_at DESC;
END;
$$;
```

---

#### Turn 26 & Turn 27: Live-Refreshing Organiser Ledger Modal
**User Prompt (Turn 26):**
> *(Asked about Supabase `DROP FUNCTION` destructive-operation warning and exact placement of View Ledger button inside `loadEvents()`)*

**User Prompt (Turn 27):**
> It is working! One more thing—does the ledger have a live refresh feature? *(Attached screenshot of Organiser Ledger modal)*

<!-- Optional Screenshot: ![Organiser Ledger Modal](screenshots/turn27-organiser-ledger.png) -->

**AI Response & Fix:**
* Ran only the two updated functions in a new SQL query tab, added the creator-only **View Ledger** button inside `loadEvents()`, and wired `refreshLedger()` into both the Realtime Broadcast listener and the 3-second polling interval so open ledger modals update live.

---

#### Turn 28: Bug Fix — Expired Holds Still Showing Confirm & Cancel Buttons
**User Prompt:**
> I encountered a bug: even after the hold is expired, the Confirm Booking and Cancel buttons are still active. *(Attached screenshot)*

<!-- Optional Screenshot: ![Expired Hold UI Bug](screenshots/turn28-expired-buttons.png) -->

**AI Response & Fix (`index.html`):**
* Updated `loadMyBookings()` to compute `effectiveStatus` client-side from `expires_at` so expired holds immediately display `EXPIRED` and hide action buttons:
```javascript
const isExpired = b.status === "HELD" && new Date(b.expires_at).getTime() <= Date.now();
const effectiveStatus = isExpired ? "EXPIRED" : b.status;
const isHeld = effectiveStatus === "HELD";
const isConfirmed = effectiveStatus === "CONFIRMED";
```

---

#### Turn 29: Final Pre-Submission Gap Check
**User Prompt:**
> Are there any bugs, additions, or gaps that I need to update? Otherwise we will proceed to `PROMPTS.md`.

**Final Checklist Completed:**
1. Added complete `schema.sql` (tables, RLS policies, and all 5 RPC functions) to the GitHub repository.
2. Verified **Confirm email** is toggled **OFF** in Supabase Auth settings.
3. Added `README.md` and `PROMPTS.md` to the repository.
4. Kept the GitHub repository private until submission deadline, then switched to public.