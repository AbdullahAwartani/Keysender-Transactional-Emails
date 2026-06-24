# Keysender Transactional Email Style Guide

This guide defines how Keysender transactional emails should be written and structured. It is based on the Keysender support article style, but adjusted for short, automated email replies and system notifications.

Transactional emails should be clear, direct, and easy to scan. Each email should help the recipient understand what happened, what they need to do, and what happens next.

## Core email rule

Every transactional email should move from status to action quickly.

Do:

- Use a clear subject line.
- State the status in the first sentence.
- Keep the email short.
- Use one primary action.
- Use one primary button when action is needed.
- Include important details in a short list or compact block.
- Tell the recipient what happens next.
- End with a short support direction only when needed.

Do not:

- Add long explanations.
- Add marketing copy.
- Add unrelated product promotion.
- Add symptoms sections.
- Add common causes sections.
- Add related articles.
- Add long support handoff lists.
- Use marketplace as a catch-all for every connected channel.
- Expose internal fraud rules, automation logic, or review thresholds.

## Standard email structure

Use this structure for most transactional emails.

```md
# [Email topic]

**Subject:** [Short status-based subject]

**Preheader:** [One short sentence that completes the subject]

## Header

[Clear status or action headline.]

## Body

[State what happened in 1 or 2 short sentences.]

[State what the recipient needs to do, if action is needed.]

## Details

- [Important detail.]
- [Important detail.]
- [Important detail.]

## Primary action

[Button label]

## What happens next

[State the result, next update, or consequence in 1 or 2 short sentences.]

## Footer support line

[Use only if needed.]
```

## Short email structure

Use this for simple confirmations.

```md
# [Email topic]

**Subject:** [Confirmation subject]

**Preheader:** [Short confirmation sentence.]

## Header

[Confirmation headline.]

## Body

[Confirm what happened.]

No action is needed.
```

## Action-required email structure

Use this when the recipient must act to restore or continue service.

```md
# [Email topic]

**Subject:** [Action-based subject]

**Preheader:** [State why action is needed.]

## Header

[Status headline.]

## Body

[State what happened.]

[State the required action.]

## Details

- Account: [value].
- Connected channel: [value].
- SKU or order: [value].
- Status: [value].

## Primary action

[Action button]

## What happens next

[State what will work again or what stays limited until the action is complete.]
```

## Review or hold email structure

Use this for fraud review, code review, order hold, or low-inventory hold emails.

```md
# [Email topic]

**Subject:** [Order or code held status]

**Preheader:** [Short sentence explaining the hold.]

## Header

[Held status headline.]

## Body

[State what is held and why at a high level.]

[State whether action is needed.]

## Details

- Order ID: [value].
- SKU: [value].
- Connected channel: [value].
- Status: [value].

## What happens next

[State when Keysender will update the order or what the vendor must do.]
```

## Subject line rules

Subject lines should be specific and short.

Rules:

- Put the status or action first.
- Use Keysender when the recipient may not recognize the sender.
- Keep the subject under 60 characters when possible.
- Use sentence case.
- Avoid vague urgency.
- Avoid exclamation marks.

Good:

- Reset your Keysender password.
- Confirm your Keysender email.
- New order received.
- Order dispatched.
- Order held for review.
- Add credit to restore fulfillment.
- Payment failed.
- Shopify disconnected from Keysender.
- Your API token was created.
- Your plan was upgraded.

Avoid:

- Important update.
- Action required.
- Something went wrong.
- We need your attention.
- Great news!

Use **Action required** only when service is blocked or a required account step is needed.

## Preheader rules

The preheader should complete the subject, not repeat it.

Rules:

- Use one sentence.
- Keep it short.
- State the status, action, or next result.
- Do not add marketing copy.

Good:

> Add credit now to keep order fulfillment running.

Good:

> Reconnect the channel to restart order and inventory sync.

Avoid:

> Open this email to learn more about your Keysender account.

## Header rules

Headers should be direct and status-based.

Use:

- Reset your password.
- Confirm your email.
- Your order was received.
- Your order was dispatched.
- This order is held for review.
- Inventory is running low.
- Your wallet balance is low.
- Your integration is connected.
- Your integration is disconnected.
- Your plan was upgraded.

Avoid:

- Good news.
- Heads up.
- Important information.
- We have an update for you.

## Body copy rules

The body should explain only what the recipient needs to know.

Rules:

