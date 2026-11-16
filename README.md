# Author Royalty Dashboard & Royalty Summary System

A Bubble.io application for authors to view their royalty data, and for BookLeaf's operations team to generate and send AI-written royalty summary emails. An n8n workflow receives each request from Bubble, uses Google Gemini to write the email, and returns the result. Bubble saves the result to a Notification Log.

- **Bubble app:** database, UI, authentication, privacy rules, and the button workflow
- **n8n workflow:** `BookLeaf Royalty Summary`, which validates the request, generates the email with Gemini, and returns the subject and body
- **Demo:** [https://drive.google.com/file/d/1gZRAIcq5ZvOyEcQa8h0xQ61y7pTEAbHA/view?usp=sharing]
- **Live app:** [https://bookleaf-royalty-portal-85563.bubbleapps.io/version-test/]

---

## 1. Assignment coverage

| Requirement | Status |
|---|---|
| Database for Authors, Books, royalty data, and statuses | Implemented |
| Author portal: login, My Books, Royalty Overview with totals | Implemented |
| Author portal: royalty status badge (green, yellow, red, plus grey for in production) | Implemented |
| Admin portal: author list with search and city filter | Implemented |
| Admin portal: author detail with books and royalty figures | Implemented |
| Admin portal: "Generate & Send Royalty Summary" button | Implemented |
| Admin portal: notification log | Implemented |
| Admin portal: payout status filter (Fully paid / Pending / Overdue) | Partial.|
| Admin portal: per-book and author-level royalty badges | Implemented |
| Admin portal: bulk "Send summaries to all authors with pending royalties" | Not implemented (see section 10) |
| Privacy rules: authors see only their own data, admins see all | Implemented and tested with two author logins and one admin login |
| n8n workflow: webhook, validation, AI generation, parsing, response | Implemented and tested with live Gemini output |
| Webhook security (shared secret header) | Implemented |
| Error handling: invalid payload, AI errors, rate limits, Bubble-side failure | Implemented. The 429 and parse-failure branches are not triggered live. |
| Idempotency for duplicate clicks | Not implemented. Admins must click once and wait (see section 10). |
| Email sending to the author (bonus) | Not implemented. The summary is stored in the Notification Log. |

---

## 2. Architecture

```
Admin browser (Bubble page: author_detail)
  │
  │ 1. Admin clicks "Generate & Send Royalty Summary"
  │    Bubble workflow "Detail notify":
  │      a. Create NotificationLog (status = Pending)
  │      b. API Connector call "royalty_summary" (POST)
  ▼
n8n production webhook  /webhook/royalty-summary
  │  2. Header Auth checks x-api-key
  │  3. Validate Payload (log_id, author.name, totals)
  │  4. Build AI Input (readable "Author data:" text)
  │  5. Gemini writes JSON: { subject, body }
  │  6. Parse AI Output (strip code fences, check fields)
  │  7. Respond to Webhook: status, log_id, email_subject, email_body
  ▼
Bubble (same button workflow, after the call)
  c. If body's status is "success":
       NotificationLog → Success, with subject, body, completed_at
  d. Otherwise, or if the call fails:
       NotificationLog → Failed, with a short error message
```

**Why the flow is split this way.** The brief describes n8n updating Bubble's Notification Log through the Workflow API. On Bubble's free plan, the Workflow API returns "This application does not expose an API. Please upgrade your Bubble subscription." Instead, Bubble makes the call, receives the result, and writes the log itself. The log states (Pending, Success, Failed) and the data saved to them are the same as the brief describes. Only the direction of the final write changed.

**Why the call runs from the button's workflow.** An earlier version scheduled a backend workflow to make the call. That scheduled run never reached n8n, and the debugger could not show why. Calling the API directly from the button workflow makes each step visible in Bubble's Step-by-step debugger, and it works.

---

## 3. Bubble data model

I used one table per real-world entity, with links for relationships. Dataset fields that are only meaningful on a book stay on the book, and the royalty values are stored as numbers so Bubble can sum them.

### Author
| Field | Type | Why |
|---|---|---|
| author_id | text | Matches the dataset (AUTH001 to AUTH010). Useful for checking imports. |
| name, email, phone, city | text | From the dataset. |
| joined_date | date | From the dataset. |
| payout_status | option set (Fully paid, Pending, Overdue) | Used by the admin filter. Set by hand for the sample data (see section 10). |

### Book
| Field | Type | Why |
|---|---|---|
| author | Author (link) | Every book belongs to one author. The author portal and the summary both depend on this link. |
| book_id, title, isbn, genre | text | Descriptive fields from the dataset. |
| status | text | Published & Live, or an In Production stage. Drives the in-production badge and the AI's status line. |
| publication_date | date | Empty for books in production. Used for the "never paid" overdue rule. |
| mrp | number | Empty for books in production. Defaults to 0 in the books list. |
| author_royalty_per_copy | number | From the dataset. |
| total_copies_sold, total_royalty_earned, royalty_paid, royalty_pending | number | Stored as numbers, not text, so Sum formulas and badge conditions work. |
| last_royalty_payout_date | date | Empty if the book was never paid. Used for the 90-day overdue rule. |
| print_partner, available_on | text, list of text | Shown on My Books. |

I kept `royalty_pending` as a stored field, even though it could be calculated from earned minus paid. It matches the dataset, and the badge and summary read the same value. Storing it also made the data easy to check against the JSON.

### User
| Field | Type | Why |
|---|---|---|
| role | option set (author, admin) | Decides which pages a login can use and which privacy rules apply. |
| author | Author (link) | Links an author login to its own Author record. Empty for admins. |

Bubble creates the email and password fields for login.

### NotificationLog
| Field | Type | Why |
|---|---|---|
| author | Author (link) | Lets the admin see every summary for an author. |
| status | text (Pending, Success, Failed) | The state of one summary request. |
| requested_by, requested_at | User, date | Who clicked the button, and when. |
| completed_at | date | Set on Success or Failed. |
| email_subject, email_body | text (multi-line) | The generated email, saved for review. |
| error_message | text | A short, fixed message on failure. |

Each button click creates a new log, so the table is also the history of summaries.

### PayoutSchedule
| Field | Type | Why |
|---|---|---|
| payout_date | date | Lets Bubble find the next payout after today. |
| payout_date_iso | text, e.g. 2027-02-14 | Sent to n8n as `next_payout_date`. |
| payout_date_label | text, e.g. 14 February 2027 | Used in the `payout_note` sentence. |

Rows are 14 Feb 2027, 15 May 2027, 14 Aug 2027, 14 Nov 2027, and 14 Feb 2028. They follow the Knowledge Base rule: royalties are calculated quarterly and paid within 45 days of the quarter ending. Quarter ends of 31 Dec, 31 Mar, 30 Jun, and 30 Sep map to 14 Feb, 15 May, 14 Aug, and 14 Nov. The table needs more rows before 14 Feb 2028. Storing the schedule as data keeps the date rule out of Bubble's conditions, which were hard to write for a yearly cycle.

---

## 4. Privacy rules

- **Author:** a logged-in author can view only the Author record linked to their own User.
- **Book:** visible only when the book's author is the logged-in user's author. Admins can view all books.
- **NotificationLog:** admins can view and create logs. Authors cannot see the log table.
- **User:** each user can view their own record.

I tested this by logging in as two different authors and as the admin. Each author saw only their own books and figures, and the admin saw all ten authors and eighteen books.

---

## 5. Bubble pages

### Author portal
- **My Books:** a repeating group of the logged-in author's books. Each card shows title, genre, ISBN, publication date, status, MRP, platform availability, copies sold, earned, paid, pending, and last payout.
- **Royalty badge (per book):** a text element inside the card. Its conditionals, in order, are:
  1. **Pending (yellow):** `royalty_pending > 0`
  2. **Overdue (red):** `royalty_pending > 0` and `last_royalty_payout_date` is more than 90 days ago
  3. **Overdue (red):** `royalty_pending > 0`, no payout, and `publication_date` is more than 90 days ago
  4. **Paid up (green):** `royalty_pending is 0`
  5. **In production (grey), last:** `publication_date` is empty, or status contains "In Production"

  Bubble applies every true conditional in order, so the in-production rule goes last to override Paid up for books with zero pending.
- **Totals:** Sum formulas over the author's books, not typed values.

### Admin portal
- **Authors list:** a repeating group of all authors with name, city, books, total earned, total pending, and payout status. It has search by name, a city filter, and a payout status filter.
- **Author detail:** the author's books table with royalty figures, the Generate & Send Royalty Summary button, and the author totals.
- **Notification log:** a list of NotificationLogs, showing author, status, and timestamps.

### Generate & Send Royalty Summary (button on Author detail)
The button workflow, "Detail notify", runs these steps:

1. **Set message** (if a summary is already pending, show a notice). This check was removed because it blocked later clicks. See section 10.
2. **Create a new NotificationLog** with author = this author, status = Pending, requested_by = Current User, requested_at = now.
3. **Call `royalty_summary`** through the API Connector. This is a POST to the n8n production webhook with these parameters:
   - `log_id`: the new log's unique ID
   - `author_id`, `author_name`, `author_city`: from the log's author
   - `total_earned`, `total_paid`, `total_pending`: Sum formulas over the author's books
   - `books_json`: a JSON array of the author's books (see below)
   - `next_payout_date`, `payout_note`: from PayoutSchedule
4. **If the response body's status is success:** change the log to Success, saving `email_subject`, `email_body`, and `completed_at`.
5. **If the status is not success, or the call fails:** change the log to Failed, with the error message "Could not generate summary. Please try again."

The API Connector's `x-api-key` header is marked Private, so the shared secret is not visible in the browser.

**The books list.** Bubble builds `books_json` from a search for the author's books, formatted as text. Each book is one JSON object with title, status, MRP, copies sold, royalty earned, paid, and pending. Text fields are in quotes, and numbers are not. Any empty numeric field must have a default (`:defaulting to 0`), because an empty value such as `"mrp": ,` makes the whole body invalid JSON. Books in production are included, so the AI can mention them.

### Payout date and note
`next_payout_date` is the first PayoutSchedule date after the current date and time. `payout_note` uses the same search and the label field. Both come from the schedule, not from each book's last payout date, because the brief asks for the next payout based on the quarterly cycle.

---

## 6. Bubble ↔ n8n integration

**Request.** Bubble sends a POST with JSON to `/webhook/royalty-summary`. The request includes the `x-api-key` header, and the body has `log_id`, `author` (`author_id`, `name`, `city`), `totals`, `books`, `next_payout_date`, and `payout_note`. The author's email and phone are not sent, so they cannot reach the AI.

**Response.** n8n replies with one of these bodies:

```json
{ "status": "success", "log_id": "...", "email_subject": "...", "email_body": "..." }
```

```json
{ "status": "failed", "error_message": "..." }
```

Bubble reads these fields under `body`, because the API Connector wraps the response. The Bubble step conditions check `body's status`.

**Security.** The webhook uses n8n's Header Auth, with the shared secret stored in the "BookLeaf Webhook Secret" credential. A request with the wrong or missing key is rejected with HTTP 403 before any other node runs. The Gemini key is stored in the "Gemini API" credential. Neither key appears in the workflow JSON, the README, or the Bubble call's visible fields.

**Why no callback from n8n to Bubble.** The brief's design has n8n calling Bubble's Workflow API to update the log. The free Bubble plan blocks that. Bubble now saves the result itself. Everything n8n needs to return is in the response, so no second network call is needed.

---

## 7. n8n workflow: BookLeaf Royalty Summary

The workflow is in `BookLeaf_Royalty_Summary.json`. Import it into n8n, select the two credentials, and publish it.

| # | Node | What it does |
|---|---|---|
| 1 | **Webhook** | Receives POST on `/royalty-summary`. Header Auth checks `x-api-key` against the "BookLeaf Webhook Secret" credential. Requests with a wrong or missing key are rejected before any other node runs. |
| 2 | **Validate Payload** (IF) | Checks that `log_id`, `author.name`, and `totals` exist. An empty `books` array is allowed. Failing requests go to the failure path with "Invalid payload". |
| 3 | **Build AI Input** (Code) | Turns the payload into a readable "Author data:" block with the author, totals, each book's fields, the next payout date, and the payout note. Empty values are written as "not provided". Only the agreed fields are copied, so email and phone never reach the AI. |
| 4 | **Generate Summary with Gemini** (Basic LLM Chain) | Sends the system prompt and the author data to Gemini. Its error output goes to the failure path. |
| 5 | **Google Gemini Chat Model** (sub-node) | Model `models/gemini-3.5-flash-lite` through the "Gemini API" credential. Temperature 0.2, max output tokens 1000. |
| 6 | **Parse AI Output** (Code) | Removes any markdown code fence, parses the JSON, and checks that `subject` and `body` are non-empty strings. Otherwise it throws "AI returned invalid format". |
| 7 | **Respond to Webhook (Success)** | Returns HTTP 200 with `status`, `log_id` (from the original request), `email_subject`, and `email_body`. |
| 8 | **Build Failure Details** (Set) | The shared failure entry point. Sets a short `error_message` and an `http_status`: 400 for invalid payload, 429 for a Gemini rate limit, and 500 for other AI failures. Never includes keys, tokens, or stack traces. |
| 9 | **Respond to Webhook (Failure)** | Returns the status code from Build Failure Details with `{ "status": "failed", "error_message": "..." }`. |

**Routing.** Validation failures and AI errors both go to Build Failure Details, so there is one failure reply. The Gemini node and Parse AI Output have "continue on error" outputs, so a failure there goes to the failure path instead of stopping the run.

---

## 8. Prompt strategy

The system prompt does four jobs.

1. **Sets the role and tone.** It describes BookLeaf as a self-publishing company and requires empathetic, professional language. It says authors are partners, not customers to be managed, and that the email should acknowledge the author's situation before giving figures.
2. **Limits the AI to the data it's given.** It says to use only the data in the user message, never to invent figures, dates, or policies, and to copy numbers exactly. It also says which field to use for each per-book figure, so the AI does not take the author total for a book line. An early version did exactly that, and I fixed it with this rule.
3. **Grounds policy statements in the Knowledge Base.** The Royalty, ISBN, Printing, Distribution, Production, and tone sections from Assignment 1 are included as reference text, so the payout explanation matches BookLeaf's policy.
4. **Defines the output shape.** The AI must return only a raw JSON object with `subject` and `body`, with no markdown and no commentary. The body follows a fixed order: greeting, purpose, per-book summary for published books, totals, payout timing (or an all-paid message), a status line for books in production, a dashboard line, one next step, and a closing signed by the team.

**What the AI does not do.** Bubble calculates every total, badge, payout date, and note. The AI only words the email. This keeps the figures reliable and easy to check against the dataset. The Parse AI Output node also rejects anything that is not the right JSON, so raw text never reaches Bubble.

**Settings.** Temperature 0.2 keeps wording stable across runs. Gemini counts its internal reasoning toward the 1000 token limit, so a long email may be cut off. If that happens, raise the limit to about 2000.

**Checked output.** Meera Nair's email listed both books with the correct figures and totals (25,295 earned, 22,240 paid, 3,055 pending) and a payout date of 14 February 2027. Farhan Sheikh, who has no pending royalties, received the all-paid message and no payout date.

---

## 9. Error handling

| Case | HTTP status | Returned to Bubble | Bubble log state |
|---|---|---|---|
| Success | 200 | `status: success`, subject, body | Success |
| Wrong or missing `x-api-key` | 403 | Rejected by Header Auth | Failed (call error) |
| Missing `log_id`, `author.name`, or `totals` | 400 | `status: failed`, "Invalid payload" | Failed |
| Gemini rate limit (HTTP 429) | 429 | "AI rate limit reached, try again shortly" | Failed |
| AI output is not valid JSON, or subject or body is empty | 500 | "AI returned invalid format" | Failed |
| Other Gemini errors | 500 | "AI generation failed" | Failed |
| Malformed request body (e.g. an empty number in `books_json`) | 400 | "Invalid payload" | Failed |

Principles behind the design:

- **No silent failures.** Every error produces a Failed log with a readable message.
- **No internal details leave n8n.** Error messages are fixed strings. The raw error object is never returned.
- **No retry loops.** A rate-limited request fails immediately, so the admin can try again later.
- **Bubble always gets an answer.** If the call fails or times out, the button workflow still runs the failure step, so the log never stays Pending. This requires the "Include errors in response and allow workflow actions to continue" option on the API call.

**Notes on the 403.** The brief's general pattern says 401 for an unauthorised request. n8n's built-in Header Auth returns 403 for a wrong key. I kept n8n's behaviour and documented it here, rather than adding a custom check node.

---

## 10. Known limitations and deviations from the brief

1. **Bulk trigger not implemented.** The brief requires a button that sends summaries to every author with pending royalties. I built the single-author flow, which works end to end. A bulk version was attempted, but the scheduled backend hop did not reach n8n in the time available. The intended design is one direct call per eligible author (nine of ten; Farhan Sheikh has no pending royalties), run one at a time to respect Gemini's free-tier rate limit.

2. **Payout status filter uses a manually entered field.** The `payout_status` field on Author is set by hand for the sample data: Farhan Sheikh is "Fully paid" and the other nine are "Overdue". The badge is calculated from the book data and is correct. In production, `payout_status` should be calculated with the same rules as the badge, either by a scheduled Bubble workflow or from the book data.

3. **Workflow API replaced.** The brief's callback from n8n to Bubble is replaced by Bubble writing the log from n8n's response. The states and saved data are the same.

4. **No duplicate-click guard.** An earlier version blocked any second click for five minutes. It hid real problems and was removed. Admins should click once and wait for the result.

5. **Books in production have zero royalty figures.** Their MRP defaults to 0 in the books list. This is a placeholder for the JSON, not a real price. The email uses only the status line for these books.

6. **No email sending to authors.** The summary is generated and stored in the Notification Log. Sending it to the author's address is a bonus item. The author's email is deliberately not sent to n8n.

7. **Payout dates are a fixed schedule table.** The PayoutSchedule table must be extended before 14 February 2028.

8. **The books list is built in Bubble.** A stray quote or an empty value breaks the request. After changing book fields, check the books preview.

9. **Initialize uses sample values.** The API Connector's Initialize test uses fixed sample values. The live button passes real values from the page.

---

## 11. Challenges and learning process

I had not used Bubble before this assignment. My learning went in three phases.

**Phase 1: understanding the data model and privacy.** Bubble's data types, links, and privacy rules work differently from a SQL schema. I learned that a privacy rule on one type affects what a workflow can read on another, and that a backend workflow may ignore privacy rules only if it is set to.

**Phase 2: building the button workflow.** The hardest part was Bubble's dynamic values. Many fields looked correct in the editor but broke at runtime. Examples:
- A text placeholder typed by hand is sent literally. It must be a blue dynamic tag.
- A date format with the wrong letter case (`mm` for minutes, not `MM` for months) produced invalid dates.
- Making a parameter "Private" hid it from the workflow step, which made it look missing.
- Editing a value after it was linked sometimes left a red "not found" reference that needed re-selecting.

I used Bubble's debugger in Step-by-step mode to see each step's result. I also used n8n's Executions tab to see the exact body that arrived.

**Phase 3: the hidden backend hop.** A scheduled backend workflow was the wrong structure for this flow. It ran in the background, its steps were not visible in the debugger, and it never reached n8n. Calling the API directly from the button workflow fixed the single-author flow.

**Other problems I solved:**
- **An empty number in the JSON.** One in-production book had a null MRP, so the books list contained `"mrp": ,`. n8n rejected the request as "Invalid payload". The fix was a default of 0 on that field. The debugger showed the exact text that caused the problem.
- **Badge rules.** I rebuilt the badge conditionals from the brief's rules, and the order of conditionals turned out to matter because Bubble applies every true one.
- **Gemini model choice.** Anthropic has no ongoing free API tier, so I used Gemini. The model list changed during development, so I picked from the live list in the n8n node rather than from memory.
- **AI figure errors.** The first summary used the author's total in a book line. I fixed this with an explicit rule in the system prompt that says which field each per-book figure uses.

**What I'd do differently.** I'd check that the data types and their fields exist before building the UI, and test the body with a tool like jsonlint before testing the full button. I'd also avoid the backend hop from the start, and use a single source for the payout status rather than a second copy.

---

## 12. Setup

### n8n
1. Create a **Header Auth** credential named **BookLeaf Webhook Secret**, with the header name `x-api-key` and a long random value.
2. Create a **Google Gemini (PaLM) API** credential named **Gemini API**, with a key from Google AI Studio.
3. Import `BookLeaf_Royalty_Summary.json`, select both credentials on the Webhook and Gemini nodes, and publish the workflow.
4. Copy the production webhook URL: `https://bookleaf-publishing.app.n8n.cloud/webhook/royalty-summary`.

### Bubble
1. Create the data types and fields in section 3.
2. Import the authors and books. Bubble's free plan does not support CSV upload, so entry was by hand.
3. Set the privacy rules in section 4.
4. Create the API Connector call `royalty_summary`:
   - Method: POST
   - URL: the n8n production webhook URL
   - Header: `x-api-key` with the shared secret, marked Private
   - Body: JSON, with the parameters from section 5
   - Option: "Include errors in response and allow workflow actions to continue" ticked
5. Build the Generate & Send workflow on the Author detail page, as described in section 5.
6. Create the PayoutSchedule rows, and set `payout_status` for each author.

### Test
1. Log in as an author (Priya Sharma) and check that only her two books are visible.
2. Log in as the admin, click Generate & Send for Meera Nair, and check that the NotificationLog moves from Pending to Success with a subject and body.
3. Turn the n8n workflow off, click again, and check that the log shows Failed with the error message.
4. Send an invalid body (for example, remove `log_id` from the API call's test) and check for a 400 response.

---

## 13. Demo

- Recording (3 to 5 minutes): [https://drive.google.com/file/d/1gZRAIcq5ZvOyEcQa8h0xQ61y7pTEAbHA/view?usp=sharing]
- Covers: the author portal with royalty badges, the admin Authors list, one Generate & Send run, the n8n execution, and the Notification Log update.

---

## 14. Test accounts

| Role | Login | Password |
|---|---|---|
| Author (Priya Sharma) | priya.sharma@email.com | Author@123 |
| Admin | admin@bookleaf.com | Admin@123 |

Test passwords are for this submission only. Do not reuse them.

---

## 15. Repository contents

```
README.md                          this document
BookLeaf_Royalty_Summary.json      exported n8n workflow (no secrets)
```

The Bubble app is hosted on Bubble, so it is not stored as code here. Access is shared through the Bubble editor invitation.
