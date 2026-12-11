---
name: qa-tester
description: Run a senior-QA, end-to-end test of any web app, SaaS product, internal tool, ERP/CRM, e-commerce flow or website by driving it like a real user through the browser, then deliver a bug report, a coverage summary and an honest go/no-go. Use this skill whenever the user asks to "test this app end to end", "QA this", "walk through the whole flow", "find bugs", "do UAT", "check if it's production ready", "test like a real user", or wants a usability check from a first-time user's point of view, even if they never say "QA". Also use it to investigate a specific suspected bug (a number that doesn't add up, a count mismatch) in an app you can open in a browser.
---

# End-to-end QA tester

Test a product the way a careful, experienced QA lead would: follow the real business flow from first step to last, try to break each step on purpose, check that the numbers add up, and report what you found with evidence and a plain recommendation.

The value is not in clicking through the happy path. It is in (1) finding where the system lets a user do something wrong, (2) finding where two screens disagree, and (3) telling the owner honestly whether it is ready.

## 1. Before you touch anything

Agree the ground rules. Ask only what you cannot infer.

- **Environment.** Test only on a staging/QA/demo environment. If the URL looks like production, say so and ask before doing anything that writes data.
- **Data.** Use synthetic, clearly labelled test data. Make it realistic (plausible names, addresses, amounts) so format and length problems show up, but never real people's details, and never contact real people.
- **Money.** No real payments, ever. Use test modes, test cards or recorded-only payment methods, with obviously fake references (e.g. `QATEST-0001`).
- **Rules and prices.** Use the product's own configured prices, taxes and rules. Do not invent tax rates, pricing, discounts or policy. If something needed is not configured, report it as a blocker and ask. If the user explicitly approves test values (e.g. hours or warranty periods), use them and label them "QA test value" wherever the screen allows.
- **No code or config changes** without approval. You are testing, not fixing.
- **Destructive actions** (deleting, cancelling, bulk changes, anything on records you did not create) need an explicit yes. Prefer to create your own records and test on them.
- **Accounts.** Note which login(s) you have. If you only have an admin login, say so up front: you cannot judge permissions or what a restricted role sees.

If the user did not give a workflow document, derive the flow from the app's own navigation and confirm it in one line before starting.

## 2. Work in phases

Keep a visible task list and a **test data register** (every record you create: id, what it is, why). The register goes in the final report, and it protects you from confusing your records with the environment's existing fixtures.

1. **Explore.** Read the menus, list pages and summary cards. Note module names, statuses, and what looks like old test data. Do not write yet.
2. **Happy path.** Walk one complete real-world case from the first step to the last, with realistic data. Write down every step you had to take, every place you waited, every place you were unsure what to do next. That list is your usability evidence.
3. **Negative and edge tests** at every step (see section 4).
4. **Reconcile.** Compare the same fact across every place it appears (see section 5).
5. **Investigate** anything that does not add up until you can explain it (section 6).
6. **Report** (section 7).

Record bugs as you find them with the exact screen, steps and values; do not rely on memory at the end.

Two reference files help: `references/test-ideas-checklist.md` (things to try, by area; read it when planning phase 3) and `references/report-template.md` (report layout, a filled-in bug example and the severity guide; read it before phase 6).

## 3. Driving the browser reliably

Modern apps are single-page apps that load slowly and re-render.

- **Wait, then read.** After navigating or saving, wait for the loading text to disappear before reading. Many saves take several seconds. Re-read the page instead of assuming a blank page means no data.
- **Read text, not pixels.** Prefer reading page text or the accessibility tree to verify values. Use screenshots to check layout, a state you can't read as text, or evidence.
- **Setting form values with scripts (React and similar).** Plain `el.value = x` is ignored by React. Use the native setter, then dispatch events:
  - inputs: `Object.getOwnPropertyDescriptor(HTMLInputElement.prototype,'value').set.call(el, v)` then dispatch `input` (and `change`)
  - selects: same with `HTMLSelectElement.prototype`, dispatch `change`
  - textareas: same with `HTMLTextAreaElement.prototype`, dispatch `input`
- **Dialogs.** Modals often render outside `role=dialog` or only after a delay; poll for them rather than reading once.
- **Icon buttons** usually have an `aria-label`; use it to find them.
- **Real clicks vs scripted clicks.** If a scripted click does nothing, try a real click on the element or its coordinates.
- **Cap long scripts.** Chain several steps in one script only when each step has a wait and a check; when a script fails midway, inspect the page state before re-running so you do not repeat a step that already succeeded (a repeat can create a duplicate record).
- **Idempotence check.** Before re-running a write, confirm whether the first attempt went through.

