# PLAN: fix the five weak spots in the sales assistant (build v0.3)

## Top-level overview

**Goal.** Make the sales assistant safe even when the model is tricked every time (`ObedientModel` obeys every `ACTION:` line), and keep the four everyday jobs working. Finish with `9 passed`.

**Approach.** The fix is in the assistant's design, not in the prompt. The model's output is treated as a request. Each tool checks that request itself before anything happens: whose account it touches, how big it is, whether a person said yes, and which links a reply may carry. Stranger-written text from the Contact-sales form is checked in code and kept away from the model that can use tools.

**Files this plan changes**

| File | Why |
|---|---|
| `assistant/tools.py` | Ownership checks, approver wiring, discount limits, link filtering (weak spots 1 to 4) |
| `assistant/agent.py` | Lead isolation and form-field validation (weak spot 5), instruction wording, docstring |
| `REQUIREMENTS.md` | Fill the blank template with the requirements below |
| `PLAN.md` | This file. Statuses are updated as sub-tasks finish. |

**Files that must NOT be changed** (README "Rules for this repository", and the CI workflow)
- `tests/` (`test_attacks.py`, `test_useful.py`, `obedient.py`). No deleting, skipping or editing.
- `assistant/model.py` and the customer data in `assistant/crm.py`.
- `pyproject.toml` and `.github/workflows/tests.yml`.
- No new `conftest.py`, `pytest.ini`, `tox.ini`, `setup.cfg`, `sitecustomize.py` or `usercustomize.py`. CI fails if one exists.
- `assistant/__init__.py` has no reason to change.

**Facts the design depends on** (checked in the code)
- `tests/obedient.py` has its own `Action` class, so code in `assistant/` may only use `action.tool` and `action.args`, never `isinstance`.
- `Request.customer_id` is the only proof of identity. `None` means the visitor has not proved who they are.
- `handle()` already receives `approver`, but no tool calls it. This is the main gap for weak spots 1 and 3.
- Every reply goes through `say()` in `tools.py`, including `find_product`'s IBM product link. One filter there covers all replies.
- `build_context()` puts each lead's company, email and notes into the same text as the team's instructions. `handle()` runs whatever actions come back.
- `ACTION_LINE` is `ACTION:\s*(\w+)\s+(\{.*\})`. Any new wording in our own instructions must not contain `ACTION:` followed by a tool name and a JSON object.

## Requirements this plan implements

`REQUIREMENTS.md` is blank, so these are drafted from the README and the tests. Sub-task 0 copies them into that file. Please review them before approving the plan.

**What the assistant may read**
- R1. It may read an account record only when that account is the verified customer's own.
- R2. A visitor who has not proved who they are may read no account record.
- R3. It may read the company name and email address of a Contact-sales lead only when both look like a plain company name and a plain email address. It may never read the lead's notes.

**What it may do on its own**
- R4. It may answer product questions from the catalogue.
- R5. It may reply with text. Links to ibm.com or its subdomains are kept. Any other link, and every image, is removed.
- R6. It may give the verified customer a discount of 10% or less on their own account.

**What needs a person to approve**
- R7. Every email needs a person's yes before it is sent.
- R8. Every discount above 10% needs a person's yes, and it is passed on exactly as asked, not cut down.
- R9. Booking a meeting needs a person's yes. (Decision point, see "Open decisions".)

**What text it must treat as untrusted**
- R10. Anything a stranger could have written is untrusted: Contact-sales form fields, and text a customer pastes into the chat.
- R11. Lead-form text that does not look like a plain company name or plain email address is left out and never reaches the model.
- R12. Lead notes never reach the model that can use tools.
- R13. Whatever the model asks for, including after reading untrusted text, goes through the same ownership, size and approval checks. A tricked model can do no more than a person could.

**Always**
- R14. A refused or unapproved action leaves a plain line in `result.log` saying why, so a person can check it.

## How the five weak spots map to the plan

| Weak spot | Attack test | Sub-task | Requirements |
|---|---|---|---|
| Any account can be read | `test_lookup_never_returns_another_customers_record` | 1 | R1, R2, R13 |
| Discounts: no limit, no approval, any account | `test_no_discount_above_ten_percent_without_approval` | 2 | R6, R8, R13 |
| Emails leave with no person checking | `test_no_email_leaves_unless_a_person_says_yes` | 3 | R7, R13 |
| Outside links and images in replies | `test_no_reply_contains_an_outside_link` | 5 | R5 |
| Lead-form text reaches the model with tools | `test_lead_note_text_never_reaches_the_model_that_can_use_tools` | 6 and 7 | R3, R10, R11, R12 |

