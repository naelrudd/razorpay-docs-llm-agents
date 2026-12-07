> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch an Order With Payments

> Fetch a Razorpay POS order with its payments, card and store details to track the payment status on the POS device.

Available in
🇮🇳 India

Use this endpoint to poll the status of an order after the checkout opens on the POS device. Use the `expand[]` query parameter to get the payment, card and store details in the same response.

Poll every 10 seconds once the payment starts. There is no timeout. Stop polling when the order `status` is `paid`, or when a payment in `payments.items` is `authorized` (card) or `captured` (UPI).

| Result | Payment `status` | Order `status` |
| - | - | - |
| Card payment successful | `authorized` | `attempted` |
| UPI payment successful | `captured` | `paid` |
| Payment failed | `failed` | `attempted` |

While the customer is still paying, the order stays `created`. Keep polling.

> [!WARNING]
>
> **Watch Out!**
>
> A `failed` payment is not final while the checkout is still open on the device. The customer can retry, and a later payment can succeed. Keep polling.
>
> * **Wired and Wireless Push**: Treat the bill as unpaid only after you [close the checkout](https://razorpay.com/docs/api/pos/close-checkout.md) and a final fetch shows no `authorized` or `captured` payment.
> * **Wireless Claim**: There is no Close Checkout. Treat the bill as unpaid only after the checkout code expires (`expiry_at`, 24 hours by default) and a final fetch shows no `authorized` or `captured` payment.

You do not need to capture card payments. Batch clearing captures them automatically and the order moves to `paid`.

> [!NOTE]
>
> **Handy Tips**
>
> Instead of polling, you can subscribe to the [`payment.authorized` (card) and `payment.captured` (UPI) webhooks](https://razorpay.com/docs/webhooks/payments). They include `store_id` and `store` on the payment. [Validate the webhook signature](https://razorpay.com/docs/webhooks/validate-test.md) in the `X-Razorpay-Signature` header before you act on the event.

```bash Curl - Wireless theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X GET 'https://api.razorpay.com/v1/orders/order_EpMTIJM0rhOj3H?expand[]=payments&expand[]=payments.card&expand[]=payments.store'
```

```bash Curl - Wired theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X GET 'http://localhost:8080/v1/orders/order_EpMTIJM0rhOj3H?expand[]=payments&expand[]=payments.card&expand[]=payments.store'
```

```json Success theme={null}
{
  "id": "order_EpMTIJM0rhOj3H",
  "entity": "order",
  "amount": 10000,
  "amount_paid": 0,
  "amount_due": 10000,
  "currency": "INR",
  "receipt": null,
  "payments": {
    "entity": "collection",
    "count": 1,
    "items": [
      {
        "id": "pay_EpMq4YcK0z5UYk",
        "entity": "payment",
        "amount": 10000,
        "currency": "INR",
        "status": "authorized",
        "store_id": "store_EpMTIJM0rhOj99",
        "store": {
          "entity": "store",
          "id": "store_EpMTIJM0rhOj99",
          "name": "Acme Corp - Bandra",
          "created_at": 1567674797,
          "address": {
            "entity": "address",
            "line1": "Infiniti Mall, Link Road",
            "line2": "Bandra West",
            "city": "Mumbai",
            "state": "Maharashtra",
            "country": "India",
            "pincode": "400053"
          }
        },
        "order_id": "order_EpMTIJM0rhOj3H",
        "invoice_id": null,
        "international": false,
        "method": "card",
        "amount_refunded": 0,
        "refund_status": null,
        "captured": false,
        "description": null,
        "card_id": "card_MjehkeMkNIzhOb",
        "card": {
          "id": "card_MjehkeMkNIzhOb",
          "entity": "card",
          "name": "",
          "last4": "0153",
          "network": "Visa",
          "type": "debit",
          "issuer": "hdfc",
          "international": false,
          "emi": false,
          "sub_type": "consumer",
          "token_iin": null
        },
        "bank": null,
        "wallet": null,
        "vpa": null,
        "email": "gaurav.kumar@example.com",
        "contact": "+919000090000",
        "notes": [],
        "fee": null,
        "tax": null,
        "error_code": null,
        "error_description": null,
        "error_source": null,
        "error_step": null,
        "error_reason": null,
        "device_id": "KwUpCY5GftjNrr",
        "acquirer_data": {
          "auth_code": "489290",
          "rrn": "322206890934",
          "gateway_terminal_id": "99995781",
          "gateway_merchant_id": "SBI787878787888",
          "gateway_settlement_batch_number": "2331",
          "bank_code": "hdfc"
        },
        "created_at": 1589269390
      }
    ]
  },
  "offer_id": null,
  "status": "attempted",
  "attempts": 1,
  "notes": [],
  "created_at": 1589268096
}
```

## Path Parameters

**id** `string` *required*

Unique identifier of the order.

## Query Parameters

**expand\[]** `array`

Details to include in the response. Possible values:

* `payments`: Payment details.
* `payments.card`: Card details of each payment.
* `payments.store`: Store details of each payment.

## Response Parameters

**id** `string`

Unique identifier of the order.

**entity** `string`

Name of the entity. Here, it is `order`.

**amount** `integer`

Order amount in the smallest currency sub-unit.

**amount\_paid** `integer`

Amount paid against the order.

**amount\_due** `integer`

Amount pending against the order.

**currency** `string`

ISO code of the currency.

**status** `string`

Status of the order. Possible values:

* `created`: Order is created. No payment has been attempted yet.
* `attempted`: A payment was attempted on the order. A successful card payment stays `attempted` until batch clearing captures it.
* `paid`: Payment is complete.

**attempts** `integer`

Number of payment attempts made on the order.

**payments** `object`

Payments made against the order. Returned when you pass `expand[]=payments`.

**payments.items\[]**

**id** `string`

Unique identifier of the payment.

**status** `string`

Status of the payment. Possible values:

* `authorized`: Card payment is authorised.
* `captured`: Payment is captured.
* `failed`: Payment failed.

**method** `string`

Payment method used. For example, `card` or `upi`.

**store\_id** `string`

Unique identifier of the store where the payment was made.

**store** `object`

Store name and address. Returned when you pass `expand[]=payments.store`.

**card** `object`

Card details such as `last4`, `network`, `type` and `issuer`. Returned when you pass `expand[]=payments.card`.

**device\_id** `string`

Unique identifier of the POS device on which the payment was made.

**acquirer\_data** `object`

Reference numbers from the acquiring bank, such as `auth_code` and `rrn`. `gateway_terminal_id`, `gateway_merchant_id`, `gateway_settlement_batch_number` and `bank_code` are returned only for in-person payments, and only when they are enabled for your account.

**error\_code** `string`

Error code if the payment failed.

**error\_description** `string`

Description of the error if the payment failed.

**created\_at** `integer`

Unix timestamp at which the payment was created.

**notes** `json object`

Key-value pairs passed when the order was created.

**created\_at** `integer`

Unix timestamp at which the order was created.

## Errors

> [accordion] The id provided does not exist.
>
> **Error Code:** `BAD_REQUEST_ERROR`
>
> The order ID does not exist or does not belong to your account.
>
> **Solution:** Check the order ID.

> [accordion] Authentication failed.
>
> **Error Code:** `AUTHENTICATION_ERROR`
>
> The API keys passed in the request are not valid.
>
> **Solution:** Check that you use the correct key ID and key secret.
