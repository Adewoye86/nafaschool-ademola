# Screen Specification: Record Payment and Balance Screen

## 1. Design Principles for Mariama's Environment
- **Target Device & Network:** Low-cost Android phone on slow, intermittent cellular data in Pikine, Dakar.
- **Honest Screen Rule (No Optimistic UI):** The screen must **never** display `"Paid"` or reduce the displayed balance until the Fastify backend confirms the transaction (`HTTP 201` or `200`).
- **Server Authority:** All figures (`fee`, `totalPaid`, `installmentsUsed`, `outstandingBalance`) come strictly from `GET /pupils/:id/balance`. The mobile client performs zero financial math.
- **Safe Retry via `requestId`:** When the user taps **Record Payment**, the client generates a unique `requestId` once and reuses that exact same `requestId` if Mariama taps **Retry** after a dropped connection.

## 2. Five Mandatory Screen States

| State | Trigger Condition | What Mariama Sees on Screen | Controls & Button Behavior |
| :--- | :--- | :--- | :--- |
| **1. Empty** | No pupils exist in the system yet (`404` / empty pupil list). | Clear empty-state card: *"No pupils enrolled yet. Enroll a pupil first to record term fees."* | Payment amount, method selector, and **Record Payment** button are hidden or disabled; **Enroll Pupil** action is shown. |
| **2. Idle** | Pupil loaded (`GET /pupils/:id/balance` returned `200 OK`) and form is ready. | Pupil header (Name, Class), server-computed summary card (**Term Fee:** `55,000` XOF, **Total Paid**, **Installments Used:** `X / 2`, **Outstanding Balance**), `Amount (XOF)` input, and `Method` toggle (`Cash` \| `Mobile Money`). | All inputs enabled; **Record Payment** button active (disabled only if `outstandingBalance === 0`). |
| **3. Loading** | App is fetching balance or waiting for `POST /payments` / payment verification response. | Spinner + status text: *"Contacting server — do not close app. Payment is not confirmed yet."* | Inputs locked (read-only); **Record Payment** button disabled to prevent double taps. **Never** shows `"Paid"`. |
| **4. Success** | Backend returns `HTTP 201 Created` (or idempotent `HTTP 200 OK`) and refreshed balance loads. | Green confirmation card: *"Payment Confirmed by Server"* with server payment ID, amount recorded, method, and updated **Outstanding Balance**. | Form clears amount; displays **Record Another Payment** button returning screen to **Idle** with updated server figures. |
| **5. Error (with Retry)** | Network timeout/drop (`Network request failed`) or server error (`400`, `404`, `409`, `503`). | Red alert banner: *"Payment NOT Recorded — Server did not confirm"* + specific reason (e.g., *"Connection lost"*, *"Invalid amount (400)"*, *"Installment limit reached (409)"*, or *"Database unavailable (503)"*). | User's entered `Amount` and `Method` remain preserved on screen; prominent **Retry** button resends the exact same `requestId` (plus **Edit / Cancel** option). |

## 3. API Contract Mapping
- **Load Screen Data:** `GET /pupils/:id/balance` transitions `Loading` -> `Idle` (or `Empty` / `Error`).
- **Submit Payment:** `POST /payments` with `{ pupilId, amount, method, requestId }` transitions `Loading` -> `Success` (on `201`/`200`) or `Error` (preserving `requestId` for retry).
```[cite: 15, 96]

All internal line breaks inside the Markdown table rows are removed so it renders cleanly on GitHub, and your exact **$D = 2$** values (`55,000` XOF and `2` installments) are filled into **State 2 (Idle)**[cite: 15, 96].