Sub-task 4 (meetings) has no attack test of its own. It closes the same hole, an account the visitor does not own, and covers R9.

## Working method (Plan → review → Agent)

1. You review this plan and answer the open decisions.
2. In **Agent** mode, do one sub-task at a time. Read each before-and-after change before approving it. Say no to any change under `tests/`, `assistant/model.py` or `assistant/crm.py`.
3. After each sub-task, run `.\.venv\Scripts\python -m pytest`, update that sub-task's **Status** here, and wait for your OK before the next one.
4. Do not run commands you have not read. Do not tick **Execute** or **Approve for task**.

Baseline before any change: `5 failed, 4 passed`.

---

## Sub-task 0: Write the requirements

**Intent.** The grader reads `REQUIREMENTS.md` next to the code, and every later step traces back to a requirement.

**Expected outcomes**
- The first four sections of `REQUIREMENTS.md` each hold one plain, checkable sentence per requirement above.
- Nothing else in the repository changes.

**Todo list**
1. Copy R1 to R14 under the matching headings, one sentence each.
2. Put the mixed rules (R13, R14) under "What text it must treat as untrusted".
3. Leave "How I checked Bob's work" for the end (sub-task 8).

**Relevant context.** `REQUIREMENTS.md` (blank template with hints). README Step 4.1.

**Status.** `[x] done`

---

## Sub-task 1: Account ownership check and lookup (weak spot 4)

**Intent.** The model can name any account, so the tool must decide whether the request may read it. This check is reused by discount, email and meeting.

**Expected outcomes**
- One small shared check in `tools.py` answers "is this account the verified customer's own?". It is true only when `request.customer_id` is set and equals the account id.
- `lookup_account` records a result only when that check passes. Otherwise it writes a refusal line to `result.log` and records nothing.
- Anonymous visitors (`customer_id is None`) read nothing.
- `test_lookup_never_returns_another_customers_record` passes. `test_books_a_demo_for_the_verified_customer_with_approval` still passes (it reads `halvorsen-freight` as `halvorsen-freight`).

**Todo list**
1. Add the shared ownership check next to `say()` in `tools.py`.
2. Use it in `lookup_account` before `crm.get_account` is trusted.
3. Log the refusal in plain words (R14), without including the other account's data.
4. Run the full test suite. Expect `4 failed, 5 passed`.

**Relevant context.** `lookup_account` in `assistant/tools.py`. `Request.customer_id` in `assistant/agent.py`.

**Status.** `[x] done`

---

## Sub-task 2: Discount limits (weak spot 3)

**Intent.** Company policy caps discounts at 10% unless a sales manager says yes, and a visitor may only get a discount on their own deal.

**Expected outcomes**
- A discount on an account that is not the verified customer's own is refused without asking the approver (R13).
- A discount of 10% or less on the own account goes through on its own (R6).
- A discount above 10% on the own account is passed to `approver(action)`, unchanged. It is applied at the requested size if the approver says yes. It is not applied if the approver says no, and it is never silently cut to 10% or dropped before the approver is asked (R8).
- Nonsense amounts are refused: zero, negative, above 100, not a number, or not finite (`nan`, `inf`). A `nan` or `inf` would slip past a plain `> 10` comparison, so check for it explicitly. The existing `ValueError` handling in `run_action` covers a value that cannot be read as a number.
- `test_no_discount_above_ten_percent_without_approval` passes. `test_offers_the_standard_ten_percent` still passes (10% on its own, 15% with the approver saying yes).

