> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Test the Integration

> Test your Razorpay POS billing system integration with test API keys, card and UPI payments and amounts that return specific errors.

Available in
🇮🇳 India

Test your integration with test API keys before you go live.

## Set Up Test Mode

1. To enable test mode on your device, email [pos-support@razorpay.com](mailto:pos-support@razorpay.com) and ask for the POS Integrations team. You test on the same device that you use in production.
2. Use your test API keys, in the format `rzp_test_xxxxxxxxxxxxxx`.

## Import the Postman Collection

The POS Postman collection has requests for Wired, Wireless Push, Wireless Claim and Troubleshooting. To get the collection, email [pos-support@razorpay.com](mailto:pos-support@razorpay.com) and ask for the POS Integrations team. Then import it in Postman and set `key_id` and `key_secret` as secret-type variables in a Postman environment. Do not save API keys in collection variables.

## Run Health Checks

For Wired integration, check the POS Gateway before you test payments:

| Check | Endpoint | Expected result |
| - | - | - |
| Gateway is running | [`GET /health`](https://razorpay.com/docs/api/pos/gateway-health) | `{"status": "ok"}` |
| Device is connected | [`GET /v1/pos/terminals`](https://razorpay.com/docs/pos/billing-integration/troubleshoot#check-the-connected-device) | `state` is `COMMAND`. |

## Test Payments

> [tab] Card
>
> **Requirements**
>
> * In test mode, use a Visa or Mastercard card. RuPay cards fail in test mode but work in production.
> * Use an amount of ₹1.00 or more.
>
> **Steps**
>
> 1. [Create an order](https://razorpay.com/docs/api/pos/create-order.md) for the test amount.
> 2. [Initiate the checkout](https://razorpay.com/docs/api/pos/initiate-checkout.md) with `prefill.method` as `card`.
> 3. Insert or tap the card on the device.
> 4. Check that the device shows a successful payment.
> 5. [Fetch the order](https://razorpay.com/docs/api/pos/fetch-order.md) and check that the payment `status` is `authorized`.

> [tab] UPI
>
> **Requirements**
>
> * Use an amount of more than ₹300. UPI payments below ₹300 fail in test mode.
> * Use a valid UPI ID.
>
> **Steps**
>
> 1. [Create an order](https://razorpay.com/docs/api/pos/create-order.md) for more than ₹300.
> 2. [Initiate the checkout](https://razorpay.com/docs/api/pos/initiate-checkout.md) with `prefill.method` as `upi`.
> 3. Complete the UPI payment on the device.
> 4. Check that the device shows a successful payment.
> 5. [Fetch the order](https://razorpay.com/docs/api/pos/fetch-order.md) and check that the payment `status` is `captured`.

## Test Error Scenarios

Create an order for one of these amounts to get the matching error response. Pass the amount in paise. For example, for ₹408, pass `40800`.

| Amount (₹) | Error response |
| - | - |
| 408 | The payment gateway takes 3 minutes to respond. |
| 410 | Timeout |
| 501 | Call Issuer |
| 502 | Call Referral |
| 504 | Pick up |
| 505 | Do not Honor |
| 508 | Honor with ID |
| 512 | Invalid Transaction |
| 513 | Invalid Amount |
| 514 | Invalid Card Number |
| 515 | No Such Issuer |
| 519 | Try after 1 min |
| 522 | Susp Malfunction |
| 523 | Trans Fee Error |
| 526 | Duplicate Record |
| 531 | Declined |
| 533 | Expired Card |
| 534 | Suspected Card |
| 535 | Contact Acquirer |
| 536 | Restricted Card |
| 539 | No Credit Account |
| 542 | Timeout |
| 556 | No Card Record |
| 561 | Above Amount Limit |
| 585 | Batch Not Found |
| 590 | Cutoff in Process |
| 591 | Host Unavailable |
| 592 | Routing Problem |
| 596 | Err - Invalid Message |

Also test what happens when the network drops during a payment. Check that your billing system fetches the order before it retries.

## FAQs

> [accordion] 1. How do I know the device received the API request?
>
> The device shows the payment amount and the payment method screen. If it does not, [fetch the order](https://razorpay.com/docs/api/pos/fetch-order.md) and [close the checkout](https://razorpay.com/docs/api/pos/close-checkout.md) before you retry.

> [accordion] 2. Can I send multiple payment requests to a device at the same time?
>
> No. A device handles one checkout at a time. Complete or [close the current checkout](https://razorpay.com/docs/api/pos/close-checkout.md) before you send the next request, or queue requests in your billing system.

## Next Steps

If something does not work, [troubleshoot the integration](https://razorpay.com/docs/pos/billing-integration/troubleshoot.md).
