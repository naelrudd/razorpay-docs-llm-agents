> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Close Checkout

> Close an open checkout on a Razorpay POS device with the Device Activity API, for example to change the amount or payment method.

Available in
🇮🇳 India

Use this endpoint to close the latest open checkout on the POS device. You do not pass an `order_id`. Close the checkout when:

| Scenario | What to do |
| - | - |
| The customer wants to pay with a different payment method. | Close the checkout, [create a new order](https://razorpay.com/docs/api/pos/create-order.md) and [initiate the checkout](https://razorpay.com/docs/api/pos/initiate-checkout.md) again. |
| The amount must change. | Close the checkout, create a new order with the new amount and initiate the checkout again. |
| The customer cannot complete the payment, the payment timed out or the customer cancelled. | Close the checkout, then [fetch the order](https://razorpay.com/docs/api/pos/fetch-order.md) once more. If no payment is `authorized` or `captured`, treat the bill as unpaid. |

Log the error and inform the customer before you start any of these recovery flows.

Close Checkout does not apply to Wireless Claim integration. A checkout code ends when it expires or when the order is paid.

This API uses the key ID only for authentication: `Authorization: Basic base64(key_id:)`, that is, the key ID followed by a colon and an empty password. In cURL, pass `-u [YOUR_KEY_ID]:`. Do not send the key secret.

```bash Curl - Wireless Push theme={null}
curl -X POST https://api.razorpay.com/v1/devices/activity \
-u [YOUR_KEY_ID]: \
-H "content-type: application/json" \
-d '{
  "device_id": "KwUpCY5GftjNrr",
  "action": "close_checkout"
}'
```

```bash Curl - Wired theme={null}
curl -X POST http://localhost:8080/v1/devices/activity \
-u [YOUR_KEY_ID]: \
-H "content-type: application/json" \
-d '{
  "action": "close_checkout",
  "device_id": "KwUpCY5GftjNrr"
}'
```

```json Wireless Push theme={null}
{
  "id": "pda_ExampleId5678",
  "entity": "device.activity",
  "action": "close_checkout",
  "status": "processing"
}
```

```json Wired theme={null}
{
  "id": "pda_ExampleId5678",
  "entity": "device.activity",
  "device_id": "KwUpCY5GftjNrr",
  "action": "close_checkout",
  "close_checkout": {
    "order_id": "order_EKwxwAgItmmXdp",
    "amount": 50000,
    "currency": "INR"
  },
  "status": "processing",
  "created_at": 1620807600
}
```

## Request Parameters

**device\_id** `string`

Unique identifier of the POS device on which the checkout is open, shared by the Razorpay Integrations team.

* Wireless Push: Mandatory.
* Wired: Optional. Do not pass `store_id`.

**action** `string` *required*

Action to perform on the device. Pass `close_checkout`.

## Response Parameters

The response is a [device activity entity](https://razorpay.com/docs/api/pos/device-activity-entity.md).

**id** `string`

Unique identifier of the device activity.

**entity** `string`

Name of the entity. Here, it is `device.activity`.

**device\_id** `string`

Unique identifier of the POS device. Wired only.

**action** `string`

Action performed on the device. Here, it is `close_checkout`.

**close\_checkout** `object`

Details of the checkout that was closed. Wired only.

**close\_checkout**

**order\_id** `string`

Unique identifier of the order whose checkout was closed.

**amount** `integer`

Amount of the closed checkout in the smallest currency sub-unit.

**currency** `string`

ISO code of the currency.

**status** `string`

Status of the device activity. For example, `processing`.

**created\_at** `integer`

Unix timestamp at which the device activity was created. Wired only.
