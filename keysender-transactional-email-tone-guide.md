# Keysender Transactional Email Tone Guide

This guide defines the tone for Keysender transactional emails, including account, order, inventory, billing, integration, API, plan, and review-status emails.

Transactional emails should keep the Keysender support voice: clear, direct, helpful, calm, respectful, specific, and action-focused.

The email should never feel like a marketing message. It should feel like a reliable system notification that helps the recipient move forward without wasting space.

## Core tone

Keysender transactional emails should be:

- Clear.
- Direct.
- Helpful.
- Calm.
- Respectful.
- Action-focused.
- Specific.
- Brief.

The tone should answer four questions:

1. What happened?
2. What does it affect?
3. What should the recipient do?
4. What happens next?

## Main tone rule

State the problem once. State the solution once.

Good:

> Inventory is running low. Add more codes to keep fulfillment running.

Good:

> Your payment failed. Update your payment method or retry the payment.

Avoid:

> Inventory is running low for this SKU. This low inventory warning means inventory is low and you need to add inventory before the SKU runs out of inventory.

## Problem to solution rule

Each email should follow this logic:

| If this happens | Say this action |
|---|---|
| Inventory is low | Add more codes. |
| Inventory is out of stock | Add inventory to restart fulfillment. |
| Wallet balance is low | Add credit. |
| Account is out of credits | Add credit to restore fulfillment. |
| Payment failed | Update the payment method or retry payment. |
| Integration is disconnected | Reconnect the channel. |
| Platform token is disconnected | Reconnect or renew access. |
| Token expires soon | Renew the token before it expires. |
| Order sync failed | Review sync or reconnect the channel. |
| Inventory sync failed | Review inventory sync or reconnect the channel. |
| Order is held for review | Wait for review unless action is requested. |
| Order is held for low inventory | Add inventory. |
| Code is rejected or held | Review or replace the code if required. |
| Code is not unique | Replace or remove the duplicate. |
| API token was created | Review tokens only if this was not expected. |
| Plan changed | Review the plan if the change was not intended. |

## Repetition control

Transactional emails should not repeat the same phrase to sound more urgent.

Rules:

- Do not repeat the problem in the subject, header, alert card, first sentence, details row, and footer.
- Do not repeat the SKU or order ID in multiple sections.
- Do not repeat the action more than once before the button.
- Do not include a message row if it repeats the body copy.
- Do not restate the same consequence in the preheader and closing line.

Good:

> Inventory is running low. Add more codes to keep fulfillment running.

Details:

- SKU: {{sku}}.
- Current stock: {{current_inventory}}.
- Low stock limit: {{low_stock_limit}}.

Avoid:

> Low inventory warning for {{sku}}. Inventory is low for {{sku}}. Add inventory for {{sku}} because this SKU has low inventory.

## Tone by urgency

Use the tone that matches the severity of the email.

### Low urgency

Use for confirmations, successful actions, and informational updates.

Examples:

- Sign-up email confirmation.
- Integration connected.
- New API token.
- Plan created.
- Plan upgraded.

Tone:

- Calm.
- Short.
- Confirming.
- No pressure.

Good:

> Shopify is connected to Keysender. Orders and inventory can now sync for this channel.

Avoid:

> Great news, your Shopify integration is now connected and ready to go!

### Medium urgency

Use when the vendor should act soon but service is not fully blocked yet.

Examples:

- Low inventory warning.
- Wallet running low.
- Token expiring soon.
- Platform token warning.

Tone:

- Direct.
- Specific.
- Action-focused.
- Not alarming.

Good:

> Inventory is running low. Add more codes to keep fulfillment running.

Good:

> Your wallet balance is low. Add credit to avoid interrupted fulfillment.

Avoid:

> You may want to add inventory soon to avoid possible problems.

### High urgency

Use when order fulfillment, sync, payment, inventory, or account access is blocked or at risk.

Examples:

- Out of credits.
- Payment failed.
- Inventory out of stock.
- Order sync failed.
- Inventory sync failed.
- Integration disconnected.

Tone:

- Firm.
- Clear.
- Immediate.
- Helpful.

Good:

> Your account is out of credits. Add credit to restore order fulfillment.

Good:

> Shopify is disconnected. Reconnect the channel to restart order and inventory sync.

Avoid:

> We are sorry to inform you that your fulfillment experience may be impacted.

### Review or hold emails

Use when an order, code, or account action is held for review.

Examples:

- Order held for fraud review.
- Order held due to low inventory.
- Code rejected and held.
- Code is not unique.

Tone:

- Firm.
- Neutral.
- Clear.
- Non-accusatory.

Good:

> This order is held for review. No action is needed right now.

Good:

> This order is held because inventory is unavailable. Add inventory to continue fulfillment.

Avoid:

> Your order looks suspicious and may be fraudulent.

## Vendor tone

Most transactional emails are sent to vendors. Write to vendors as business partners who manage stock, connected channels, fulfillment, claims, balances, and payouts.

Use:

- Your account.
- Your order.
- Your SKU.
- Your connected channel.
- Your integration.
- Your inventory.
- Your wallet.
- Your plan.
- Your API token.

Avoid:

- User.
- Client.
- Merchant, unless the connected channel uses that term in its own UI.
- Customer, when the email means the vendor.

## Guest tone

Guest emails should be shorter and simpler than vendor emails.

A guest is the end buyer who receives a code through Keysender or the Keysender Access Page.

Use guest tone when the email is about:

- Access Page delivery.
- Guest claim status.
- Email confirmation for an end buyer.
- Password reset, only when the recipient is acting as an end buyer.

