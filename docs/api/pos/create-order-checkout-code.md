> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an Order With Checkout Code

> Create a Razorpay POS order with a 6-digit checkout code that any POS device in the store can claim, for Wireless Claim integration.

Available in
🇮🇳 India

Use this endpoint to create an order for Wireless Claim integration. Pass your `store_id` and `"checkout": {"type": "in_person"}`. The response contains a 6-digit checkout code in `checkout.code`. The code is unique within the store.

On any Razorpay POS device in the store, the cashier opens **Pending Orders** for the store and selects the order, or taps **Enter code** and enters the checkout code. You do not call the [Initiate Checkout API](https://razorpay.com/docs/api/pos/initiate-checkout.md) or the [Close Checkout API](https://razorpay.com/docs/api/pos/close-checkout.md) in this mode. The code ends when it expires or when the order is paid.

> [!WARNING]
>
> **Watch Out!**
>
> If you leave out `store_id` or `checkout.type`, or pass `checkout.device_id`, the order is still created, but without a checkout code. The request is not rejected.

```bash Curl theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X POST https://api.razorpay.com/v1/orders \
-H "content-type: application/json" \
-d '{
  "amount": 50000,
  "currency": "INR",
  "receipt": "5688947544abc",
  "store_id": "store_RMABD75wTVjlTi",
  "checkout": {
    "type": "in_person"
  },
  "notes": {
    "key1": "value1",
    "key2": "value2"
  }
}'
```

```json Success theme={null}
{
  "id": "order_EKwxwAgItmmXdp",
  "entity": "order",
  "amount": 50000,
  "amount_paid": 0,
  "amount_due": 50000,
  "currency": "INR",
  "receipt": "5688947544abc",
  "status": "created",
  "store_id": "store_RMABD75wTVjlTi",
  "checkout": {
    "type": "in_person",
    "code": "847293"
  },
  "expiry_at": 1625653990,
  "attempts": 0,
  "notes": {
    "key1": "value1",
    "key2": "value2"
  },
  "created_at": 1625567590
}
```

## Request Parameters

**amount** `integer` *required*

Payment amount in the smallest currency sub-unit. For example, for ₹500.00, pass `50000`.

**currency** `string` *required*

ISO code of the currency. For example, `INR`.

**store\_id** `string` *required*

Unique identifier of the store, shared by the Razorpay Integrations team. The format is `store_` followed by letters and numbers. Any POS device in this store can claim the order.

**checkout** `object` *required*

Checkout details. Do not pass `checkout.device_id`.

**checkout**

**type** `string` *required*

Type of checkout. Pass `in_person`.

**expiry\_at** `integer`

Unix timestamp, in seconds, at which the checkout code expires. Must be in the future. There is no maximum. If you do not pass it, the code expires 24 hours after the order is created. To use this parameter, order expiry must be enabled on your account.

**receipt** `string`

Your reference number for this order. Maximum 40 characters.

**notes** `json object`

Key-value pairs to store additional information about the order. Maximum 15 key-value pairs.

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

**receipt** `string`

Your reference number for this order.

**status** `string`

Status of the order. Possible values:

* `created`: Order is created. No payment has been attempted yet.
* `attempted`: A payment was attempted on the order.
* `paid`: Payment is complete.

**store\_id** `string`

Unique identifier of the store you passed in the request.

**checkout** `object`

Checkout details.

**checkout**

**type** `string`

Type of checkout. Here, it is `in_person`.

**code** `string`

The 6-digit checkout code, unique within the store. The cashier can enter it on a POS device to open the checkout.

**expiry\_at** `integer`

Unix timestamp, in seconds, at which the checkout code expires.

**attempts** `integer`

Number of payment attempts made on the order.

**notes** `json object`

Key-value pairs you passed in the request.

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

> [accordion] Expiry time in the past or not enabled.
>
> The request is rejected when `expiry_at` is in the past, or when order expiry is not enabled on your account.
>
> **Solution:** Pass a future Unix timestamp in seconds, or leave out `expiry_at` to use the 24-hour default.
