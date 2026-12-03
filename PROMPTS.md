# PROMPTS.md

Log of where the AI was wrong and what I did about it. **Edit this as you go and add your own entries - the judges read yours, not mine.**

## 1. Test asked for more seats than the API allows
- **Prompt:** "Build the booking backend, test G1-G5 under concurrency."
- **AI mistake:** The first test run re-held all 20 seats in a single request, but the API caps one hold at `MAX_SEATS_PER_HOLD=10`. The test failed with a 400 and then crashed on a missing `hold` key.
- **Fix:** The server was right and the test was wrong. The test now takes two holds of 10 seats each. I kept the cap, since one user holding the whole event is a fairness problem.

## 2. Brand imitation
- **Prompt:** "Wonderla ticket booking system ... put Wonderla hyd photo."
- **AI decision:** The app is branded as a neutral "ParkPass Hyderabad" with a footer saying it is an independent demo, not a copy of Wonderla's site or logo. It also did not scrape or embed a Wonderla photo, because it could not download one and the image is not ours to use.
- **What you do:** Drop your own licensed photo at `hero.jpg` next to `server.py`. The page uses it automatically and falls back to `hero.svg`.

## 3. Places the AI could have faked G1 (and didn't)
- An `if remaining >= n` check in Python would pass a single-threaded test and fail under load.
- Inventory is claimed with `UPDATE events SET remaining = remaining - ? WHERE id=? AND remaining >= ?` inside `BEGIN IMMEDIATE`. The table also has `CHECK(remaining >= 0 AND remaining <= capacity)` as a backstop.
- `/reconcile` recomputes availability from the hold and booking rows and compares it with the counter. A drift would show up there.

## 4. TODO - add your own
- Anything the AI got wrong while you deployed or changed things. Add each entry as you hit it.

## 5. Logging and deployment fixes
- **Issue found:** HTTP access logging was explicitly disabled (`log_message` discarded all messages), unexpected API errors and SQLite errors were not written to logs, and the background expiry sweeper silently swallowed every exception. Internal exception details were also returned to API clients.
- **Fix:** Added timestamped Python logging, request/error records without logging authorization headers, stack traces for unexpected failures and sweeper failures, periodic sweep summaries, and generic 500/503 responses that keep internal details in server logs.
- **Additional build issue:** The Dockerfile used `COPY hero.jp[g] ./`, which fails when the optional `hero.jpg` is absent. It now copies the build context, so the app builds with the SVG fallback and includes `hero.jpg` when supplied.
- **Verification:** `python3 -m py_compile server.py test_concurrency.py` succeeds and all 14 G1-G5/concurrency checks pass.
