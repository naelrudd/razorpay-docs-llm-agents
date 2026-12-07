> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an Order

> Create an order for a Razorpay POS payment with the POS Unified APIs, for Wired and Wireless Push integration.

Available in
🇮🇳 India

Use this endpoint to create an order for Wired and Wireless Push integration. Pass the `id` from the response as `order_id` when you [initiate the checkout](https://razorpay.com/docs/api/pos/initiate-checkout.md).

For Wireless Claim integration, [create an order with a checkout code](https://razorpay.com/docs/api/pos/create-order-checkout-code.md) instead.

```bash Curl - Wireless theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X POST https://api.razorpay.com/v1/orders \
-H "content-type: application/json" \
-d '{
  "amount": 50000,
  "currency": "INR",
  "receipt": "5688947544abc",
  "notes": {
    "key1": "value1",
    "key2": "value2"
  }
}'
```

```bash Curl - Wired theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X POST http://localhost:8080/v1/orders \
-H "content-type: application/json" \
-d '{
  "amount": 50000,
  "currency": "INR",
  "receipt": "5688947544abc",
  "notes": {
    "key1": "value1",
    "key2": "value2"
  }
}'
```

```json Success theme={null}
{
  "amount": 50000,
  "amount_due": 50000,
  "amount_paid": 0,
  "attempts": 0,
  "created_at": 1782810302,
  "currency": "INR",
  "entity": "order",
  "id": "order_T7mqMCpYK0GPgm",
  "notes": {
    "key1": "value1",
    "key2": "value2"
  },
  "offer_id": null,
  "receipt": "5688947544abc",
  "status": "created"
}
```

```json Failure theme={null}
{
  "error": {
    "code": "BAD_REQUEST_ERROR",
    "description": "The amount must be at least INR 1.00",
    "source": "business",
    "step": "payment_initiation",
    "reason": "input_validation_failed",
    "metadata": {},
    "field": "amount"
  }
}
```

## Request Parameters

**amount** `integer` *required*

Payment amount in the smallest currency sub-unit. For example, for ₹500.00, pass `50000`.

**currency** `string` *required*

ISO code of the currency. For example, `INR`.

**receipt** `string`

Your reference number for this order. Maximum 40 characters.

**notes** `json object`

Key-value pairs to store additional information about the order. Maximum 15 key-value pairs.

## Response Parameters

**id** `string`

Unique identifier of the order. Pass this as `order_id` in the [Initiate Checkout API](https://razorpay.com/docs/api/pos/initiate-checkout.md).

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

**receipt** `string`

Your reference number for this order.

**status** `string`

Status of the order. Possible values:

* `created`: Order is created. No payment has been attempted yet.
* `attempted`: A payment was attempted on the order.
* `paid`: Payment is complete.

**attempts** `integer`

Number of payment attempts made on the order.

**notes** `json object`

Key-value pairs you passed in the request.

**offer\_id** `string`

Unique identifier of the offer applied to the order, if any.

**created\_at** `integer`

Unix timestamp at which the order was created.

## Errors

> [accordion] Authentication failed.
>
> **Error Code:** `AUTHENTICATION_ERROR`
>
> The API keys passed in the request are not valid.
>
> **Solution:** Check that you use the correct key ID and key secret, with no spaces before or after them.

> [accordion] The amount must be at least INR 1.00.
>
> **Error Code:** `BAD_REQUEST_ERROR`
>
> The amount is less than the minimum amount.
>
> **Solution:** Pass an amount of `100` (₹1.00) or more.

> [accordion] The field name is required.
>
> **Error Code:** `BAD_REQUEST_ERROR`
>
> A mandatory field is missing.
>
> **Solution:** Check that the request has all mandatory fields.
