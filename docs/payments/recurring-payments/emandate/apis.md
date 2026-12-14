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

# Recurring Payments APIs for Emandate

> List of Recurring Payments APIs available for Emandate.

Available in
🇮🇳 India

You can use the Recurring Payments APIs to perform various actions using Emandate as a payment method.

## API-wise Integration Checklist for Emandate

### Emandate Registration using Standard Checkout

* We recommend that you create a single customer id rather than multiple customer ids for the same customer. If the cutomer's details change, you can use the [Edit Customer Details](https://razorpay.com/docs/api/customers/edit.md) API. Duplicate validation is done based on email ID and phone number.
* Use the `fail_existing : "1"` parameter so that the [API](https://razorpay.com/docs/api/payments/recurring-payments/emandate/create-authorization-transaction.md#request-parameters) returns the same details of the customer created earlier. If the `fail_existing : "0"` is used, the API throws an error and does not fetch the customer id previously created. This can help in the end-user journey experience if a customer is signing up despite having signed up earlier.
* We recommend that you have the customer’s mode of payment.
* Let customers choose the method they want to authenticate the transaction. In this way, the customer gets to select the auth type in checkout and link.
* Let customers choose the bank account and fill in those details that they wish to make the recurring payment. This can reduce the load of having the details and we can handle the errors accordingly.
* Use the [Payments Downtime](https://razorpay.com/docs/api/payments/downtime) API to check for any ongoing downtimes that might affect the Mandate registration.
* Ensure you pass all the token parameters while [creating an Order](https://razorpay.com/docs/api/payments/recurring-payments/emandate/create-authorization-transaction.md#1-1-2-create-an-order) for the authorisation transaction using the Standard Checkout method.
* Ensure you pass the value of the `recurring` parameter as `1` in the [Create an Authorisation Payment](https://razorpay.com/docs/api/payments/recurring-payments/emandate/create-authorization-transaction.md#1-1-3-create-an-authorisation-payment) API. If not passed, it would be considered a one-time payment. Once the authorisation payment is made, we request you verify the payment signature at your backend.
* You cannot edit the details of the token once you register the mandate.
* Enable webhooks to check the status of the [token](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#check-token-status-using-webhooks) and [payments](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#check-payment-status-using-webhooks) and use this only if your business is using it in a non-critical way. In critical scenarios, we recommend you [fetch](https://razorpay.com/docs/api/payments/recurring-payments/emandate/tokens.md) APIs.
* Once the payment is made, we send a payment ID, order ID and signature in the response. After the signature verification is done, you can fetch the token using the [Fetch Token by Payment ID](https://razorpay.com/docs/api/payments/recurring-payments/emandate/tokens.md#2-1-fetch-token-by-payment-id) API.
* The token will be confirmed for HDFC and SBI in T+1 days. Refer to the [FAQ](https://razorpay.com/docs/payments/recurring-payments/emandate/faqs.md) section for more information.
* For all the payments, handle the error description on the server-side.

### Emandate Registration using a Registration Link

* Share access to your team members based on the [roles](https://razorpay.com/docs/payments/dashboard/account-settings/manage-team.md#standard-user-roles)you would like to assign them if you create a registration link via the Dashboard.
* Ensure to pass the below parameters while creating a registration link using the API:
  1. Customer details such as `name`, `email` and `contact`.
  2. `currency` as `INR`.
  3. `sms_notify` and `email_notify` as `true` to send notifications to customers.
  4. `amount` as `0` and `type` as `link`.
  5. `description` of the link.
  6. `subscription_registration` details such as `method`.
* You can use the [Fetch a Payment](https://razorpay.com/docs/api/payments/fetch-with-id.md) API to know the status of the payment.

### Create Subsequent Payments

* Ensure the amount does not exceed the max amount set while [creating an order](https://razorpay.com/docs/api/payments/recurring-payments/emandate/create-subsequent-payments.md#3-1-create-an-order-to-charge-the-customer).
* Ensure the token id is in the `confirmed` state before initiating the recurring payment.
* Ensure the `token_id` passed is for the linked `customer_id` while creating a recurring payment.
* To ensure same-day debit authorization, Razorpay must receive the request by 8:59 a.m. on a bank working day.
* In the case of Emandate, the process varies from bank to bank. If the Emandate is registered using a Netbanking login, it can take up to 2 working days for payment authorization.

| Method | Bank | TAT Guidelines |
| - | - | - |
| Emandate | ICICI Bank | Real-time |
| Emandate | Axis | Same day |
| Emandate | HDFC Bank | T+1 working days |
| Emandate | State Bank of India | T+1 working days |
| Emandate | All Banks under NPCI ENACH | Same day |

* Use [webhook](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#check-payment-status-using-webhooks) to get real-time updates of payment.
* After the debit request is created, payment will be in the `created` state. You can use the [Fetch a Payment](https://razorpay.com/docs/api/payments/fetch-with-id.md) API to know the status of the payment.

## List of Recurring Payments APIs

The table below lists the various Recurring Payments APIs available for Emandate and gives a brief description of each API:

| API | Description |
| - | - |
| [Create Authorisation Transaction using Checkout](https://razorpay.com/docs/api/payments/recurring-payments/emandate/create-authorization-transaction.md#1-1-using-razorpay-apis) | API to create an authorisation transaction using Razorpay Checkout. |
| [Create Authorisation Transaction using Registration Link](https://razorpay.com/docs/api/payments/recurring-payments/emandate/create-authorization-transaction.md#1-2-using-a-registration-link) | API to create an authorisation transaction using Registration Link. |
| [Fetch Tokens using Payment id](https://razorpay.com/docs/api/payments/recurring-payments/emandate/tokens.md#2-1-fetch-token-by-payment-id) | API to fetch tokens using the Payment id. |
| [Fetch Tokens using Customer id](https://razorpay.com/docs/api/payments/recurring-payments/emandate/tokens.md#2-2-fetch-tokens-by-customer-id) | API to fetch tokens using the Customer id. |
| [Delete Tokens](https://razorpay.com/docs/api/payments/recurring-payments/emandate/tokens.md#2-3-delete-tokens) | API to delete tokens. |
| [Create Subsequent Payments](https://razorpay.com/docs/api/payments/recurring-payments/emandate/create-subsequent-payments.md) | API to create subsequent payments. |

### Registration and Charge First Payment Together

| API | Description |
| - | - |
| [Create Authorisation Transaction](https://razorpay.com/docs/api/payments/recurring-payments/emandate/auto-debit.md#1-create-an-authorisation-transaction) | API to create an authorisation transaction. |
| [Fetch Tokens using Payment id](https://razorpay.com/docs/api/payments/recurring-payments/emandate/auto-debit.md#2-1-fetch-token-by-payment-id) | API to fetch tokens using the Payment id. |
| [Fetch Tokens using Customer id](https://razorpay.com/docs/api/payments/recurring-payments/emandate/auto-debit.md#2-2-fetch-tokens-by-customer-id) | API to fetch tokens using the Customer id. |
| [Delete Tokens](https://razorpay.com/docs/api/payments/recurring-payments/emandate/auto-debit.md#2-3-delete-tokens) | API to delete tokens. |
| [Create Subsequent Payments](https://razorpay.com/docs/api/payments/recurring-payments/emandate/auto-debit.md#3-create-subsequent-payments) | API to create subsequent payments. |

### Related Information

* [Integrate Recurring Payments Using Emandate](https://razorpay.com/docs/payments/recurring-payments/emandate/integrate.md)
* [Charge Customers During Registration - Use Cases and Payment Methods](https://razorpay.com/docs/payments/recurring-payments/emandate/charge-customer-during-registration.md)
* [Supported Banks and Apps](https://razorpay.com/docs/payments/recurring-payments/emandate/supported-banks.md)
* [Errors](https://razorpay.com/docs/payments/recurring-payments/errors.md)