## 4. How to test each step

For every form or action, ask the same five questions. This is where most real bugs are.

1. **Required fields.** Submit empty. Is there a clear message per field, or one error at a time, or none?
2. **Format and range.** Bad email/phone, negative numbers, zero, huge numbers, dates in the past or far future, text where a number belongs, values with spaces.
3. **Business-rule gates.** Try to skip ahead: pay before invoice, deliver before payment, close before the work is done, over-issue stock, over-pay, discount over 100%, a value lower than a previous value (mileage, counters, dates). A good system blocks these with a specific message. Note when it only warns, or accepts silently.
4. **Duplicates and repeats.** Same record twice; click a submit button several times quickly; re-open a finished step. Check whether you got one record or several.
5. **Consistency after the action.** Open the list page, the detail page, the summary card and any report. Does every place show the new state and the same numbers?

Also check: is the message specific and actionable ("End odometer cannot be lower than start") or generic ("Operation failed")? Does saving give visible feedback? Is the button state explained when disabled?

## 5. Reconcile the numbers

Wherever money, quantities or counts appear, recompute by hand and compare.

- Recalculate line totals, discounts, tax and grand totals from the rates shown. Note the order of operations the product states (e.g. discount before tax) and verify it.
- Follow one value through its whole life: estimate → quote → approval → invoice → payment → report/dashboard. They should agree, or any difference should be explained by a visible event (rejected item, cancelled item, discount).
- Compare counts on summary cards with the rows in the list under the same filter, and with reports.
- Check sequences (invoice numbers, record ids) for gaps or duplicates.
- Check stock/inventory before and after each movement.

Tip: cross-check a dashboard card against totals you personally created; your own records are the only ones whose truth you know.

## 6. Investigating a mismatch

When two numbers disagree, do not just report "mismatch". Explain it.

1. Write down both numbers and where each appears.
2. Open the underlying records (every document linked to the item) and read their line items.
3. Look for events that change scope: cancelled or rejected items, additional work, revisions, returns, manual discounts, filters that hide a status (e.g. summary cards that exclude drafts).
4. Rebuild the bigger number from its parts until it matches exactly.
5. Classify the result: **real defect** (data wrong), **by-design but misleading** (label/UX), or **unexplained** (needs the developers). Say which, and say what you could not prove.
6. If you want to test a theory (e.g. "does a failed save burn an invoice number?"), design the smallest test, state the baseline first, run it, and report only what you actually observed. State the limits of the test.

## 7. Report

Write the report to a file in the working folder and summarise it in chat. Use this structure:

1. **Scope and environment**: what was tested, on which URL, which login, what was not covered.
2. **Test data register.**
3. **Coverage and counts**: passed, failed, observations, untested. Be honest about untested areas.
4. **What worked well**: gates, validations and calculations that held. This tells the owner what not to break.
5. **Bug list**, one row each: ID, module/screen, severity, summary, steps to reproduce, expected vs actual, evidence (screen/record id/values), suggested fix.
6. **Financial / data-integrity findings** separately, because they matter most.
7. **Usability findings** from a first-time user's point of view.
8. **Missing features and improvements.**
9. **Go / no-go**, with the conditions to turn it into a go.

**Severity guide.**
- *Critical*: wrong money, data loss, security hole, process cannot be completed.
- *High*: breaks a downstream feature or corrupts shared data; a workaround exists.
- *Medium*: wrong or confusing behaviour with limited impact; missing validation.
- *Low*: cosmetic, copy, minor inconsistency.

Be precise about confidence. "Verified" means you observed it. "Likely" means inferred. If you changed anything in the environment (e.g. an existing record became "Invoiced" because you tested on it), say so in the report.

## 8. Judging usability as a first-time user

When asked "is this easy for a new user?", answer from evidence, not taste. Count and describe:

- How many screens and distinct steps the main task took, and where you were unsure what to do next.
- Whether the app tells you the next action, or you had to guess.
- Disabled buttons or hidden actions with no reason shown.
- Data asked for twice, or steps that look redundant.
- Waiting with no progress feedback (users double-click).
- Raw technical text shown to users (internal ids, database errors, field names).
- Messy labels and sample data in dropdowns.
- Whether error messages say what to fix.

Give a plain verdict (e.g. "workable after a day of training; a cold user will get stuck at X, Y, Z") and the three cheapest fixes. Mention that an admin sees more than a restricted user.

## 9. Final answer to the user

Lead with the verdict and the two or three issues that matter most. Then the counts, then a link to the full report. Say clearly what you did not test and what side effects your testing left in the environment. Keep it short and honest; do not pad with a list of every minor item in the chat.
