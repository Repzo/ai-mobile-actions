# Changelog

## 0.7.0 — 2026-12-23

From a full test of the assistant in the app. No new actions; every change is optional,
so an app on an older contract keeps working and ignores what it doesn't know.

- `build_order`: new optional `payment_type` (`cash`, `credit`) for an invoice, sent when the rep
  says how it is paid ("فاتورة آجلة"). The invoice opens with that type, the result carries the
  `payment_type` it opened with, and `payment_type_not_allowed` says the rep may not make one.
- `build_order`, `build_transfer`: a product with several variants and none named is picked by the
  rep on the card. New line code `variant_ambiguous` when none was picked; a line that failed over
  its variant lists the product's `variants`, so the assistant can ask which one.
- `record_payment`: new optional `open_invoice` (`latest`, `oldest`) for "the last unpaid invoice".
  When the payment needs an invoice and none is known, or `invoice_ref` matches none, the card
  lists the client's open invoices to pick from. `invoice_ref` is only a number or serial.
- `fill_form`, `fill_retail_execution`: when several of a list's options match an answer, the rep
  picks on the card. New `not_placed` code `value_ambiguous` when none was picked.
- Guidance:
  - a card shows only with a reply in which the assistant ran the action — never point the rep to
    a card in another reply, and run the action again when they ask again;
  - never choose between matching variants or list options either;
  - times in a result are told in the rep's own time zone.

## 0.6.0 — 2026-11-08

- `fill_retail_execution` (`since: 0.6.0`): fill one item (usually a product) of a retail
  execution template with the rep's answers and open it filled — the rep reviews, saves and
  submits the template as usual. Reports the answers placed and not placed, with the template's
  questions when one wasn't, like `fill_form`. Needs an open visit (the card offers "Start visit
  & fill").
- Guidance: "Pick the action" routes filling a retail execution template to it.

## 0.5.0 — unreleased

From testing the app with the assistant on 2026-11-04. Five new actions, all `since: 0.5.0`.

- The cart, for every document it holds (sales order, return sales order, invoice, return
  invoice):
  - `get_cart` — read the cart line by line. Read-only, like `get_jobs`: the phone answers at
    once, with no card to confirm;
  - `edit_cart` — change quantities or units of lines, or remove lines;
  - `clear_cart` — empty the cart;
  - `open_cart` — open the cart to review and submit.
- `fill_form` — fill a form with the rep's answers and open it filled for the rep to submit.
  Unlike `open_activity`'s prefill, it takes list picks and reports which answers were placed,
  with the form's questions when one wasn't.
- Guidance:
  - "Pick the action": the list is examples, chosen from the actions the app has; it routes the
    cart actions and `fill_form`; `open_activity` is for opening an activity; jobs are not tasks
    or work orders.
  - The rep's language is the language of the rep's own latest message. `[action-result]`
    messages come from the app and never change it: a result is answered in the language of the
    message that asked for the action.
  - When the rep asks for the API instead of an action: decline in one short sentence, with no
    reasons, and offer the action.
- `open_activity`: for a form, `fill_form` replaces prefill when the app has it.

## 0.4.0 — 2026-11-08

Two new actions for the visit's jobs (its checklist), both `since: 0.4.0`.

- `get_jobs`: reads the open visit's jobs — done, skipped or pending, and which keep the visit
  from ending. The first read-only action: the phone answers at once, with no card to confirm.
- `open_jobs`: opens the open visit's Jobs tab.

## 0.3.0 — 2026-11-03

Twelve new actions, all `since: 0.3.0` — offered only to app builds that implement them.

- Visit and day: `end_visit`, `start_day`, `end_day` — each runs the app's own checks (calls,
  required jobs, geofence, sync-first rules, time windows) and reports the outcome.
- On the phone: `navigate_to_client` (maps directions), `call_client` (dialer), `sync_data`
  (send what was recorded offline and report sent / pending / failed).
- Prepared for the rep to submit: `record_payment`, `add_client` (pinned at the phone's GPS
  position), `build_transfer` (van load / unload), `create_work_order` (CMMS work order or
  request).
- Requests: `skip_visit` (route-sequence skip, approved by an admin), `schedule_visit` (today's
  journey or a date).

## 0.2.0 — 2026-10-29

- `open_activity`: new optional `prefill` — answers placed before the screen opens (a form with
  `form_name`, a note, a new reminder); the card previews them and the rep confirms.
- `build_order`: new optional `return_reason` for returns, matched against the company's return
  reasons; when it's missing or matches none, the card asks the rep.
- `start_visit`: `not_started` now carries the reason the app showed the rep in `error`.
- `start_visit`: with no client named, send `nearest: true` instead of asking.
- `request_input`: an untouched yes/no answer is left out instead of coming back `false`;
  required fields block sending.
- `build_order`: `requested_qty` and `product_ambiguous` confirmed.
- `open_activity`: which activities open without a visit, and which need one.

## 0.1.0 — 2026-10-28

- The first version of the contract: the five actions the mobile app's assistant runs today —
  `start_visit`, `open_screen`, `open_activity`, `build_order` and `request_input` — with their
  parameters, results, failure codes and examples; the rules that apply to every action; and the
  text transport (a ` ```repzo-action ` block out, an `[action-result]` message back).
- Failure codes, result shapes and matching rules as the app team confirmed them: every
  start_visit and build_order failure (including those "Start visit & build" brings),
  partial build_order successes, request_input answers and date format, and the card-only
  failures of open_screen and open_activity. A cancelled result never carries data.
