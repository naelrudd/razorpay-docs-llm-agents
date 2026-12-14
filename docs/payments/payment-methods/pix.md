---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://razorpay.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Pix — Instant Bank Payments for Brazilian Customers

> Accept instant bank payments from Brazilian customers via Pix on Razorpay Standard Checkout. Customers pay in BRL directly from their bank account using a QR code or Pix Copia e Cola.

Pix is Brazil's instant payment system, operated by Banco Central do Brasil (BCB). It is widely used across Brazil. Enabling Pix at checkout lets your Brazilian customers pay straight from their bank account using a payment method they already use daily.

Razorpay manages the end-to-end integration with Pix. No separate contract with a Brazilian acquirer is required.

> [!NOTE]
>
> **Handy Tips**
>
> * Pix is operated by Banco Central do Brasil. Customers authorise every payment inside their own banking app.
> * Pix is currently available for **Brazil** customers only. The customer must hold a Pix-enrolled Brazilian account.
> * Pix payments are always made in BRL, and your Brazilian customer sees the amount in BRL at checkout.

## Advantages

Enabling Pix gives you the following benefits:

* **No Integration Changes**: Pix works with your existing Razorpay Standard Checkout integration. Razorpay collects everything Pix requires directly from your customer at checkout.

* **Reach Customers Without Cards**: Pix is Brazil's most widely used payment method and covers a large segment of customers who do not hold credit or debit cards.

