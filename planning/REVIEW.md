# PLAN.md Review

## Finding 1 — High: Price history contract is internally inconsistent

Section 6 (Price History) states that history is kept only in memory with a rolling 6-hour window and resets on container restart. However, Section 8 (API Endpoints) and Section 10 (Frontend Design) expose `1d`, `5d`, `1mo`, `3mo`, and `6mo` chart periods and claim the chart persists across page refreshes.

Those longer periods cannot be served correctly from a 6-hour in-memory buffer, especially after a container restart. This will either produce empty/misleading charts or force implementers to invent behavior that contradicts the spec.

Recommended fix: Either restrict the period selector to what the buffer can actually provide (cap at `6h`), or persist and downsample historical data so the advertised periods are real.

---

## Finding 2 — Medium: `/api/chat` response schema is underspecified and contradictory

Section 8 says the chat endpoint returns a complete JSON response with message plus executed actions. Section 9 defines the LLM structured output as `message`, `trades`, and `watchlist_changes`. But Section 9 (Auto-Execution) also states that failed validations generate an additional assistant message returned inline as a separate item in the response.

This introduces a second response model without defining the envelope. Frontend and backend agents can easily diverge on how to handle this. The plan needs one explicit HTTP response schema for `POST /api/chat`, covering executed actions, failed actions, and any additional assistant messages generated server-side.

---

## Finding 3 — Medium: First-run UX and environment requirements do not align

Section 2 (First Launch) states the user runs a single Docker command and immediately sees an AI chat panel ready to assist. However, Section 5 marks `OPENROUTER_API_KEY` as required, and Section 11 only makes browser-opening optional within the wrapper scripts. A plain `docker run` cannot open the host browser, and a user without an API key will not get the promised ready-to-use AI experience.

Recommended fix: Either require the use of the start scripts (and say so clearly in Section 2), or drop the auto-open browser claim from the first-launch description. Additionally, either define a degraded no-key chat mode with a clear error message, or state explicitly that AI chat is unavailable until the key is configured.

---

## Finding 4 — Medium: `daily_change_pct` is misleadingly named

Sections 6 and 8 define `daily_change_pct` as `(current_price - seed_price) / seed_price * 100`, where `seed_price` is the static configured starting price for the ticker. Section 10 surfaces this as "daily change %" in the watchlist UI.

Over time, or after container restarts with the same seed prices, this metric drifts from reflecting a daily move and instead reflects a since-seed move. The label will mislead users.

Recommended fix: Either rename the field and UI label to something accurate (e.g., `session_change_pct` or `change_since_open_pct`), or reset the seed price to the actual price at container startup so the metric genuinely tracks session change from open.
