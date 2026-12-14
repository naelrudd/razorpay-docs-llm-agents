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

# Recurring Payments APIs for UPI

> List of Recurring Payments APIs available for UPI.

Available in
🇮🇳 India

You can use the Recurring Payments APIs to perform various actions using UPI as a payment method.

## API-wise Integration Checklist for UPI

### UPI Registration using Standard Checkout

* We recommend that you create a single customer id rather than multiple customer ids for the same customer. If their details change, you can use the [Edit Customer Details](https://razorpay.com/docs/api/customers/edit.md) API. Duplicate validation is done based on email ID and phone number.
* Use the `fail_existing : "1"` parameter so that the [API](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-authorization-transaction.md) returns the same details of the customer created earlier. If the `fail_existing : "0"` is used, the API throws an error and does not fetch the customer id previously created. This can help in the end-user journey experience if a customer is signing up despite having signed up earlier.
* Use the [Payments Downtime](https://razorpay.com/docs/api/payments/downtime) API to check for any ongoing downtimes that may impact the UPI Recurring.
* Ensure you pass all the token parameters while [creating an Order](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-authorization-transaction.md#1-1-2-create-an-order) for the authorisation transaction using the Standard Checkout method.
* Ensure you pass the value of the `recurring` parameter as `1` in the [Create an Authorisation Payment](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-authorization-transaction.md#1-1-3-create-an-authorisation-payment) API. If not passed, it would be considered a one-time payment. Once the authorisation payment is made, we request you verify the payment signature at your backend.
* To check the status of the token ID use the [Fetch Token](https://razorpay.com/docs/api/payments/recurring-payments/upi/tokens.md) API.
* Enable webhooks to check the status of the [token](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#check-token-status-using-webhooks) and [payments](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#check-payment-status-using-webhooks) and the [registration link](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#check-registration-link-status-using-webhooks). Use this only if your business is using it in a non-critical way. In critical scenarios, we recommend that you [fetch](https://razorpay.com/docs/api/payments/recurring-payments/emandate/tokens.md) APIs.
* A pre-debit notification is sent before the payment is deducted by the issuing bank. It is recommended that you check the presentment time in the [FAQ](https://razorpay.com/docs/payments/recurring-payments/upi/faqs.md) document before proceeding with the recurring payments.

### UPI Registration using a Registration Link

* Ensure to pass the below parameters while creating a registration link using the API:
  1. Customer details such as `name`, `email` and `contact`.
  2. `sms_notify` and `email_notify` as `true` to send notifications to customers.
  3. `amount` as `0` and `type` as `link`.
  4. `description` of the link.
  5. `subscription_registration` details such as:
     * `method` as `upi`
     * `max_amount` as `500`
     * `frequency` as `monthly` or `as_presented`

### Create Subsequent Payments

* Ensure the `token_id` passed is for the linked `customer_id` while creating a recurring payment.
* Use [webhook](https://razorpay.com/docs/payments/recurring-payments/subscribe-to-webhooks.md) to get real-time updates of payment.

## List of Recurring Payments APIs

The table below lists the various Recurring Payments APIs available for UPI and gives a brief description of each API:

| API | Description |
| - | - |
| [Create Authorisation Transaction using Checkout](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-authorization-transaction.md#1-1-using-razorpay-apis) | API to create an authorisation transaction using Razorpay Checkout. |
| [Create Authorisation Transaction using Registration Link](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-authorization-transaction.md#1-2-using-a-registration-link) | API to create an authorisation transaction using Registration Link. |
| [Fetch Tokens using Payment id](https://razorpay.com/docs/api/payments/recurring-payments/upi/tokens.md#2-1-fetch-token-by-payment-id) | API to fetch tokens using the Payment id. |
| [Fetch Tokens using Customer id](https://razorpay.com/docs/api/payments/recurring-payments/upi/tokens.md#2-2-fetch-tokens-by-customer-id) | API to fetch tokens using the Customer id. |
| [Delete Tokens](https://razorpay.com/docs/api/payments/recurring-payments/upi/tokens.md#2-4-delete-tokens) | API to delete tokens. |
| [Create Subsequent Payments](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-subsequent-payments.md) | API to create subsequent payments. |

### Related Information

* [Integrate Recurring Payments Using UPI](https://razorpay.com/docs/payments/recurring-payments/upi/integrate.md)
* [Supported Banks and Apps](https://razorpay.com/docs/payments/recurring-payments/upi/supported-banks.md)