- Start with the status.
- Use short sentences.
- Keep the first paragraph to 1 or 2 sentences.
- Use a second short paragraph only when needed.
- Do not explain causes unless the cause is customer-visible and useful.
- Do not include internal logic.
- Do not add apology language unless Keysender caused a clear issue and the apology is approved.

Good:

> Your payment failed. Update your payment method to keep your plan active.

Good:

> Inventory is out of stock for this SKU. Add inventory to restart fulfillment for new orders.

Avoid:

> Payment failures can happen for several reasons, including insufficient funds, bank declines, expired cards, gateway errors, or billing provider issues.

## Detail block rules

Use a detail block when the email includes order, SKU, account, integration, or billing information.

Rules:

- Use bullets for short details.
- Keep labels consistent.
- Use one detail per bullet.
- Do not include empty fields.
- Do not include internal IDs unless they are customer-visible.
- Put a blank line before the bullet list.

Good:

```md
## Details

- Order ID: 123456.
- SKU: GAME-KEY-001.
- Connected channel: Shopify.
- Status: Held for review.
```

Avoid:

```md
Order ID: 123456, SKU: GAME-KEY-001, connected channel: Shopify, internal fraud queue: FR-92.
```

## Button rules

Use one primary button when the email has one main action.

Rules:

- Use an action verb.
- Keep button text short.
- Do not use more than one primary button.
- Add a secondary link only when it is necessary.
- Do not use vague labels.

Good button labels:

- Reset password.
- Confirm email.
- View order.
- Add credit.
- Update payment method.
- Reconnect channel.
- View inventory.
- Review token.
- Manage plan.

Avoid:

- Click here.
- Learn more.
- Continue.
- Proceed.
- Fix now, unless the issue is named nearby.

## CTA placement

Place the primary action after the short explanation and before the next-step text.

Good order:

1. Status.
2. Required action.
3. Primary button.
4. What happens next.

Avoid putting the button before the recipient understands why the action matters.

## Markdown rendering rules

Use these rules so email copy can be copied into Markdown files or templates without breaking formatting.

### Bullets

Use bullets for short details, requirements, options, or status fields.

Rules:

- Put a blank line before the bullet list.
- Use a hyphen and a space for each bullet: `- `.
- Do not use asterisks for bullets.
- Keep bullets short.
- Use the same punctuation pattern across the list.
- End a bullet with a period if it is a full sentence.

Correct:

```md
## Details

- Order ID: 123456.
- SKU: GAME-KEY-001.
- Status: Dispatched.
```

Wrong:

```md
## Details
* Order ID: 123456
* SKU: GAME-KEY-001
* Status: Dispatched
```

### Numbered lists

Avoid numbered lists in transactional emails unless the email gives a short sequence of steps.

When needed:

- Put a blank line before the numbered list.
- Start each item with a number, a period, and a space.
- Keep each step short.
- Do not use `Step 1:`.

Correct:

```md
1. Open **Billing** in Keysender.
2. Click **Add Credit**.
3. Complete the payment.
```

Wrong:

```md
Step 1: Open Billing. Step 2: Add credit. Step 3: Pay.
```

## Punctuation rules

Punctuation must be clean so emails render correctly and read clearly.

### Periods

Use periods at the end of full sentences.

Correct:

> Your order was dispatched.

Wrong:

> Your order was dispatched

### Colons

Use a colon only when introducing a list, example, or direct explanation.

Correct:

```md
The order is held for review:

- Order ID: 123456.
- SKU: GAME-KEY-001.
```

Wrong:

> Open Billing: and add credit.

### Semicolons

Do not use semicolons in transactional email body copy. Use a period instead.

Correct:

> Add credit to restore fulfillment. New orders stay limited until credit is added.

Wrong:

> Add credit to restore fulfillment; new orders stay limited until credit is added.

### Commas

Use commas only when they make the sentence easier to read.

Correct:

> After the payment is processed, your wallet balance should update.

Wrong:

> After the payment is processed your wallet balance should update.

### Quotation marks

Use quotation marks only for exact UI labels, messages, or errors.

Correct:

> If you see "Connection failed," reconnect the channel.

Avoid quotation marks around normal product terms.

### Parentheses

Avoid parentheses unless they prevent confusion.

Correct:

> This link expires in 30 minutes.

Avoid:

> This link expires soon (usually in 30 minutes).

### Exclamation marks

Do not use exclamation marks in transactional emails.