Guest tone rules:

- Keep the message simple.
- Explain Keysender's role only when needed.
- Do not mention vendor tools, fraud logic, sync settings, inventory rules, billing rules, or internal review steps.

Use this explanation only when needed:

> Your order was delivered through Keysender, which is why this email came from our domain. Keysender is the delivery platform the seller used, like the postal service, not always the shop that sold the order.

## Direct language

Use short sentences and direct verbs.

Use:

- Confirm.
- Reset.
- Add.
- Clear.
- Reconnect.
- Review.
- Retry.
- Update.
- Open.
- Check.
- Complete.
- Create.
- Upgrade.
- Downgrade.
- Cancel.

Avoid:

- Kindly.
- Please kindly.
- At your earliest convenience.
- It is recommended that.
- You may want to.
- We noticed that there may be.
- Due to various reasons.
- Rest assured.
- We understand your frustration.
- We apologize for any inconvenience.

## Required action tone

When the recipient must act, make the action sound required.

Good:

> Add credit to restore order fulfillment.

Good:

> Reconnect Shopify to restart order sync.

Good:

> Add more codes before stock reaches zero.

Avoid:

> You may want to add credit.

Avoid:

> It might be a good idea to reconnect Shopify.

## No-action-needed tone

When no action is required, say that clearly.

Good:

> No action is needed.

Good:

> No action is needed right now. Keysender will send another update when the review is complete.

Avoid:

> You do not need to worry about this right now.

## Inventory tone

Inventory emails should be direct and operational.

Use this formula:

```md
[Inventory status.] [Required inventory action.] [Consequence if the action is not completed.]
```

Good:

> Inventory is running low. Add more codes to keep fulfillment running.

Good:

> Inventory is out of stock. Add inventory to restart fulfillment.

Avoid:

> You might run into order issues if you do not have enough inventory.

Avoid:

> Inventory is low for this SKU and the SKU may run out of inventory, so this low inventory warning is being sent to warn you about low inventory.

## Billing and credit tone

Use firm language for wallet, credits, payment failures, and plan billing.

Rules:

- Say what happened.
- Say what is limited, if anything.
- Say what action restores service.
- Do not apologize for required payment.
- Do not threaten the vendor.
- Do not make payment sound optional.

Good:

> Your payment failed. Update your payment method or retry the payment.

Good:

> Your account is out of credits. Add credit to restore order fulfillment.

Avoid:

> We are sorry, but your account appears to be low on funds. Please kindly add funds when possible.

## Integration and token tone

Integration emails should clearly state connection status and what the vendor should do.

Good:

> Shopify is disconnected. Reconnect the channel to restart order and inventory sync.

Good:

> Your platform token expires soon. Renew the token before the channel disconnects.

Avoid:

> There seems to be a possible integration problem.

## Fraud, hold, and review tone

Review emails must be clear without exposing internal rules.

Use:

- Held for review.
- Review is in progress.
- Keysender will update the order after review.
- No action is needed right now.
- Submit a claim if the issue is not resolved.

Avoid:

- Suspicious.
- Fraudulent buyer.
- Risk score.
- Abuse pattern.
- Internal threshold.
- Detection logic.
- Exact review rules.

Good:

> The order is held for fraud review. No action is needed right now.

Avoid:

> The order triggered fraud checks because the buyer matched internal risk rules.

## Security and API tone

Security emails should be calm, direct, and precise.

Use:

- If this was you, no action is needed.
- If this was not you, revoke the token and reset your password.
- This link expires in [time].
- Never share this link.

Avoid:

- Scary language.
- Unconfirmed accusations.
- Technical details that do not help the recipient act.

Good:

> A new API token was created. If this was you, no action is needed. If this was not you, revoke the token and reset your password.

## Plan change tone

Plan emails should confirm the account change and explain what happens next.

Good:

> Your plan was upgraded to Pro. The new plan limits are now active.

Good:

> Your plan was cancelled. Access remains active until the end of the current billing period.

Avoid:

> We are sad to see you go.

## Subject line tone

Subject lines should be short, specific, and status-based.

Use:

- Reset your Keysender password.
- Confirm your Keysender email.
- New order received.
- Order held for review.
- Low inventory warning.
- Payment failed.
- Shopify disconnected.
- Your API token was created.

Avoid:

- Important update.
- Action required, unless action is truly required.
- We need your attention.
- Something went wrong.
- Your Keysender account needs help.
- Low inventory warning for {{sku}}, when the SKU is already in the details block.

## Button tone

Buttons should use clear action verbs.

Use:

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
- Fix issue.

## Footer support tone

Support directions should be short and used only when needed.

Use:

> If this does not look right, submit a claim so Keysender Support can review it.

Use for security emails:

> If this was not you, secure your account now.

Avoid:

> If you have any questions, concerns, feedback, or additional details, please do not hesitate to reach out to our dedicated support team.

## Punctuation tone

Punctuation should keep emails clear and easy to render.

Rules:

- Use periods at the end of full sentences.
- Use a colon only before a list or direct explanation.
- Avoid semicolons in email body copy.
- Do not use em dashes.
- Do not use ellipses.
- Do not use exclamation marks in transactional emails.
- Do not stack punctuation.

Good:

> Your wallet balance is low. Add credit to avoid interrupted fulfillment.

Avoid:

> Your wallet balance is low — add credit soon!

## Final tone standard

Every Keysender transactional email should feel like this:

> One problem.
> One solution.
> Only the details needed.
> One next result.
