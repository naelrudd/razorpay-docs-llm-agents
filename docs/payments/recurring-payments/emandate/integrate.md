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

# Integrate Recurring Payments Using Emandate

> Know how to integrate Recurring Payments using Emandate as a payment method.

Available in
🇮🇳 India

The Recurring Payment integration for Emandate payment method involves the following steps:

1. [Emandate Registration](#1-emandate-registration)
2. [Fetch Emandate Registration Details](#2-fetch-token-and-verify-states)
3. [Charge Customers](#3-charge-customers)

## Prerequisites

* Emandate is enabled by default. If it is not active on your account, contact [Razorpay Support](https://razorpay.com/support/).
* Use the [Fetch Methods API](https://razorpay.com/docs/api/payments/recurring-payments/custom/emandate/create-authorization-transaction.md#1-1-1-fetch-payment-methods) to verify supported payment methods.
* Ensure the required banks from the [List of Supported Banks](https://razorpay.com/docs/payments/recurring-payments/emandate/supported-banks.md) are enabled for your account.

## 1. Emandate Registration

Emandate registration is a process of creating a payment checkout form for customers to make **Authorisation Transaction** and register their Emandate. A token will be generated once a customer makes this transaction.

Using this authorisation transaction, we can authenticate the customer's Emandate and ensure that we can charge them recurring payments.

### 1.1 Create Authentication Transaction

The authorisation transaction can be created using:

> [accordion] Razorpay Standard Checkout
>
> Following is the authorisation transaction flow for Razorpay Standard Checkout method.
>
> ![transaction flow](https://razorpay.com/docs/build/browser/assets/images/recurring-payments-authorization_transaction_standard_checkout.jpg)
>
> To create checkout form for customers to complete authorisation transaction using the Razorpay Standard Checkout method:
>
> > [!WARNING]
> >
> > **Watch Out!**
> >
> > The authorisation transaction using Standard Checkout can be created only using Razorpay APIs.
>
> 1. [**Create a customer**](https://razorpay.com/docs/api/payments/recurring-payments/emandate/create-authorization-transaction.md#1-1-1-create-a-customer) \
>    This returns a `customer_id`.
>
> 2. [**Create an order**](https://razorpay.com/docs/api/payments/recurring-payments/emandate/create-authorization-transaction.md#1-1-2-create-an-order) \
>    This returns an `order_id`. The order must be created for:
>
> 3. [**Create authorisation transaction**](https://razorpay.com/docs/api/payments/recurring-payments/emandate/create-authorization-transaction.md#1-1-3-create-an-authorisation-payment) \
>    Pass the `customer_id`, `order_id` and a few additional parameters in your checkout to create the authorisation payment. The customer completes the authorisation payment, which generates a `token`.
>
> > [accordion] Video Tutorial
> >
> > Watch the below video to learn how to integrate recurring payments via the Standard Checkout method.
> >
> > [https://www.youtube.com/embed/66tHtGcJjfo](https://www.youtube.com/embed/66tHtGcJjfo)

> [accordion] Registration Link
>
> Registration Links are securely generated web addresses that allow your customers to complete the authorisation transaction. Registration links can be sent via SMS or email.
>
> Following is the authorisation transaction flow for Razorpay registration link method:
>
> ![Recurring Payments Using Registration Link](https://razorpay.com/docs/build/browser/assets/images/recurring-payments-recurring_payments_registration_link.jpg)
>
> For customers to complete the authorisation transaction via a registration link, you should **create a registration link and send it to your customer**
>
> You can create a Registration Link using:
>
> * [APIs](https://razorpay.com/docs/api/payments/recurring-payments/emandate/create-authorization-transaction.md#1-2-1-create-a-registration-link)
> * [Dashboard](https://razorpay.com/docs/payments/recurring-payments/create.md#1-create-a-registration-link)
>
> The customer completes the authorisation payment, which generates a `token`.
>
> > [!NOTE]
> >
> > **No Need to Create a Customer and Order Separately**
> >
> > If you use a registration link to create the authorisation transaction, Razorpay automatically creates a customer and the order for you.
>
> > [accordion] Video Tutorials
> >
> > > [tab] Using Dashboard
> > >
> > > Watch the below video to learn how to integrate recurring payments via the registration link method using Dashboard.
> > >
> > > [https://www.youtube.com/embed/fgYra3f0C74](https://www.youtube.com/embed/fgYra3f0C74)
> >
> > > [tab] Using APIs
> > >
> > > Watch the below video to learn how to integrate recurring payments via the registration link method using APIs.
> > >
> > > [https://www.youtube.com/embed/tQj5F3cotxs](https://www.youtube.com/embed/tQj5F3cotxs)
>
> > [accordion] Registration Link Statuses
> >
> > A registration link moves through the following states during its life cycle:
> >
> > | Status | Description | Webhook |
> > | - | - | - |
> > | Issued | A registration Link is created and sent to the customer. | NA |
> > | Paid | Payment is made for the issued registration Link. Once the registration Link is paid, search for Token corresponding to the payment. | [invoice.paid](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#invoice-paid) |
> > | Cancelled | The registration link has been canceled. In such cases, you need to create a registration link again. | NA |
> > | Expired | The registration link has expired. You can set an expiry timestamp at the time of creation. | [invoice.expired](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#invoice-expired) |

### 1.2 Complete Authentication

When setting up an Emandate, customers can authenticate the registration using one of three methods depending on their preferences.

* **Aadhaar-based authentication** (recommended): Provides real-time registration and instant confirmation.
* **Netbanking authentication**: Redirects customers to their bank's internet banking portal for credential-based verification.
* **Debit card authentication**: Allows customers to verify using their card details and OTP.

Given below are the detailed steps for each authentication method:

> [accordion] Aadhaar (Recommended Auth Type)
>
> > [!NOTE]
> >
> > **Handy Tips**
> >
> > Razorpay's real-time Aadhaar Emandate registration solution eliminates the traditional 2-4 day manual approval process, delivering instant registration confirmation in minutes.
> >
> > By streamlining the authentication flow, Razorpay reduces failed first debits and customer drop-off, providing immediate status visibility to both businesses and customers.
>
> Given below is the authentication process via Aadhaar:
>
> 1. The customer visits the registration link shared by you. This opens the invoice and displays the checkout. They enter their phone number and email and click **Authenticate**.
>
>    ![customer enters phone and email on checkout](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-1.jpg)
>
> 2. They select the **Pay via Netbanking - Bank Account** payment method and proceed.
>
>    ![customer selects payment method](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-2.jpg)
>
> 3. They select their preferred bank and the authentication mechanism. In this case, it is Aadhaar.
>
>    ![customer selects bank and auth type](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-3.jpg)
>
> 4. They enter their bank details such as account number, account type, IFSC and account holder name.
>
>    ![customer enters bank details](https://mintcdn.com/razorpay-881012b3/FLWz-Qkxc8Ysl1GQ/static/docs-home/assets/emandate-netbanking-checkout-4.jpg?fit=max\&auto=format\&n=FLWz-Qkxc8Ysl1GQ\&q=85\&s=c71d278944ac8887f85f61ace6555177)
>
> 5. The mandate summary page opens where customer then reviews the details and clicks **Proceed**.
>
>    ![customer reviews details](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-5.jpg)
>
> 6. The bank's mandate registration form opens. Customer confirms the details and submits the mandate registration request.
>
>    ![customer reviews details](https://razorpay.com/docs/build/browser/assets/images/aadhaar-mandate-checkout.jpg)
>
> 7. The customer reads the Aadhaar disclaimer and agrees to provide their Aadhaar details for authentication.
>
>    ![customer reviews disclaimer](https://razorpay.com/docs/build/browser/assets/images/aadhaar-mandate-checkout-2.jpg)
>
> 8. The customer submits their Aadhaar details.
>
>    ![customer enters aadhaar details](https://razorpay.com/docs/build/browser/assets/images/aadhaar-mandate-checkout-3.jpg)
>
> 9. The customer enters the OTP to complete 2FA.
>
>    ![customer enters OTP](https://razorpay.com/docs/build/browser/assets/images/aadhaar-mandate-checkout-4.jpg)
>
> > [!NOTE]
> >
> > **Handy Tips**
> >
> > For mandate amounts above ₹50,000 (effective July 1, 2026), the customer must complete a second OTP verification as part of Aadhaar authentication.
>
> 10. The customer is redirected to the NPCI mandate acceptance page.
>
>     ![mandate acceptance](https://razorpay.com/docs/build/browser/assets/images/aadhaar-mandate-checkout-5.jpg)
> 11. They are then automatically redirected to the Razorpay mandate success page, where they must click **Proceed**.
>
>     ![razorpay mandate summary page](https://razorpay.com/docs/build/browser/assets/images/aadhaar-mandate-checkout-6.jpg)
> 12. The customer is redirected to the invoice checkout page which shows the final status. This completes the netbanking authentication process.
>
>     ![mandate confirmation via aadhaar auth](https://razorpay.com/docs/build/browser/assets/images/aadhaar-mandate-checkout-7.jpg)

> [accordion] Netbanking
>
> Given below is the authentication process via netbanking:
>
> 1. The customer visits the registration link shared by you. This opens the invoice and displays the checkout. They enter their phone number and email and click **Authenticate**.
>
>    ![customer enters phone and email on checkout](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-1.jpg)
> 2. They select the **Pay via Netbanking - Bank Account** payment method and proceed.
>
>    ![customer selects payment method](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-2.jpg)
> 3. They select their preferred bank and the authentication mechanism. In this case, it is Netbanking.
>
>    ![customer selects bank and auth type](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-3.jpg)
> 4. They enter their bank details such as account number, account type, IFSC and account holder name.
>
>    ![customer enters bank details](https://mintcdn.com/razorpay-881012b3/FLWz-Qkxc8Ysl1GQ/static/docs-home/assets/emandate-netbanking-checkout-4.jpg?fit=max\&auto=format\&n=FLWz-Qkxc8Ysl1GQ\&q=85\&s=c71d278944ac8887f85f61ace6555177)
> 5. The mandate summary page opens where customer then reviews the details and clicks **Proceed**.
>
>    ![customer reviews details](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-5.jpg)
> 6. The bank's mandate registration form opens. Customer confirms the details and submits the mandate registration request.
>
>    ![emandate registration form submission](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-6.jpg)
> 7. The bank's netbanking login page opens. Here, customer enters their login credentials and completes OTP verification process.
>
>    ![netbanking login](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-7.jpg)
> 8. The customer is redirected to the NPCI mandate acceptance page. They are then automatically redirected to the Razorpay mandate success page, where they must click **Proceed**.
>
>    ![mandate acceptance](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-8.jpg)
> 9. The customer is redirected to the invoice checkout page which shows the final status. This completes the netbanking authentication process.
>
> ![mandate confirmation via netbanking](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-9.jpg)

> [accordion] Debit Card
>
> Given below is the authentication process via debit card:
>
> 1. The customer visits the registration link shared by you. This opens the invoice and displays the checkout. They enter their phone number and email and click **Authenticate**.
>
>    ![customer enters phone and email on checkout](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-1.jpg)
> 2. They select the **Pay via Netbanking - Bank Account** payment method and proceed.
>
>    ![customer selects payment method](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-2.jpg)
> 3. They select their preferred bank and the authentication mechanism. In this case, it is debit card.
>
>    ![customer selects bank and auth type](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-3.jpg)
> 4. They enter their bank details such as account number, account type, IFSC and account holder name.
>
>    ![customer enters bank details](https://mintcdn.com/razorpay-881012b3/FLWz-Qkxc8Ysl1GQ/static/docs-home/assets/emandate-netbanking-checkout-4.jpg?fit=max\&auto=format\&n=FLWz-Qkxc8Ysl1GQ\&q=85\&s=c71d278944ac8887f85f61ace6555177)
> 5. The mandate summary page opens where customer then reviews the details and clicks **Proceed**.
>
>    ![customer reviews details](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-5.jpg)
> 6. The bank's mandate registration form opens. The customer enters the debit card details and submits the mandate registration request.
>
>    ![emandate registration form submission](https://razorpay.com/docs/build/browser/assets/images/emandate-debit-card-reg-form.jpg)
> 7. They complete the OTP verification process.
>
>    ![emandate OTP verification](https://razorpay.com/docs/build/browser/assets/images/emandate-debit-card-otp.jpg)
> 8. The customer is redirected to the NPCI mandate acceptance page. They are then automatically redirected to the Razorpay mandate success page, where they must click **Proceed**.
>
>    ![mandate acceptance](https://razorpay.com/docs/build/browser/assets/images/emandate-debit-card-mandate.jpg)
> 9. The customer is redirected to the invoice checkout page which shows the final status. This completes the netbanking authentication process.
>
> ![mandate confirmation via netbanking](https://razorpay.com/docs/build/browser/assets/images/emandate-netbanking-checkout-9.jpg)

### Authorisation Payment Statuses

Once the customer has made the Authorisation Payment, it moves through the following states as per the [payment flow](https://razorpay.com/docs/payments/payment-gateway/how-it-works.md):

| Status | Description | Webhook |
| - | - | - |
| Created | Payment is created when a customer enters and submits the payment information. | NA |
| Authorized | Payment is authorized when the customer’s payment details are successfully authenticated by the bank. | [payment.authorized](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#payment-authorized) |
| Captured | Indicates that the payment is verified by you. Once a payment is captured you can [retrieve the token](https://razorpay.com/docs/payments/recurring-payments/create.md#3-search-for-the-token). | [payment.captured](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#payment-captured) or [order.paid](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#order-paid) |
| Failed | Indicates that the payment has failed. If the payment has failed, you need to [create an authorisation transaction](https://razorpay.com/docs/api/payments/recurring-payments/cards/create-authorization-transaction.md) again. | [payment.failed](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#payment-failed) |

## 2. Fetch Token and Verify States

This is a process of fetching the token that contains the registration details of the customer and checking its status.

A token represents a mandate registration and is generated after the authorisation transaction is successfully captured. A token contains customer's payment details stored by Razorpay and is used to create a recurring payment.

> [!NOTE]
>
> **Handy Tips**
>
> For simplicity, tokens are considered to be mandates. Hence, the status of the token determines the status of the mandate registration.

You can search for the tokens using the following:

* [APIs](https://razorpay.com/docs/api/payments/recurring-payments/emandate/tokens.md)
* [Dashboard](https://razorpay.com/docs/payments/recurring-payments/create.md#3-search-for-the-token)
* [Webhooks](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#check-token-status-using-webhooks)

> [accordion] Token Statuses
>
> As the authorisation transaction moves through its different states, the token that is generated also undergoes state changes. Following is the life cycle of a token:
>
> ![ Token life cycle](https://razorpay.com/docs/build/browser/assets/images/rec-pmnts-2_1_1_1.jpg)
>
> | `token_status` | Description | Next Step |
> | - | - | - |
> | `initiated` | Indicates that the bank is processing the mandate registration. | Wait for the [token.confirmed](https://razorpay.com/docs/api/payments/recurring-payments/webhooks.md#token-confirmed) webhook. |
> | `confirmed` | Indicates that the bank has completed the mandate registration. | [Create recurring payment](https://razorpay.com/docs/payments/recurring-payments/create.md) |
> | `rejected` | Indicates that the mandate registration has failed. | Create the authorisation transaction again. |
> | `cancelled` | Indicates that the token has been cancelled. | Create the authorisation transaction again if you want to charge the customer. |
> | `paused` | Indicates that the token has been paused by your customer. | The token is inactive. Your customer has paused the token. Ask them to resume the token to charge them. |

Know more about the turnaround time (TAT) for Emandate from the [FAQs](https://razorpay.com/docs/payments/recurring-payments/emandate/faqs.md#what-is-the-timeline-for-emandate-token-registration-confirmation).

## 3. Charge Customers

This is the process of charging customers the actual subsequent amount using the fetched token and customer details.

> [!NOTE]
>
> **Handy Tips**
>
> Subsequent payments can be charged without the need of any intervention from the customer. However, subsequent payments need to be created manually by you.

Once a token goes to the confirmed state, you can start creating recurring payments for the customer as per your business requirements.

> [!NOTE]
>
> **Handy Tips**
>
> If you want to collect the first payment immediately, you can [charge customers during registration](https://razorpay.com/docs/payments/recurring-payments/emandate/charge-customer-during-registration.md) itself, combining authorisation and the first debit into a single step.

You can create subsequent payments using:

> [accordion] Using the Dashboard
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

> [accordion] Using APIs
>
> ![](https://razorpay.com/docs/build/browser/assets/images/rec-pmnts-4_1.jpg)
>
> To create subsequent payments using APIs:
>
> 1. [**Create a new Order**](https://razorpay.com/docs/api/payments/recurring-payments/emandate/create-subsequent-payments.md#3-1-create-an-order-to-charge-the-customer) \
>    Like any other payment, each subsequent payment is tied to a unique order id. Associating a payment with an order id makes it easier to query Razorpay systems and handle multiple payment attempts and allows automatic capturing of payments.
> 2. [**Create a Payment**](https://razorpay.com/docs/api/payments/recurring-payments/emandate/create-subsequent-payments.md#3-2-create-a-recurring-payment) \
>    Once the order is created, you can create a payment for it. \
>    After our system validates the payment along with `token_id`, a `razorpay_payment_id` is returned. In some cases, the payment entity returned is in the created state and may take 1 working day for confirmation.

### Related Information

* [Supported Banks and Apps](https://razorpay.com/docs/payments/recurring-payments/emandate/supported-banks.md)
* [APIs](https://razorpay.com/docs/payments/recurring-payments/emandate/apis.md)
* [Errors](https://razorpay.com/docs/payments/recurring-payments/errors.md)
