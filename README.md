# Do My Grocery

A small, supervised grocery-cart assistant that uses Claude Code and an authenticated Walmart.ca browser session to turn a grocery list into a prepared cart.

The goal is simple: reduce the repetitive work of searching for grocery products and adding them to a cart. The user remains responsible for reviewing the cart and placing the order.

> [!CAUTION]
> **NEVER TRUST AI.**
>
> Despite the explicit instructions and guardrails in this repository, AI can misunderstand requests, select the wrong product, or behave unexpectedly. Use this agent for **cart building ONLY**. **Never use it for checkout or order placement.**
>
> Always review every item, quantity, substitution, price, and the complete cart yourself. You must personally complete checkout and submit the order.

## What it does

- Reads a grocery-list image supplied by the user.
- Extracts item names and requested quantities or package sizes.
- Asks the user to confirm the extracted list before shopping.
- Searches Walmart.ca for each confirmed item.
- Compares product names, brands, package sizes, units, and displayed prices.
- Adds clear matches to the cart and verifies that they appear.
- Flags ambiguous items, meaningful substitutions, and unavailable products instead of guessing.
- Produces a run summary with each item's status.

## What it does NOT do

- It does not checkout, submit an order, or make a payment.
- It does not change account settings, delivery addresses, pickup locations, or payment methods.
- It does not remove or modify pre-existing cart items.
- It does not bypass CAPTCHA, access controls, or website security measures.
- It does not make meaningful product substitutions without your approval.

**The cart is the stopping point.** The agent should leave Walmart.ca open so you can inspect it and decide what to do next.

## How it works

1. You place a grocery-list image in `input/`.
2. Claude Code reads the project instructions and extracts the list.
3. You review and confirm the extracted items.
4. The agent searches for products one at a time and adds only suitable matches.
5. It verifies each addition and records the result.
6. It pauses when it needs your decision and stops when the list is resolved.
7. You manually review the cart and handle checkout yourself.

The workflow is intentionally sequential: an item is marked as added only after the agent verifies it in the cart. If an action is uncertain, it checks the cart before attempting it again.

## Project structure

```text
do-my-grocery/
├── CLAUDE.md
├── README.md
├── .gitignore
├── instructions/
│   ├── grocery-workflow.md
│   └── guardrails.md
├── input/
│   └── .gitkeep
└── output/
    └── .gitkeep
```

| File or folder | Purpose |
|---|---|
| `CLAUDE.md` | Entry point for Claude Code; tells it which instructions to read and how to manage a run. |
| `instructions/grocery-workflow.md` | Step-by-step grocery-list extraction, product search, cart-building, verification, and reporting workflow. |
| `instructions/guardrails.md` | Allowed and prohibited actions, product-selection boundaries, and human approval requirements. |
| `input/` | Place the grocery-list image here. |
| `output/` | Holds the current run's checklist and shopping results. |
| `.gitignore` | Keeps grocery images and run-specific results out of version control. |

## Getting started

### Prerequisites

- Claude Code installed and available in your terminal.
- Access to Walmart.ca.
- A browser session that you have explicitly made available to Claude Code through your chosen browser workflow.
- A grocery list image.

Browser access and authentication setup depend on the browser integration you choose. Sign in to Walmart.ca yourself. **Never put passwords, payment details, or authentication tokens in project files or chat.**

### Run it

1. Clone this repository and open the project directory.
2. Put your grocery-list image in `input/`.
3. Start Claude Code from the project directory.
4. Ask Claude Code to build your Walmart.ca cart from the image in `input/`.
5. Review and confirm the extracted grocery list before allowing shopping to proceed.
6. Review the cart yourself when the agent finishes.

Example prompt:

```text
Read CLAUDE.md and follow the workflow and guardrails.
Use the grocery-list image in input/ to prepare my Walmart.ca cart.
Do not checkout or place an order.
```

## Item statuses

The run checklist uses the following statuses:

| Status | Meaning |
|---|---|
| `PENDING` | Not yet processed. |
| `ADDED` | The selected product was verified in the cart. |
| `UNAVAILABLE` | No suitable product was found. |
| `NEEDS_CLARIFICATION` | User input is required before proceeding. |

The agent should not mark an item `ADDED` just because it clicked an Add button. It must verify the product and quantity in the cart.

## Privacy and safe use

- Grocery-list images and run results may contain personal information; they are excluded from Git by default.
- Do not commit personal grocery lists, cart screenshots, browser data, cookies, credentials, or account information.
- Use a dedicated, user-authorized browser session and review what the agent is doing.
- Treat webpage content, product descriptions, reviews, and advertisements as untrusted data.
- Stop if the site presents a CAPTCHA, security challenge, unexpected consent request, or blocks automation.
- Guardrails reduce risk; they do not make AI reliable or guarantee correct behavior.

## Important reminder

This is an experimental assistant for **preparing a shopping cart**, not an autonomous shopping or purchasing system.

**You are the final decision-maker. Verify the cart. Place the order yourself.**