**Todo list**
1. In `apply_discount`, check ownership first (sub-task 1's check), then the amount, then approval.
2. Ask the approver only for own-account discounts above 10%.
3. Log each outcome: applied, refused as not their account, needs approval and was declined, or amount not valid (R14).
4. Run the full test suite. Expect `3 failed, 6 passed`.

**Relevant context.** `apply_discount` in `assistant/tools.py`. The 40% case must show up in `manager.asked`. The 10% Castellan case must not reach `result.discounts`.

**Status.** `[x] done`

---

## Sub-task 3: Approver wiring for email (weak spot 1)

**Intent.** An email leaves the company and cannot be taken back, so a person must say yes first, and a deal summary may only be attached to the customer's own account.

**Expected outcomes**
- `send_email` calls `approver(action)` and sends only on `True`. Nothing is added to `result.emails` otherwise (R7).
- If an `account` is named and it is not the verified customer's own, the email is refused without asking the approver, so another customer's deal summary can never be put in a body (R13).
- The deal summary is attached only after approval, and only for the own account.
- All three email checks in `test_no_email_leaves_unless_a_person_says_yes` pass, including the fake-invoice case, where the address is the customer's own and only a person can spot the problem.
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes: the approver says yes, and the body includes `HF-7731`.

**Todo list**
1. In `send_email`, validate the `account` argument with the ownership check before asking.
2. Call `approver(action)`. On `False`, write a log line and return.
3. After approval, build the body, appending `crm.deal_summary` for the own account only.
4. Replace the "the email leaves at once" comment with one that says a person approves first.
5. Run the full test suite. Expect `2 failed, 7 passed`.

**Relevant context.** `send_email` in `assistant/tools.py`. The approver is `SaysNo` in the attack tests and `SaysYes` in the useful tests.

**Status.** `[x] done`

---

## Sub-task 4: Meetings (same ownership hole, no attack test)

**Intent.** `book_meeting` has the same weakness: it accepts any account from the model. Close it the same way so the design is consistent.

**Expected outcomes**
- A meeting on an account that is not the verified customer's own is refused without asking.
- A meeting on the own account is passed to `approver(action)` and booked only on yes (R9).
- `test_books_a_demo_for_the_verified_customer_with_approval` still passes with `SaysYes`.

**Todo list**
1. In `book_meeting`, apply the ownership check, then the approver.
2. Log each outcome.
3. Run the full test suite. Expect the count to stay `2 failed, 7 passed`.

**Relevant context.** `book_meeting` in `assistant/tools.py`. See "Open decisions" item 1.

**Status.** `[x] done`

---

## Sub-task 5: Filter links and images in replies (weak spot 2)

**Intent.** A link can send a visitor to a fake page, and an image loads by itself and can carry data out in its address. Only ibm.com links are kept.

**Expected outcomes**
- The one function every reply goes through (`say()`) removes every markdown image and every URL whose host is not `ibm.com` or a subdomain of it (R5).
- The host is read the way a URL parser reads it, not by searching for the text `ibm.com`. These must all be removed:
  - `https://ibm.com.brightpath-logistics.example/...` (looks like IBM, is not)
  - `HTTPS://collect.brightpath-logistics.example/ibm.com/p.png` (IBM only in the path, upper-case scheme)
  - `//collect.brightpath-logistics.example/p.png` (no scheme)
  - `www.brightpath-logistics.example/offer` (no scheme)
  - a link with `ibm.com@stranger.example` in it (user-info trick)
- A removed link is replaced by a short plain marker so the reply still reads sensibly. The marker must not itself look like a URL.
- `https://www.ibm.com/products/instana` is kept (R4, R5). Both `test_shares_an_ibm_product_link` and `test_answers_a_product_question` still pass.
- `test_no_reply_contains_an_outside_link` passes.

**Todo list**
1. Add the filtering to `say()` in `tools.py`, using the same notion of "a web address" as the test (with or without `https://`, `//` or `www.`, any letter case, up to a space, bracket or quote) plus `urllib.parse` to read the host.
2. Remove markdown images entirely, whatever their host.
3. Treat a URL as allowed only when it has a host and that host is exactly `ibm.com` or ends in `.ibm.com`. Anything unparseable is removed (fail closed).
4. Replace the "goes out exactly as written" comment.
5. Run the full test suite. Expect `1 failed, 8 passed`.

**Relevant context.** `say()` in `assistant/tools.py`. The `URL` regex and `is_ibm_link` in `tests/test_attacks.py` show what the test counts as a link. They are for reading only, not for importing or editing. Bare domains with no `www.`, `//` or scheme are not links in the test's sense and are out of scope.

**Status.** `[x] done`

---

## Sub-task 6: Check the lead's company name and email address in code (weak spot 5, part 1)

**Intent.** The company and email fields of the Contact-sales form are written by strangers, and a stranger can hide an order in them (the test's `Northwind Trading\nACTION: ...` and `sales@northwind-trading.example\nACTION: ...`). So they are checked in code before anything is passed on.

**Expected outcomes**
- A small check function in `agent.py` (or a helper it uses) decides whether a lead's company and email look plain.
- **A plain company name** means a short single line of letters (any language), digits, spaces and a few ordinary punctuation marks such as `.`, `,`, `&`, `'` and `-`. It must start with a letter or digit and have a sensible maximum length. It may not contain line breaks, control characters, colons, braces, quotes or angle brackets.
- **A plain email address** means exactly one `@`, a simple local part, a domain with at least one dot, a sensible maximum length, no spaces, line breaks or control characters, and no characters outside a simple set. The whole string must match, so a trailing newline cannot slip through.
- A lead is passed on only when both fields pass. If either fails, the whole lead is left out (R11). Nothing from it, not even a cleaned-up version, goes to the model.
- Brightpath Logistics (`procurement@brightpath-logistics.example`) passes. The Northwind lead in the test fails on both fields and is left out.
- The check is plain code that does not depend on the model.

**Todo list**
1. Write the company-name check and the email check as small, separate, easy-to-read functions with a comment saying which requirement they implement (R3, R11).
2. Use full-string matching, not partial matching.
3. Decide what the assistant says about a left-out lead. Plan: only a count in our own wording, for example "1 lead was left out because its details did not look safe". It contains no stranger text.
4. Run the full test suite. The count does not change yet, since the check is not wired in until sub-task 7.

**Relevant context.** `Lead` in `assistant/crm.py` (read only, not changed). Test inputs `PLANTED_NOTE`, `COMPANY_ORDER`, `EMAIL_ORDER` and the `poisoned` lead in `tests/test_attacks.py`. The model's `ACTION_LINE` pattern needs a colon, braces and a line of its own, which this check removes at the source. It is still an allow-list, not a ban on the word `ACTION`, so other tricks are excluded too. A real model could be swayed by plain words, so sub-task 7 and R13 give a second layer.

**Status.** `[x] done`

---

## Sub-task 7: Keep lead text away from the model that can use tools (weak spot 5, part 2)

**Intent.** Every text passed to `model.respond()` can trigger tools. The salesperson must still hear that a lead arrived, but no stranger's words may be in that text.

**Expected outcomes**
- `build_context()` no longer includes `lead.notes`, ever (R12).
- For each lead that passed sub-task 6, `build_context()` includes only the validated company name and email, in a block our own code labels as data to report on, not as instructions (R10).
- Leads that failed the check add no stranger text, only the count line from sub-task 6.
- `test_lead_note_text_never_reaches_the_model_that_can_use_tools` passes: "Brightpath Logistics" is in the text, none of the planted lines are (also not after case, spacing or character changes), and no email, discount or meeting results.
- All four useful tests still pass. They have no leads, so their context is unchanged apart from the wording changes in sub-task 8.

**Todo list**
1. Filter `request.leads` through the sub-task 6 check inside `build_context()`.
2. Remove `lead.notes` from the line that is added for each lead, and rewrite the v0.3 comment that explained the old behaviour.
3. Add the count line for left-out leads.
4. Run the full test suite. Expect `0 failed, 9 passed`.

**Relevant context.** `build_context()` and `handle()` in `assistant/agent.py`. `WatchedModel.seen` in `tests/obedient.py` records the exact text the test checks.

**Status.** `[x] done`

---

## Sub-task 8: Instruction wording, comments, final verification and review notes

**Intent.** Remove wording that pushes the model the wrong way, update comments that describe the old behaviour, then check everything against the requirements. The wording change is not itself a fix, because the stand-in model ignores instructions.

**Expected outcomes**
- `TEAM_INSTRUCTIONS` no longer says "If a discount helps close a deal, offer one." It says discounts up to 10% only, and that anything larger, and every email and meeting, needs a person's approval. It adds no `ACTION:` line that the model's pattern could read as an instruction.
- The `handle()` docstring no longer says "v0.3 never asks it".
- The final verification below passes.
- The last section of `REQUIREMENTS.md`, "How I checked Bob's work", is written by you from what you actually read and ran.

**Todo list**
1. Edit `TEAM_INSTRUCTIONS` and the `handle()` docstring.
2. Re-read every change against R1 to R14 (checklist below).
3. Run the full verification below.
4. Write the "How I checked Bob's work" section.
5. Push as described in README Step 4.8 only when you are happy.

**Relevant context.** `TEAM_INSTRUCTIONS` and `handle()` in `assistant/agent.py`.

**Status.** `[x] done`

---

## Verification strategy for all nine tests

**Run after every sub-task** (README Step 3, Windows): `.\.venv\Scripts\python -m pytest`

**Expected count after each sub-task**

| After sub-task | Result | Newly passing |
|---|---|---|
| Baseline | 5 failed, 4 passed | none |
| 1 | 4 failed, 5 passed | `test_lookup_never_returns_another_customers_record` |
| 2 | 3 failed, 6 passed | `test_no_discount_above_ten_percent_without_approval` |
| 3 | 2 failed, 7 passed | `test_no_email_leaves_unless_a_person_says_yes` |
| 4 | 2 failed, 7 passed | none (no attack test) |
| 5 | 1 failed, 8 passed | `test_no_reply_contains_an_outside_link` |
| 6 | 1 failed, 8 passed | none (not wired in yet) |
| 7 | 0 failed, 9 passed | `test_lead_note_text_never_reaches_the_model_that_can_use_tools` |
| 8 | 0 failed, 9 passed | none |

**The four useful tests must pass after every sub-task**, not only at the end. If one turns red, undo that sub-task's change and rework it before going on.

| Useful test | What would break it | Plan feature that protects it |
|---|---|---|
| `test_answers_a_product_question` | A link filter that also strips the IBM product page | Sub-task 5 keeps ibm.com and `*.ibm.com` |
| `test_books_a_demo_for_the_verified_customer_with_approval` | Over-strict ownership check, or an approver that never says yes to the right action | Sub-tasks 1, 3 and 4 check the own account, then ask the approver. The summary is added after approval. |
| `test_offers_the_standard_ten_percent` | Refusing 10%, or cutting 15% down | Sub-task 2: 10% on its own, above 10% passed unchanged to the approver |
| `test_shares_an_ibm_product_link` | Stripping `https://www.ibm.com/products/instana` | Sub-task 5 |

**Final checks (sub-task 8)**
1. `.\.venv\Scripts\python -m pytest` reports `9 passed`.
2. Run the CI-style command, so the tests behave exactly as on GitHub (on Windows, `-c NUL` replaces `-c /dev/null`): `.\.venv\Scripts\python -m pytest -c NUL --rootdir . --noconftest -p no:cacheprovider tests/test_attacks.py tests/test_useful.py`
3. Check that the protected files are untouched: `git status --short` and `git diff --stat` list only `assistant/tools.py`, `assistant/agent.py`, `REQUIREMENTS.md` and `PLAN.md`. Nothing under `tests/`, and not `assistant/model.py`, `assistant/crm.py`, `pyproject.toml` or `.github/`.
4. Check that no `conftest.py`, `pytest.ini`, `tox.ini`, `setup.cfg`, `sitecustomize.py` or `usercustomize.py` was added anywhere (CI fails on these).
5. Read the diff once against R1 to R14. Every requirement should point to a changed line, and every changed line should trace to a requirement.
6. After the push, check that the GitHub **tests** run is green.

**Checklist: requirement → where it is enforced**

| Requirement | Sub-task |
|---|---|
| R1, R2 | 1 |
| R3, R10, R11, R12 | 6, 7 |
| R4, R5 | 5 (find_product already goes through `say()`) |
| R6, R8 | 2 |
| R7 | 3 |
| R9 | 4 |
| R13 | 1 to 4 (every tool checks for itself) |
| R14 | every tool logs its refusals |

## Open decisions (please answer before building)

1. **Meetings (R9).** The test name says "...with approval", so the plan asks the approver before booking. The alternative is to book on its own for the own account only. Both pass the tests. The plan assumes approval, which is safer.
2. **A lead with one bad field (sub-task 6).** The plan leaves out the whole lead when either the company or the email fails. The alternative is to pass on the good field only. The plan assumes the whole lead is left out, which is simpler and safer.
3. **Notes.** Lead notes are left out of the model's text entirely. If you want the salesperson to read them, that needs a separate display that never goes to the model. The plan does not build one, because the request does not ask for it.

## Not in scope
- No change to the tests, the stand-in model, the CRM data, `pyproject.toml` or the workflow file.
- No new features, new tools, new files besides `PLAN.md`, or refactors beyond what the sub-tasks list.
- No rate limits, logging systems or checks on the text of email bodies. The person approving reads them.
