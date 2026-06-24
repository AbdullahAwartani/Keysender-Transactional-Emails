# Keysender Transactional Email Tone Guide

This guide defines the tone for Keysender transactional emails, including account, order, inventory, billing, integration, API, plan, and review-status emails.

Transactional emails should keep the same Keysender support voice: firm, clear, direct, helpful, respectful, and action-focused. The goal is to tell the recipient what happened, what it means, and what action they need to take.

## Core tone

Keysender transactional emails should be:

- Clear.
- Direct.
- Helpful.
- Calm.
- Respectful.
- Action-focused.
- Specific.

The email should never feel like a marketing message. It should feel like a reliable system notification that helps the recipient move forward.

## Main tone rule

State the status first. Then give the action.

Good:

> Your order was held for fraud review. No action is needed right now. Keysender will update the order when the review is complete.

Good:

> Your wallet balance is running low. Add credit now to avoid interrupted fulfillment.

Avoid:

> We noticed that there may be a situation with your account that could potentially affect some services if left unresolved.

## Email tone by urgency

Use the tone that matches the severity of the email.

### Low urgency

Use for confirmations, successful actions, and informational updates.

Examples:

- Sign-up email confirmation.
- Integration connected.
- New API token.
- Plan created.

Tone:

- Calm.
- Short.
- Confirming.
- No pressure.

Good:

> Your Shopify integration is connected. Keysender can now sync orders and inventory for this channel.

### Medium urgency

Use when the vendor should act soon but service is not fully blocked yet.

Examples:

- Low inventory warning.
- Wallet running low.
- Token expiring soon.
- Platform token disconnected.

Tone:

- Direct.
- Specific.
- Action-focused.
- Not alarming.

Good:

> Your wallet balance is running low. Add credit to keep order fulfillment running without interruption.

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

> Your account is out of credits. Add credit now to restore order fulfillment.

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

> This order is held for fraud review. Keysender will update the order after the review is complete.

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

- Email confirmation for an end buyer.
- Access Page delivery.
- Guest claim status.
- Password reset, only when the recipient is acting as an end buyer.

Guest tone rules:

- Keep the message simple.
- Explain Keysender's role only when needed.
- Do not mention vendor tools, fraud logic, sync settings, inventory rules, or internal review steps.

Use this explanation only when needed:

> Your order was delivered through Keysender, which is why this email came from our domain. Keysender is the delivery platform the seller used, like the postal service, not always the shop that sold the order.

## Product terminology

Use Keysender product terms consistently.

| Term | Use |
|---|---|
| Vendor | Keysender customer selling digital goods. |
| Guest | End buyer receiving a code. |
| Access Page | Keysender-hosted code delivery page. |
| SKU | Sellable product or offer in Keysender. |
| Offer | Sellable listing or product offer, depending on context. |
| Connected channel | Any sales destination or automation connected to Keysender. |
| Digital marketplace | Platforms focused on digital goods, game keys, software licenses, and similar products. |
| Marketplace | Broader retail or general commerce marketplaces. |
| Ecommerce platform | Storefront systems the vendor owns or manages. |
| Automation | Workflow tools such as Zapier. |
| Wallet | Vendor balance used for credits and account activity. |
| Credit | Funds added to the vendor account. |
| Claim | Guest-raised or vendor-raised issue that needs review. |
| API token | Token used to connect or authenticate API access. |
| Platform token | Token used to keep a connected channel authenticated. |

## Channel terminology

Use the correct channel term.

### Digital marketplace

Use **digital marketplace** for platforms focused on digital goods, game keys, software licenses, and similar products.

Examples:

- G2A.
- Eneba.
- Kinguin.
- K4G.
- Gamivo.

### Marketplace

Use **marketplace** for broader retail or general commerce marketplaces.

Examples:

- eBay.
- Amazon.
- Allegro.
- Mercado Libre.

### Ecommerce platform

Use **ecommerce platform** for storefront systems the vendor owns or manages.

Examples:

- Shopify.
- WooCommerce.
- BigCommerce.

### Automation

Use **automation** for workflow tools.

Example:

- Zapier.

### Connected channel

Use **connected channel** as the umbrella term for any sales destination or automation connected to Keysender.

Do not use marketplace as the umbrella term for every connected channel.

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

When the recipient must take action, make the action sound required.

Good:

> Add credit to restore order fulfillment.

Good:

> Reconnect Shopify to restart order sync.

Avoid:

> You may want to add credit.

Avoid:

> It might be a good idea to reconnect Shopify.

## No-action-needed tone

When no action is required, say that clearly.

Good:

> No action is needed. This email confirms that your integration is connected.

Good:

> No action is needed right now. Keysender will send another update when the review is complete.

Avoid:

> You do not need to worry about this right now.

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

> Your payment failed. Update your payment method to keep your plan active.

Good:

> Your account is out of credits. Add credit now to restore order fulfillment.

Avoid:

> We are sorry, but your account appears to be low on funds. Please kindly add funds when possible.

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

## Inventory tone

Inventory emails should be direct and operational.

Good:

> Inventory is out of stock for this SKU. Add inventory to restart fulfillment.

Good:

> Inventory is running low for this SKU. Add more codes before fulfillment is interrupted.

Avoid:

> You might run into order issues if you do not have enough inventory.

## Integration and token tone

Integration emails should clearly state connection status and what the vendor should do.

Good:

> Your Shopify integration is disconnected. Reconnect Shopify to restart order and inventory sync.

Good:

> Your platform token expires soon. Renew the token before it disconnects the channel.

Avoid:

> There seems to be a possible integration problem.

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

> A new API token was created for your account. If this was you, no action is needed. If this was not you, revoke the token and reset your password.

## Plan change tone

Plan emails should confirm the account change and explain what happens next.

Good:

> Your plan was upgraded to Pro. The new plan limits are now active on your account.

Good:

> Your plan was cancelled. Your account will keep access until the end of the current billing period.

Avoid:

> We are sad to see you go.

## Subject line tone

Subject lines should be short, specific, and status-based.

Use:

- Reset your Keysender password.
- Confirm your Keysender email.
- New order received.
- Order held for review.
- Add credit to restore fulfillment.
- Shopify disconnected from Keysender.
- Your API token was created.

Avoid:

- Important update.
- Action required, unless action is truly required.
- We need your attention.
- Something went wrong.
- Your Keysender account needs help.

## Button tone

Buttons should use clear action verbs.

Use:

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
- Proceed.
- Continue, unless the next step is obvious.
- Fix issue, unless the issue is named nearby.

## Footer support tone

Support directions should be short.

Use:

> If this does not look right, submit a claim so Keysender Support can review it.

Use for security emails:

> If you did not request this, secure your account now.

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

> Your wallet balance is running low. Add credit to avoid interrupted fulfillment.

Avoid:

> Your wallet balance is running low — add credit soon!

## Final tone standard

Every Keysender transactional email should feel like this:

> This happened.
> Here is what it means.
> Do this if action is needed.
> Confirm the result or wait for the next update.
