# Keysender Transactional Email Style Guide

This guide defines how Keysender transactional emails should be written, structured, and reviewed. It is based on the Keysender support writing style, but adjusted for automated emails that need to be shorter, faster to scan, and less repetitive.

Transactional emails should tell the recipient:

> What happened.
> What matters.
> What to do.
> What happens next.

Do not repeat the same issue, SKU, order ID, account, or status in multiple places unless it is required for clarity.

## Core email rule

Every transactional email should move from problem to solution quickly.

Use this pattern:

```md
Problem: [What happened.]
Solution: [What the recipient should do.]
Result: [What changes after the action is complete.]
```

Example:

```md
Problem: Inventory is running low for one SKU.
Solution: Add more codes.
Result: Fulfillment can continue before stock reaches zero.
```

## No-repetition rule

Each important detail should appear once in the main email body.

Do not repeat the same item in the header, alert card, intro, detail card, detail table, and footer.

### Detail usage limits

Use each detail only where it is most useful:

| Detail | Use it where | Do not repeat it in |
|---|---|---|
| Problem/status | Header or alert line. | Every paragraph and detail row. |
| SKU | Details block. | Header, intro, alert, and multiple cards. |
| Order ID | Details block. | Header and intro unless the email is only about one order. |
| Account name | Details block or footer context. | Hero cards and body copy unless needed. |
| Connected channel | Details block. | Body copy unless it changes the action. |
| Action | Button and one sentence. | Header, alert, intro, and footer. |

Good:

```md
## Header

Inventory is running low

## Body

Add more codes to keep fulfillment running.

## Details

- SKU: {{sku}}.
- Current stock: {{current_inventory}}.
- Low stock limit: {{low_stock_limit}}.

## Primary action

Add inventory
```

Avoid:

```md
## Header

Low inventory for {{sku}}

## Alert

Low inventory warning for {{sku}}.

## Body

Inventory is low for {{sku}}. Add inventory for {{sku}} because inventory is low.

## Details

- SKU: {{sku}}.
- Status: Low inventory.
- Message: Inventory is low for {{sku}}.
```

## Space-saving rule

Use the shortest structure that gives the recipient enough information.

Do not include a large details card when the email only needs one or two fields.

Do not include both summary cards and a full details table if they contain the same information.

Do not include a support line unless the recipient may need help after taking the action.

## Recommended email structures

### Simple confirmation email

Use this when no action is needed.

```md
# [Email topic]

**Subject:** [What happened]
**Preheader:** [Short confirmation sentence.]

## Header

[Confirmed status.]

## Body

[One sentence confirming what happened.]

No action is needed.
```

Example:

```md
# Integration Connected

**Subject:** Shopify connected to Keysender
**Preheader:** Keysender can now sync orders and inventory for this channel.

## Header

Your integration is connected

## Body

Shopify is connected to Keysender. Orders and inventory can now sync for this channel.

No action is needed.
```

### Action-required email

Use this when the recipient must act to prevent or restore service.

```md
# [Email topic]

**Subject:** [Problem or action]
**Preheader:** [Why the action matters.]

## Header

[Problem status.]

## Body

[One sentence explaining the problem.]

[One sentence giving the required action.]

## Details

- [Most important field.]
- [Second important field.]
- [Third important field, only if needed.]

## Primary action

[Button label]

## What happens next

[Result after action or consequence if no action is taken.]
```

Example:

```md
# Payment Failed

**Subject:** Payment failed
**Preheader:** Update your payment method to keep your plan active.

## Header

Your payment failed

## Body

Keysender could not complete the latest payment.

Update your payment method or retry the payment.

## Details

- Account: {{companyname}}.
- Amount: {{payment_amount}}.
- Status: Payment failed.

## Primary action

Update payment method

## What happens next

Your plan stays active after the payment is completed. Account access or billing features may stay limited if the payment is not resolved.
```

### Review or hold email

Use this for fraud review, code review, order hold, or low-inventory hold emails.

```md
# [Email topic]

**Subject:** [Held item]
**Preheader:** [What will happen next.]

## Header

[Held status.]

## Body

[One sentence explaining what is held.]

[One sentence explaining whether action is needed.]

## Details

- [Order ID or SKU.]
- [Connected channel, if needed.]
- [Status.]

## Primary action

[Use only if the recipient must act.]

## What happens next

[Review result, release condition, or vendor action.]
```

## Subject line rules

Subject lines should be short, specific, and status-based.

Rules:

- Put the status or action first.
- Keep the subject under 60 characters when possible.
- Use Keysender only when the recipient may not recognize the sender.
- Do not include every detail.
- Do not repeat the SKU if it appears in the detail block.
- Avoid vague urgency.
- Avoid exclamation marks.

Good:

- Low inventory warning.
- Payment failed.
- Shopify disconnected.
- Order held for review.
- Add credit to restore fulfillment.
- Your API token was created.
- Your plan was upgraded.

Avoid:

- Low inventory warning for {{sku}}.
- Low inventory for {{sku}} needs inventory added.
- Important update.
- Something went wrong.
- We need your attention.
- Action required, unless service is blocked.

## Preheader rules

The preheader should add context, not repeat the subject.

Rules:

- Use one sentence.
- Keep it short.
- State the action or result.
- Do not repeat the exact subject line.
- Do not add marketing copy.

Good:

> Add more codes to avoid interrupted fulfillment.

Good:

> Update your payment method to keep your plan active.

Avoid:

> Low inventory warning for your low inventory SKU.

Avoid:

> Open this email to learn more about your Keysender account.

## Header rules

Headers should name the status once.

Use:

- Inventory is running low.
- Your payment failed.
- Your integration is disconnected.
- Your order was dispatched.
- This order is held for review.
- Your wallet balance is low.

Avoid:

- Low inventory warning for {{sku}}.
- Your {{sku}} inventory is low and needs inventory.
- Important information.
- We have an update for you.

## Body copy rules

The body should explain only what the recipient needs to know.

Rules:

- Start with the status.
- Give the action in the next sentence.
- Keep the body to 2 short paragraphs.
- Do not repeat fields already shown in the details block.
- Do not explain causes unless the cause is customer-visible and helps the recipient act.
- Do not include internal logic.
- Do not add apology language unless Keysender caused a clear issue and the apology is approved.

Good:

> Inventory is running low. Add more codes to keep fulfillment running.

Good:

> Your payment failed. Update your payment method or retry the payment.

Avoid:

> Inventory is running low for this SKU. The SKU has low inventory and may run out of inventory soon, so add inventory to the SKU.

Avoid:

> Payment failures can happen for several reasons, including insufficient funds, bank declines, expired cards, gateway errors, or billing provider issues.

## Detail block rules

Use a detail block when the email includes order, SKU, account, integration, inventory, billing, or token information.

Rules:

- Use only the fields needed for the recipient to identify the issue.
- Use one detail per row or bullet.
- Do not include empty fields.
- Do not include internal IDs unless they are customer-visible.
- Do not include a "Message" row if the message repeats the header or body.
- Do not include a "Status" row if the status is already clear from the header, unless status is needed for records.
- Keep labels consistent across emails.

Recommended maximum:

- 3 detail rows for simple emails.
- 5 detail rows for order, billing, or integration emails.
- 6 detail rows only when each field is necessary.

Good:

```md
## Details

- SKU: {{sku}}.
- Current stock: {{current_inventory}}.
- Low stock limit: {{low_stock_limit}}.
```

Good:

```md
## Details

- Account: {{companyname}}.
- Amount: {{payment_amount}}.
- Status: Payment failed.
```

Avoid:

```md
## Details

- SKU: {{sku}}.
- Account: {{companyname}}.
- Email: {{email}}.
- Status: Low inventory.
- Message: Inventory is running low.
- Alert: Add inventory before fulfillment is interrupted.
```

## Button rules

Use one primary button when the email has one main action.

Rules:

- Use an action verb.
- Keep button text short.
- Do not use more than one primary button.
- Add a secondary link only when necessary.
- Do not use vague labels.

Good button labels:

- Reset password.
- Confirm email.
- View order.
- Add inventory.
- Add credit.
- Update payment method.
- Reconnect channel.
- Review token.
- Manage plan.

Avoid:

- Click here.
- Learn more.
- Proceed.
- Continue.
- Fix now.

## CTA placement

Place the primary action after the short explanation and details.

Best order:

1. Status.
2. Required action.
3. Key details.
4. Primary button.
5. What happens next.

Do not place the button before the recipient understands the issue.

## What happens next rules

Use this section to explain the result or consequence.

Rules:

- Use 1 or 2 short sentences.
- Do not repeat the details.
- Say what changes after the action is complete.
- Say what stays limited only when it matters.

Good:

> If stock reaches zero, new orders for this SKU may stay unfulfilled until inventory is added.

Good:

> Your plan stays active after the payment is completed.

