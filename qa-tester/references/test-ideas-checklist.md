# Test ideas checklist

Pick what fits the product. These are prompts for things to try, not a script. Domain-neutral on purpose.

## Entities (customers, users, products, vehicles, accounts...)
- Create with realistic data; create with only required fields; create with maximum-length text.
- Duplicate key fields (phone, email, id number): is the duplicate caught, and does the message name the existing record?
- Edit and re-open: do all fields persist exactly?
- Link between entities (customer to item, order to customer): wrong or missing link handled?
- Search and filter: by partial text, by status, by date; does the result count equal the rows?

## Scheduling and dates
- Past date, today, far future; end before start; overlapping slots; the same slot twice.
- Rules that only appear on a certain day or status: is the reason explained?
- Time zones and date format consistency across screens (DD/MM vs MM/DD).

## Quotes, orders, carts
- Add, edit, remove lines; zero and negative quantities; quantity above stock.
- Discounts: percent and fixed; above 100%; larger than the total; required reason.
- Tax: each rate shown matches the item's configured rate; totals recompute after each change.
- Partial approval or rejection of lines; what happens to the rejected lines downstream.
- Revisions: does the old version stay readable, and does only one version stay live?

## Work and fulfilment steps
- Assign and reassign; assign a person who is busy or unavailable.
- Start, pause, finish, complete out of order.
- Required inputs at each step; the same details asked twice.
- Inventory: reserve, issue, return, consume; over-issue; stock after each step.
- Time tracking: manual entry, future times, over 24h, overlaps.

## Approvals and quality gates
- Try to pass with items outstanding; try to fail and see where the work goes.
- Is the checklist relevant to the work done, or generic?

## Billing and payments
- Generate a bill with nothing billable; with a discount above the total.
- Partial payment, then the rest; overpayment; each payment method's required reference.
- Rapid repeated clicks on pay/submit: one record or many?
- Receipt, balance, status text after each payment.
- Sequence numbers: gaps, duplicates, how drafts are numbered.

## Completion and hand-over
- Close before paid / before approved; missing hand-over checks; required signature or photo.
- After completion: are history, reminders, warranties and downstream records created?
- Do derived rules (warranty expiry, next-service) use consistent source data?

## Reports and dashboards
- Every card vs the underlying list under the same filter.
- Totals vs the sum of your own records.
- Counting rules stated on the page (e.g. drafts excluded) vs the labels used.

## Cross-cutting
- Raw ids, database errors or field names shown to users.
- Loading feedback on slow saves; duplicate submit protection.
- Messy labels, placeholder or test data in dropdowns.
- Generic error text vs specific text.
- Audit trail: who did it, when (names, not blanks or ids).
- Permissions: what a limited role can and cannot see (only if you have such a login).