Correct:

> Your integration is connected.

Wrong:

> Your integration is connected!

### Em dashes and ellipses

Do not use em dashes or ellipses.

Correct:

> Reconnect Shopify. This restarts order sync.

Wrong:

> Reconnect Shopify — this restarts order sync.

Wrong:

> Reconnect Shopify... this restarts order sync.

## Email topic standards

Use these standards for common Keysender transactional emails.

### Reset Password Request

Purpose: Help the recipient reset account access.

Required parts:

- State that a password reset was requested.
- Include the reset button.
- Mention link expiry, if available.
- Tell the recipient what to do if they did not request it.

Primary button:

> Reset password

Tone:

> Security-focused, calm, and direct.

### Sign-up Email Confirmation

Purpose: Confirm the email address so the recipient can complete setup.

Required parts:

- State that confirmation is needed.
- Include the confirmation button.
- Mention that the account may stay limited until confirmed, if true.

Primary button:

> Confirm email

Tone:

> Simple and onboarding-focused.

### New Order Received

Purpose: Confirm that Keysender received a new order.

Required parts:

- State that the order was received.
- Include order details.
- State whether fulfillment is automatic or needs review.

Primary button:

> View order

Tone:

> Operational and calm.

### Order Dispatched

Purpose: Confirm successful fulfillment.

Required parts:

- State that the order was dispatched.
- Include order details.
- State that no action is needed, unless follow-up is required.

Primary button:

> View order

Tone:

> Confirming and concise.

### Order Held for Fraud Review

Purpose: Explain that an order is held without exposing fraud rules.

Required parts:

- State that the order is held for review.
- Include order details.
- Say whether action is needed.
- Explain what happens next.

Primary button:

> View order

Tone:

> Firm, neutral, and non-accusatory.

### Order Held Due to Low Inventory

Purpose: Tell the vendor that fulfillment is held because inventory is low or unavailable.

Required parts:

- State that the order is held.
- Identify the SKU.
- Tell the vendor to add inventory.
- State when fulfillment can continue.

Primary button:

> Add inventory

Tone:

> Direct and operational.

### Order Sync Failed

Purpose: Tell the vendor that order sync failed for a connected channel.

Required parts:

- State that order sync failed.
- Identify the connected channel.
- Tell the vendor to retry sync or reconnect the channel.
- Explain that orders may not import until fixed.

Primary button:

> Review sync

Tone:

> Urgent but not alarming.

### Low Inventory Warning

Purpose: Warn the vendor before fulfillment is interrupted.

Required parts:

- State that inventory is running low.
- Identify the SKU.
- Tell the vendor to add inventory.
- State that fulfillment may be interrupted if stock reaches zero.

Primary button:

> Add inventory

Tone:

> Medium urgency and action-focused.

### Inventory Out of Stock

Purpose: Tell the vendor that fulfillment is blocked for a SKU.

Required parts:

- State that inventory is out of stock.
- Identify the SKU.
- Tell the vendor to add inventory.
- State that new orders may stay unfulfilled until inventory is added.

Primary button:

> Add inventory

Tone:

> High urgency and direct.

### Inventory Sync Failed

Purpose: Tell the vendor that inventory did not sync.

Required parts:

- State that inventory sync failed.
- Identify the connected channel or SKU.
- Tell the vendor to retry sync or reconnect the channel.
- State what may be affected.

Primary button:

> Review inventory sync

Tone:

> Operational and direct.

### Wallet Running Low

Purpose: Warn the vendor before credits run out.

Required parts:

- State that the wallet balance is low.
- Include current balance, if available.
- Tell the vendor to add credit.
- State that fulfillment may be interrupted if credits run out.

Primary button:

> Add credit

Tone:

> Medium urgency and firm.

### Out of Credits

Purpose: Tell the vendor that account activity or fulfillment is blocked.

Required parts:

- State that the account is out of credits.
- Tell the vendor to add credit.
- State what is limited until credits are added.

Primary button:

> Add credit

Tone:

> High urgency and firm.

### Payment Failed

Purpose: Tell the vendor that billing failed and what to do.

Required parts:

- State that payment failed.
- Tell the vendor to update the payment method or retry payment.
- State what may stay limited or at risk.

Primary button:

> Update payment method

Tone:

> Firm and billing-focused.

### Integration Connected

Purpose: Confirm successful connection.

Required parts:

- State that the integration is connected.
- Identify the connected channel.
- State what Keysender can now sync or manage.

Primary button:

> View integration

Tone:

> Confirming and concise.

### Integration Disconnected

Purpose: Tell the vendor that a connection is broken.

Required parts:

- State that the integration is disconnected.
- Identify the connected channel.
- Tell the vendor to reconnect it.
- State what may be affected.

Primary button:

> Reconnect channel

Tone:

> High urgency and direct.

### Platform Token Disconnected

Purpose: Tell the vendor that channel authentication is no longer active.

Required parts:

- State that the platform token is disconnected.
- Identify the connected channel.
- Tell the vendor to reconnect or renew access.
- State what sync or fulfillment may be affected.

Primary button:

> Reconnect channel

Tone:

> Direct and security-aware.

### Token Expiring Soon

Purpose: Warn the vendor before authentication expires.

Required parts:

- State that the token expires soon.
- Include the expiration date, if available.
- Tell the vendor to renew or reconnect.
- State what may happen after expiry.

Primary button:

> Renew token

Tone:

> Medium urgency and preventive.

### New API Token

Purpose: Notify the vendor that a new API token was created.

Required parts:

- State that a new token was created.
- Include token name or last characters, if safe and available.
- Say what to do if this was not expected.

Primary button:

> Review API tokens

Tone:

> Security-focused and calm.

### Code Rejected and Held

Purpose: Tell the vendor that a code was rejected and held for review.

Required parts:

- State that the code was rejected and held.
- Identify the SKU or upload batch.
- Tell the vendor what action is needed, if any.
- Do not expose internal validation logic.

Primary button:

> Review code

Tone:

> Firm and operational.

### Code Is Not Unique

Purpose: Tell the vendor that a duplicate code was detected.

Required parts:

- State that the code is not unique.
- Identify the SKU or upload batch.
- Tell the vendor to replace or remove the duplicate.
- State that duplicate codes cannot be used for fulfillment.

Primary button:

> Review inventory

Tone:

> Firm and clear.

### Plan Created

Purpose: Confirm a new plan.

Required parts:

- State that the plan was created.
- Include plan name.
- State when the plan starts.

Primary button:

> Manage plan

Tone:

> Confirming and concise.

### Plan Upgrade

Purpose: Confirm a successful upgrade.

Required parts:

- State that the plan was upgraded.
- Include new plan name.
- State when new limits or pricing apply.

Primary button:

> Manage plan

Tone:

> Clear and confirming.

### Plan Downgrade

Purpose: Confirm a downgrade.

Required parts:

- State that the plan was downgraded.
- Include new plan name.
- State when changes apply.
- Mention any limits that will change, if needed.

Primary button:

> Manage plan

Tone:

> Clear and neutral.

### Plan Cancelled

Purpose: Confirm cancellation.

Required parts:

- State that the plan was cancelled.
- State when access ends or what remains active.
- Avoid emotional or marketing language.

Primary button:

> Manage plan

Tone:

> Neutral and clear.

## Public content limits

Do not include:

- Internal Jira issue IDs unless already customer-visible.
- Dev notes.
- Internal assignee names.
- Internal fraud thresholds.
- Abuse detection rules.
- Vendor-specific account details not intended for the recipient.
- Marketplace credentials.
- Database field names unless already visible in the UI.
- Known exploit patterns.
- Internal workaround notes that create risk.
- Exact automation logic for fraud or abuse decisions.
- Full API secrets or complete tokens.
- Full payment card numbers.

## Email review checklist

Before using a transactional email, confirm:

- The subject line is clear and status-based.
- The preheader adds useful context.
- The first sentence states what happened.
- The required action is clear.
- There is only one primary action.
- The button label uses a direct verb.
- The email does not overexplain.
- The email does not include unrelated marketing copy.
- The email does not expose internal rules or unsafe details.
- The email uses the correct channel term.
- The email uses Keysender product terms consistently.
- Bullet lists have a blank line before them.
- Bullets use hyphens, not asterisks.
- Every full sentence has correct punctuation.
- Colons introduce lists or explanations correctly.
- Semicolons are not used in body copy.
- The email does not use em dashes.
- The email does not use ellipses.
- The email does not use exclamation marks.
- The support direction is short and only included when needed.

## Final email standard

Every Keysender transactional email should feel like this:

> This happened.
> This is the detail that matters.
> Do this, if action is needed.
> This is what happens next.
