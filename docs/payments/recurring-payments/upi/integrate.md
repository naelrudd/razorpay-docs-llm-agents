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

# Integrate Recurring Payments Using UPI

> Know how to integrate Recurring Payments using UPI as a payment method.

Available in
🇮🇳 India

The Recurring Payment integration involves the following steps:

1. [Mandate Registration](#1-mandate-registration)
2. [Fetch Mandate Registration Details](#2-fetch-mandate-registration-details)
3. [Charge Customers](#3-charge-customers)

## Prerequisites

* Raise a request with our [Support team](https://razorpay.com/support/#request) to get Recurring Payments activated on your account you are trying to integrate.
* Check if the UPI is enabled using the [Fetch Supported Methods](https://razorpay.com/docs/payments/recurring-payments/upi/supported-banks.md#fetch-supported-methods) API. Also, check the list of [supported banks and apps](https://razorpay.com/docs/payments/recurring-payments/upi/supported-banks.md) for UPI Recurring and enable it for your account.

## 1. Mandate Registration

Mandate registration is a process of creating a payment checkout form for customers to make **Authorisation Transaction** and register their UPI. A token will be generated once a customer makes this transaction.

Using this authorisation transaction, we can authenticate the customer's UPI and ensure that we can charge them recurring payments. The authorisation transaction can be created using Razorpay Standard Checkout or Registration Link.

> [!NOTE]
>
> **Handy Tips**
>
> The lending businesses can restrict their customers from pausing and cancelling the mandate by enabling OC125 functionality. Raise a request with our [Support team](https://razorpay.com/support/#request) to enable the same.

> [tab] Using Razorpay Standard Checkout
>
> Following is the authorisation transaction flow for Razorpay Standard Checkout method.
>
> ![](https://razorpay.com/docs/build/browser/assets/images/recurring-payments-authorization_transaction_standard_checkout.jpg)
>
> To create checkout form for customers to complete authorisation transaction using the Razorpay Standard Checkout method:
>
> > [!WARNING]
> >
> > **Watch Out!**
> >
> > The authorisation transaction using standard checkout can be created only using Razorpay APIs.
>
> 1. [**Create a customer**](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-authorization-transaction.md#1-1-1-create-a-customer) \
>    This returns a `customer_id`.
> 2. [**Create an order**](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-authorization-transaction.md#1-1-2-create-an-order) \
>    This returns an `order_id`. The order must be created for:
> 3. [**Create authorisation transaction**](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-authorization-transaction.md#1-1-3-create-an-authorisation-payment) \
>    Pass the `customer_id`, `order_id` and a few additional parameters in your checkout to create the authorization payment. The customer completes the authorization payment, which generates a `token`.

> [tab] Using a Registration Link
>
> Registration Links are securely generated web addresses that allow your customers to complete the authorisation transaction. Registration links can be sent via SMS or email.
>
> Following is the authorisation transaction flow for Razorpay registration link method:
>
> ![Recurring Payments Using Registration Link](https://razorpay.com/docs/build/browser/assets/images/recurring-payments-recurring_payments_registration_link.jpg)
>
> For customers to complete the authorisation transaction via a registration link, you should **Create a registration link and send it to your customer**. When the customer completes the authorisation payment, a `token` is generated.
>
> You can create a Registration Link using:
>
> * [APIs](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-authorization-transaction.md#1-2-1-create-a-registration-link)
>
> * [Dashboard](https://razorpay.com/docs/payments/recurring-payments/create.md#1-create-a-registration-link)
>
> > [!NOTE]
> >
> > **No Need to Create a Customer and Order Separately**
> >
> > If you use a registration link to create the authorization transaction, Razorpay automatically creates a customer and the order for you.
>
> #### Registration Link Statuses
>
> A registration link moves through the following states during its life cycle:
>
> | Status | Description | Webhook |
> | - | - | - |
> | Issued | A registration Link is created and sent to the customer. | NA |
> | Paid | Payment is made for the issued registration Link. Once the registration Link is paid, search for Token corresponding to the payment. | [invoice.paid](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#invoice-paid) |
> | Cancelled | The registration link has been canceled. In such cases, you need to create a registration link again. | NA |
> | Expired | The registration link has expired. You can set an expiry timestamp at the time of creation. | [invoice.expired](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#invoice-expired) |

### Authorisation Payment Statuses

Once the customer has made the Authorisation Payment, it moves through the following states as per the [payment flow](https://razorpay.com/docs/payments/payment-gateway/how-it-works.md):

| Status | Description | Webhook |
| - | - | - |
| Created | Payment is created when a customer enters and submits the payment information. | NA |
| Authorized | Payment is authorized when the customer’s payment details are successfully authenticated by the bank. | [payment.authorized](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#payment-authorized) |
| Captured | Indicates that the payment is verified by you. Once a payment is captured you can [retrieve the token](https://razorpay.com/docs/payments/recurring-payments/create.md#3-search-for-the-token). | [payment.captured](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#payment-captured) or [order.paid](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#order-paid) |
| Failed | Indicates that the payment has failed. If the payment has failed, you need to [create an authorisation transaction](https://razorpay.com/docs/api/payments/recurring-payments/cards/create-authorization-transaction.md) again. | [payment.failed](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#payment-failed) |

## 2. Fetch Mandate Registration Details

This is a process of fetching the token that contains the registration details of the customer and checking its status.

A token represents a mandate registration and is generated after the authorisation transaction is successfully captured. A token contains customer's payment details stored by Razorpay and is used to create a recurring payment.

> [!NOTE]
>
> **Handy Tips**
>
> For simplicity, tokens are considered to be mandates. Hence, the status of the token determines the status of the mandate registration.

You can search for the tokens using the following:

* [APIs](https://razorpay.com/docs/api/payments/recurring-payments/upi/tokens.md)
* [Dashboard](https://razorpay.com/docs/payments/recurring-payments/create.md#3-search-for-the-token)
* [Webhooks](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#check-token-status-using-webhooks)

### Token Statuses

As the authorisation transaction moves through its different states, the token that is generated also undergoes state changes. Following is the life cycle of a token:

![ Token life cycle](https://razorpay.com/docs/build/browser/assets/images/rec-pmnts-2_1_1_1.jpg)

| `token_status` | Description | Next Step |
| - | - | - |
| `initiated` | Indicates that the bank is processing the mandate registration. | Wait for the [token.confirmed](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#token-confirmed) webhook. |
| `confirmed` | Indicates that the bank has completed the mandate registration. | [Create recurring payment](https://razorpay.com/docs/payments/recurring-payments/create.md) |
| `rejected` | Indicates that the mandate registration has failed. | Create the authorisation transaction again. |
| `cancelled` | Indicates that the token has been cancelled. | Create the authorisation transaction again if you want to charge the customer. |
| `paused` | Indicates that the token has been paused by your customer. | The token is inactive. Your customer has paused the token. Ask them to resume the token to charge them. |

Know more about the turnaround time (TAT) for UPI from the [FAQs](https://razorpay.com/docs/payments/recurring-payments/upi/faqs.md).

## 3. Charge Customers

This is the process of charging customers the actual subsequent amount using the fetched token and customer details.

> [!WARNING]
>
> **Watch Out!**
>
> * It may take 24-36 hours for the subsequent payment to reflect on your Dashboard. This is because of the failure of pre-debit notification and/or any retries that we attempt for the payment.
>
> * **Do not** create subsequent payments on the last day of the cycle. This will cause the payment to fail.
>
> * Subsequent payments can be charged without the need of any intervention from the customer. However, subsequent payments need to be created manually by you.

Once a token goes to the confirmed state, you can start creating recurring payments for the customer as per your business requirements.

### Coupled and Decoupled Flows

Before every debit, the customer must receive a pre-debit notification. Razorpay supports two ways of handling this. The flow you use also decides who retries a failed debit.

| Flow | Who sends the pre-debit notification | What you do | Who retries a failed debit |
| - | - | - | - |
| Coupled | Razorpay sends it when you create the recurring payment. | Create the order without the `notification` object, then create the recurring payment. Razorpay sends the notification and debits the customer 25 hours after it is delivered. | Razorpay retries the debit automatically. |
| Decoupled | You trigger it with a separate request. | Create the order with the `notification` object to send the pre-debit notification first. Trigger the debit in a second request. Use `payment_after` to set when the debit happens. | You do. Razorpay does not retry, so retry the debit manually. |

Know more about the `notification` object in the [Create an Order to Charge the Customer](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-subsequent-payments.md#3-1-create-an-order-to-charge-the-customer) API.

> [!WARNING]
>
> **Watch Out!**
>
> * In the coupled flow, the payment can stay in the `created` state while Razorpay sends the pre-debit notification and retries the debit. Do not treat `created` as a final state. Wait for the `payment.captured` or `payment.failed` webhook.
> * If you move from the coupled flow to the decoupled flow, build the retry yourself. Otherwise, failed debits are not attempted again.
>
> You can test both flows in [test mode](https://razorpay.com/docs/payments/recurring-payments/upi/test-mode.md).

You can create subsequent payments using Dashboard or APIs.

> [tab] Using Dashboard
>
> To create subsequent payments using the Dashboard:
>
> 1. [**Search for the token and check its status**](https://razorpay.com/docs/payments/recurring-payments/create.md#3-search-for-the-token) \
>    After the authorisation transaction is complete, a token is generated. You can use the search feature on the Dashboard to find the required token and check its status.
>
> 2. [**Charge the token**](https://razorpay.com/docs/payments/recurring-payments/create.md#4-charge-the-token) \
>    After you have found the required confirmed token, you can create a subsequent payment by charging the token according to your business needs.
>
> > [!NOTE]
> >
> > **Order is Created Automatically**
> >
> > While creating a subsequent charge using the Dashboard, Razorpay automatically creates an order for you when you charge a token. There is no need to create an order separately.

> [tab] Using APIs
>
> ![](https://razorpay.com/docs/build/browser/assets/images/rec-pmnts-4_1.jpg)
>
> To create subsequent payments using APIs:
>
> 1. [**Create a new Order**](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-subsequent-payments.md#3-1-create-an-order-to-charge-the-customer) \
>    Like any other payment, each subsequent payment is tied to a unique order id. Associating a payment with an order id makes it easier to query Razorpay systems and handle multiple payment attempts and allows automatic capturing of payments.
> 2. [**Create a Payment**](https://razorpay.com/docs/api/payments/recurring-payments/upi/create-subsequent-payments.md#3-2-create-a-recurring-payment) \
>    Once the order is created, you can create a payment for it. \
>    After our system validates the payment along with `token_id`, a `razorpay_payment_id` is returned. In some cases, the payment entity returned is in the created state and may take 1 working day for confirmation.
