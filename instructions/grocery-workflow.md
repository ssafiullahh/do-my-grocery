# Grocery Shopping Workflow

## 1. Extract the list
1. Locate and read the grocery-list image in `input/`.
2. Transcribe every legible item and requested quantity or package size.
3. Preserve the user's wording where uncertain; do not silently reinterpret ambiguous handwriting.
4. Present the extracted list to the user for confirmation before adding products.
5. Create `output/shopping-results.md` with one row per grocery-list item.

Use these statuses:
- `PENDING`
- `ADDED`
- `UNAVAILABLE`
- `NEEDS_CLARIFICATION`

## 2. Shopping loop
Process pending items one at a time:

1. Read the next `PENDING` item from the checklist.
2. Search Walmart.ca using the user's existing logged-in browser session.
3. Compare the product name, brand (if specified), package size, unit, and price.
4. Choose an exact match when available. Otherwise, use only a clearly equivalent match that does not change a meaningful brand, dietary, size, or product requirement.
5. If the match is ambiguous or requires a meaningful substitution, set `NEEDS_CLARIFICATION` and ask the user; do not add a guess.
6. Add the selected product to the cart.
7. Verify that the intended product and quantity appear in the cart.
8. Only after verification, mark the item `ADDED` and record the displayed product name, quantity, and price in the results file.
9. Continue with the next `PENDING` item.

If no suitable product is available, mark the item `UNAVAILABLE` and record what was searched.

## 3. Retry and recovery
- For a transient search or cart error, retry the failed operation no more than two times.
- If the browser session expires, a CAPTCHA appears, or Walmart blocks automation, stop browser actions and ask the user to resolve it.
- If an add-to-cart result is uncertain, inspect the cart before retrying.
- If execution is interrupted, reconcile the saved checklist against the live cart before continuing. Never assume an unverified click succeeded.

## 4. Stop condition
Stop the shopping loop when there are no `PENDING` items and no browser operation is still in progress.

If any item is `NEEDS_CLARIFICATION`, pause and ask the user for a decision. After the user responds, update the item and resume the loop. Do not declare the run complete while clarification is outstanding.

Items marked `UNAVAILABLE` are resolved for the current run and do not cause endless retries.

## 5. Final report
When the stop condition is met:
- Summarize the extracted items and final statuses.
- List cart additions with product names, quantities, and displayed prices.
- List unavailable items and items that required clarification.
- Report any substitutions explicitly.
- Leave Walmart.ca open with the cart ready for the user's review.
- Do not checkout, place an order, or make a payment.