* **No Card-Style Chargebacks**: Pix is push-based and authenticated by the customer in their own banking app, so there is no card-style chargeback process. Pix does have a fraud reversal mechanism called MED, which can result in an amount being debited from you. See [Refunds](#refunds).

* **Immediate Payment Confirmation**: Payment confirms within seconds of customer approval, so you can release goods or services without waiting for an authorisation-to-capture window.

## Prerequisites

Before enabling Pix, ensure the following:

* Active Razorpay account with **International Payments** enabled.
* **KYB (Know Your Business)** verification completed on the Razorpay Dashboard.
* You are a **PFB (Platform Fee Bearer)** merchant. This means Razorpay's platform fees are borne by you (the merchant), not passed to the customer.

> [!NOTE]
>
> **Handy Tips**
>
> Merchants onboarded to Razorpay after January 2026 do not need to complete a separate KYB verification as your existing onboarding covers it. You just have to activate it on your Razorpay Dashboard.

## Restricted Categories

Pix is not available for the following merchant categories. If your MCC falls in a restricted category, Pix will not appear for activation on your Dashboard.

| Restricted Category | Examples |
| - | - |
| Gambling, Betting | Online casinos, sports betting, lotteries |
| Adult Content | Adult entertainment, dating services |
| Tobacco, Vaping | Cigarettes, e-cigarettes, vape products |
| Weapons, Ammunition | Firearms, knives, ammunition |
| Cryptocurrency | Crypto exchanges, NFT platforms, token sales |

## How to Enable Pix

Pix is activated via self-serve on the Razorpay Dashboard.

1. Log in to the [Razorpay Dashboard](https://dashboard.razorpay.com).
2. Navigate to **Settings → Payment Methods → International**.
3. Locate the **Pix** row and click **Enable**.
4. Complete KYB verification if prompted.
5. Pix appears automatically in your checkout for eligible Brazilian customers.

> [!NOTE]
>
> **Handy Tips**
>
> **Activation is instant when no further verification is needed.** If you are prompted to complete KYB in step 4, Pix becomes available once your verification is approved.

## Customer Eligibility

To pay with Pix, the customer needs the following:

* A Brazilian bank or payment account enrolled in Pix.
* A valid **CPF** (individuals) or **CNPJ** (businesses). Razorpay collects this at checkout after the customer selects Pix.
* A Pix transaction limit, set by their bank, that is high enough for the order. Customers pay in BRL only.

> [!NOTE]
>
> **Handy Tips**
>
> Brazilian banks apply a reduced nighttime transaction limit between **20:00 and 06:00** in the customer's local time, unless the customer has raised it with their bank. High-value payments attempted during these hours may fail for this reason.

## How It Works

Pix works like any other payment method on Razorpay Standard Checkout:

1. [Create Order](https://razorpay.com/docs/api/orders/create.md) with the amount and currency, using your existing [Standard Checkout](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard.md) integration.
2. Customer selects **Pix** on Razorpay Checkout.
3. Customer provides their **CPF or CNPJ** and name inline at checkout. Razorpay collects these directly from the customer — you are not required to pass them.
4. Customer is shown a **dynamic QR code** and a **Pix Copia e Cola** (copy-and-paste) payload, and approves the payment in their banking app.
5. Razorpay auto-captures the payment. You receive a `payment.captured` webhook. No manual action required.
6. Customer is redirected to your success or failure page. Order is confirmed.

The Pix code is valid for **30 minutes** from the time it is generated. Once it expires, it cannot be paid.

> [!NOTE]
>
> **Handy Tips**
>
> Pix requires a CPF or CNPJ that matches the paying account holder. As a merchant outside Brazil, you will not hold this information, which is why Razorpay collects it inline at checkout — and why enabling Pix requires no change to your integration.

![Pix as a Payment Method on Razorpay Checkout for Brazilian customers](https://mintlify.s3.us-west-1.amazonaws.com/razorpay-881012b3/static/docs-home/assets/pix-checkout.jpg)

## Create an Order for Pix

When creating a Razorpay order that may be paid via Pix, only the standard order fields are required.

Buyer, address and line item data are not required for a payment to succeed. Pass them only if you want them prefilled at checkout or returned in your reporting.

Parameters without the *optional* tag are mandatory.

> [accordion] Order-Level Fields
>
> `amount`
> : `integer` Order amount in paise (INR). Razorpay converts to BRL at checkout.
>
> `currency`
> : `string` Pass `INR`. Razorpay displays and collects the payment in BRL at checkout, converting at the time of the transaction.

> [accordion] Buyer Fields
>
> Passed via `customer_details` in the Order API. If missing, Razorpay collects these from the customer inline at checkout.
>
> `customer_details.tax_id` *optional*
> : `string` Customer CPF (individuals) or CNPJ (businesses). Must match the paying account holder. This information will be collected during checkout, if not passed here.
>
> `customer_details.name` *optional*
> : `string` Customer full name, as registered against the CPF or CNPJ. This information will be collected during checkout, if not passed here.
>
> `customer_details.email` *optional*
> : `string` Customer email address. Used for payment receipts. This information will be collected during checkout, if not passed here.
>
> `customer_details.phone` *optional*
> : `string` Customer phone with country code. For example, `+5511987654321`.

Address (`shipping_address`, `billing_address`) and `line_items` are optional and are passed through to your reporting only; they are not used to process Pix payments.

## Webhooks

All Pix payments are auto-captured. No manual capture step is required from your end. You receive standard Razorpay webhooks for each transaction.

| Status | Description | Webhook Event |
| - | - | - |
| Captured | Payment captured successfully. Settlement to follow. | `payment.captured` |
| Failed | Payment failed, expired or was not approved by the customer. Alternate payment methods are shown. | `payment.failed` |
| Refund initiated | Refund has been initiated. | `refund.created` |
| Refund processed | Refund completed successfully. | `refund.processed` |

Configure webhooks under **Dashboard → Accounts & Settings → Webhooks**. The `method` field in webhook payloads will show `pix`.

> [!WARNING]
>
> **Watch Out!**
>
> Pix is a push-based payment method. Your customer may complete the payment in their banking app after navigating away from your site. Always treat the `payment.captured` webhook as the source of truth rather than the browser redirect.

## Settlement

Pix payments are settled to your registered bank account on a **T+3 to T+5** cycle from the date of customer payment, in **INR**.

Payment confirmation in Brazil is immediate, but settlement to your account follows the cycle above as funds are converted to INR and repatriated.

## Refunds

Both full and partial refunds are supported. Refunds are processed in INR. Refer to the table below to understand the refund rules.

| Rule | Details |
| - | - |
| Time limit | Refunds must be initiated within 180 days from the original payment creation date. |
| Destination account | Refunds are returned only to the account the payment originated from. Pix does not support refunds to an alternative account. |
| Full refund | Entire order amount is refunded after deducting applicable charges. Use for cancellations, defective items or incorrect products. |
| Partial refund | A portion of the order is refunded after deducting applicable charges. Use for multi-item orders where some items are returned. |

To process a refund:

1. Go to **Dashboard → Transactions**
2. Select the Pix transaction
3. Click **Refund**.

> [!WARNING]
>
> **Watch Out!**
>
> Brazil has no card-style chargeback, but Pix has a fraud reversal mechanism called **MED (Mecanismo Especial de Devolução)**. A customer alleging fraud can request a reversal through their bank, generally within **80 days** of payment. Where a claim succeeds, the amount may be debited from your account.

## Testing

1. Switch to **Test Mode** in the Razorpay Dashboard.
2. Create a test order.
3. On the Checkout page, select **Pix** and complete the test flow.
4. Verify the payment status via Dashboard and webhook.

> [!NOTE]
>
> **Handy Tips**
>
> Test mode simulates paid, failed and expired Pix outcomes. Use the test CPFs provided in the Dashboard to trigger specific outcomes.

## Frequently Asked Questions (FAQs)

> [accordion] 1. Why is Pix not showing in my checkout?
>
> Pix appears only for Brazilian customers (detected at Razorpay Checkout). Verify your Pix activation status under **Settings → Payment Methods → International** on the Dashboard.

> [accordion] 2. Do I need to collect my customer's CPF or CNPJ?
>
> No. Razorpay collects the CPF or CNPJ from your customer inline at checkout. Your integration does not change and you do not need to pass these fields in the Order API.

> [accordion] 3. When do I get paid?
>
> Settlement follows a T+3 to T+5 cycle from the date of customer payment, in INR to your registered bank account. Payment confirmation in Brazil is immediate, but this does not mean immediate settlement to you. See [Settlement](#settlement) for details.

> [accordion] 4. Why can't I process a refund?
>
> Refunds must be initiated within 180 days of the payment creation date. Refunds can only be returned to the originating account. See [Refunds](#refunds) for details.

> [accordion] 5. Why did the customer's payment fail?
>
> The most common causes are a Pix code that expired before the customer approved it (codes are valid for 30 minutes), a bank transaction limit (including the reduced 20:00–06:00 nighttime limit), insufficient balance, or a CPF that does not match the paying account holder. Razorpay shows a generic error and automatically offers alternate payment methods.

> [accordion] 6. Is there any chargeback risk with Pix?
>
> Pix has no card-style chargeback. The only reversal path is MED, Brazil's fraud reversal mechanism, which customers can invoke through their bank generally within 80 days of payment. See [Refunds](#refunds) for details.

> [accordion] 7. What if the customer pays after leaving my site?
>
> The payment still succeeds and you receive the `payment.captured` webhook. Because Pix is push-based, always reconcile on the webhook rather than the browser redirect.