Avoid:

> This email is being sent because the issue may affect your account and you should take action to avoid possible service interruptions.

## Support line rules

Only include a support line when the recipient may need help after taking the action.

Good:

> If this does not look right, submit a claim so Keysender Support can review it.

Good for security:

> If this was not you, secure your account now.

Avoid:

> If you have any questions, concerns, feedback, or additional details, please do not hesitate to reach out to our dedicated support team.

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

- Order ID: {{order_id}}.
- SKU: {{sku}}.
- Status: Dispatched.
```

### Numbered lists

Avoid numbered lists in transactional emails unless the email gives a short sequence of steps.

Correct:

```md
1. Open **Billing** in Keysender.
2. Click **Add Credit**.
3. Complete the payment.
```

Avoid:

```md
Step 1: Open Billing. Step 2: Add credit. Step 3: Pay.
```

## Punctuation rules

Punctuation must keep emails clear and easy to render.

Rules:

- Use periods at the end of full sentences.
- Use a colon only before a list or direct explanation.
- Do not use semicolons in email body copy.
- Do not use em dashes.
- Do not use ellipses.
- Do not use exclamation marks.
- Do not stack punctuation.
- Avoid parentheses unless they prevent confusion.

Good:

> After the payment is processed, your wallet balance should update.

Avoid:

> Your wallet balance is running low — add credit soon!

## Email topic standards

Use these standards for common Keysender transactional emails. Each standard follows the same rule: state the problem once, give the solution once, then include only the details needed to identify the item.

### Reset Password Request

Problem: A password reset was requested.

Solution: Reset the password using the secure link.

Required details:

- Recipient email.
- Link expiry, if available.

Primary button:

> Reset password

What happens next:

> The password changes after the reset is completed.

Support or security line:

> If you did not request this, ignore this email or secure your account.

### Sign-up Email Confirmation

Problem: The email address needs confirmation.

Solution: Confirm the email address.

Required details:

- Recipient email.
- Account name, if needed.

Primary button:

> Confirm email

What happens next:

> Account setup can continue after the email is confirmed.

### New Order Received

Problem: A new order was received.

Solution: Review the order only if action is needed.

Required details:

- Order ID.
- Connected channel.
- Status.

Primary button:

> View order

What happens next:

> Keysender will fulfill the order automatically unless review or inventory action is required.

### Order Dispatched

Problem: None. The order was fulfilled.

Solution: No action is needed.

Required details:

- Order ID.
- Connected channel.
- Status.

Primary button:

> View order

What happens next:

> The buyer can access the delivered code.

### Order Held for Fraud Review

Problem: The order is held for review.

Solution: Wait for review unless Keysender asks for action.

Required details:

- Order ID.
- Connected channel.
- Status.

Primary button:

> View order

What happens next:

> Keysender will update the order after review.

Do not include:

- Risk score.
- Abuse logic.
- Fraud thresholds.
- Internal review rules.

### Order Held Due to Low Inventory

Problem: The order cannot be fulfilled because inventory is too low or unavailable.

Solution: Add inventory.

Required details:

- Order ID.
- SKU.
- Current stock, if available.

Primary button:

> Add inventory

What happens next:

> Fulfillment can continue after inventory is added.

### Order Sync Failed

Problem: Orders did not sync for a connected channel.

Solution: Retry sync or reconnect the channel.

Required details:

- Connected channel.
- Last sync time, if available.
- Status.

Primary button:

> Review sync

What happens next:

> Orders may not import until sync is restored.

### Low Inventory Warning

Problem: Inventory is running low.

Solution: Add more codes.

Required details:

- SKU.
- Current stock.
- Low stock limit.

Primary button:

> Add inventory

What happens next:

> Fulfillment may be interrupted if stock reaches zero.

Do not repeat:

- The SKU outside the details block unless there is no details block.
- The phrase "low inventory" in every section.
- A message row that repeats the body.

### Inventory Out of Stock

Problem: Inventory is out of stock.

Solution: Add inventory.

Required details:

- SKU.
- Product name, if available.
- Connected channel, if affected.

Primary button:

> Add inventory

What happens next:

> New orders may stay unfulfilled until inventory is added.

### Inventory Sync Failed

Problem: Inventory did not sync.

Solution: Retry sync or reconnect the channel.

Required details:

- Connected channel.
- SKU, if only one SKU is affected.
- Last sync time, if available.

Primary button:

> Review inventory sync

What happens next:

> Stock levels may not update until sync is restored.

### Wallet Running Low

Problem: Wallet balance is low.

Solution: Add credit.

Required details:

- Current balance.
- Low balance limit, if available.
- Account.

Primary button:

> Add credit

What happens next:

> Fulfillment may be interrupted if credits run out.

### Out of Credits

Problem: The account is out of credits.

Solution: Add credit.

Required details:

- Account.
- Current balance.
- Status.

Primary button:

> Add credit

What happens next:

> Fulfillment or account actions stay limited until credits are added.

### Payment Failed

Problem: Payment failed.

Solution: Update the payment method or retry payment.

Required details:

- Account.
- Amount, if available.
- Payment method, only if safe.
- Status.

Primary button:

> Update payment method

What happens next:

> Plan access or billing actions may stay limited until payment is completed.

### Integration Connected

Problem: None. The integration is connected.

Solution: No action is needed.

Required details:

- Connected channel.
- Account.
- Status.

Primary button:

> View integration

What happens next:

> Keysender can sync orders and inventory for this channel.

### Integration Disconnected

Problem: The integration is disconnected.

Solution: Reconnect the channel.

Required details:

- Connected channel.
- Account.
- Status.

Primary button:

> Reconnect channel

What happens next:

> Orders and inventory may not sync until the channel is reconnected.

### Platform Token Disconnected

Problem: The platform token is disconnected.

Solution: Reconnect or renew access.

Required details:

- Connected channel.
- Account.
- Status.

Primary button:

> Reconnect channel

What happens next:

> Sync and fulfillment may be affected until access is restored.

### Token Expiring Soon

Problem: The platform token expires soon.

Solution: Renew the token.

Required details:

- Connected channel.
- Expiration date.
- Account.

Primary button:

> Renew token

What happens next:

> The channel may disconnect if the token expires.

### New API Token

Problem: A new API token was created.

Solution: Review it only if it was not expected.

Required details:

- Token name.
- Created time.
- Last characters, if safe.

Primary button:

> Review API tokens

What happens next:

> No action is needed if this was expected.

Do not include:

- Full API token.
- Full secret.
- Internal authentication data.

### Code Rejected and Held

Problem: A code was rejected and held.

Solution: Review or replace the code if action is required.

Required details:

- SKU.
- Upload batch, if available.
- Status.

Primary button:

> Review code

What happens next:

> Held codes cannot be used for fulfillment until resolved.

Do not include:

- Internal validation logic.
- Exploit details.

### Code Is Not Unique

Problem: A duplicate code was detected.

Solution: Replace or remove the duplicate.

Required details:

- SKU.
- Upload batch, if available.
- Status.

Primary button:

> Review inventory

What happens next:

> Duplicate codes cannot be used for fulfillment.

### Plan Created

Problem: None. The plan was created.

Solution: No action is needed unless setup remains incomplete.

Required details:

- Plan name.
- Start date.
- Account.

Primary button:

> Manage plan

What happens next:

> The plan is active from the listed start date.

### Plan Upgrade

Problem: None. The plan was upgraded.

Solution: No action is needed.

Required details:

- New plan.
- Effective date.
- Account.

Primary button:

> Manage plan

What happens next:

> New limits or pricing apply from the effective date.

### Plan Downgrade

Problem: None. The plan was downgraded.

Solution: Review limits only if needed.

Required details:

- New plan.
- Effective date.
- Account.

Primary button:

> Manage plan

What happens next:

> New limits apply from the effective date.

### Plan Cancelled

Problem: The plan was cancelled.

Solution: Manage the plan only if cancellation was not intended.

Required details:

- Plan name.
- Access end date.
- Account.

Primary button:

> Manage plan

What happens next:

> Access remains active until the listed end date, if applicable.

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
- Full bank details.

## Email review checklist

Before using a transactional email, confirm:

- The subject line is clear and status-based.
- The preheader adds new context.
- The first sentence states what happened.
- The required action is clear.
- The problem appears once.
- The action appears once.
- The SKU, order ID, account, or channel is not repeated unnecessarily.
- There is only one primary action.
- The button label uses a direct verb.
- The details block includes only necessary fields.
- The email does not include a repeated message row.
- The email does not overexplain.
- The email does not include marketing copy.
- The email does not expose internal rules or unsafe details.
- The support direction is short and only included when needed.
- Bullets and punctuation render correctly.

## Final email standard

Every Keysender transactional email should feel like this:

> Problem.
> Solution.
> Details needed to identify it.
> Result.
