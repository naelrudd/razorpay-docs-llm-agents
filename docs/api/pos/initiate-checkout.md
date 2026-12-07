> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Initiate Checkout

> Send a checkout from your billing system to a Razorpay POS device with the Device Activity API, for Wired and Wireless Push integration.

Available in
🇮🇳 India

Use this endpoint to send the checkout to the POS device after you [create an order](https://razorpay.com/docs/api/pos/create-order.md). The customer then selects a payment method and pays on the device.

This API is required for Wired and Wireless Push integration only. In Wireless Claim integration, the cashier picks the order on the device.

This API uses the key ID only for authentication: `Authorization: Basic base64(key_id:)`, that is, the key ID followed by a colon and an empty password. In cURL, pass `-u [YOUR_KEY_ID]:`. Do not send the key secret.

```bash Curl - Wireless Push theme={null}
curl -X POST https://api.razorpay.com/v1/devices/activity \
-u [YOUR_KEY_ID]: \
-H "content-type: application/json" \
-d '{
  "device_id": "KwUpCY5GftjNrr",
  "action": "initiate_checkout",
  "notes": {
    "key1": "value1"
  },
  "initiate_checkout": {
    "name": "Acme Corp",
    "amount": 50000,
    "currency": "INR",
    "description": "Test Transaction",
    "type": "in_person",
    "order_id": "order_EKwxwAgItmmXdp",
    "prefill": {
      "name": "Gaurav Kumar",
      "email": "gaurav.kumar@example.com",
      "contact": "9000090000",
      "method": "card"
    }
  }
}'
```

```bash Curl - Wired theme={null}
curl -X POST http://localhost:8080/v1/devices/activity \
-u [YOUR_KEY_ID]: \
-H "content-type: application/json" \
-d '{
  "store_id": "store_RMABD75wTVjlTi",
  "action": "initiate_checkout",
  "notes": {
    "key1": "value1"
  },
  "initiate_checkout": {
    "name": "Acme Corp",
    "amount": 50000,
    "currency": "INR",
    "description": "Test Transaction",
    "type": "in_person",
    "order_id": "order_EKwxwAgItmmXdp",
    "prefill": {
      "name": "Gaurav Kumar",
      "email": "gaurav.kumar@example.com",
      "contact": "9000090000",
      "method": "card"
    }
  }
}'
```

```json Wireless Push theme={null}
{
  "id": "pda_ExampleId1234",
  "entity": "device.activity",
  "store_id": "store_RMABD75wTVjlTi",
  "action": "initiate_checkout",
  "initiate_checkout": {
    "name": "Acme Corp",
    "amount": 50000,
    "currency": "INR",
    "description": "Test Transaction",
    "order_id": "order_EKwxwAgItmmXdp",
    "prefill": {
      "name": "Gaurav Kumar",
      "email": "gaurav.kumar@example.com",
      "contact": "9000090000"
    }
  },
  "status": "processing"
}
```

```json Wired theme={null}
{
  "id": "pda_ExampleId1234",
  "entity": "device.activity",
  "device_id": "KwUpCY5GftjNrr",
  "store_id": "store_RMABD75wTVjlTi",
  "action": "initiate_checkout",
  "initiate_checkout": {
    "name": "Acme Corp",
    "amount": 50000,
    "currency": "INR",
    "description": "Test Transaction",
    "order_id": "order_EKwxwAgItmmXdp",
    "prefill": {
      "name": "Gaurav Kumar",
      "email": "gaurav.kumar@example.com",
      "contact": "9000090000"
    }
  },
  "notes": {
    "key1": "value1"
  },
  "status": "processing",
  "created_at": 1620807547
}
```

## Request Parameters

**store\_id** `string`

Unique identifier of the store, shared by the Razorpay Integrations team. The format is `store_` followed by letters and numbers.

* Wired: Mandatory.
* Wireless Push: Optional.

**device\_id** `string`

Unique identifier of the POS device, shared by the Razorpay Integrations team.

* Wireless Push: Mandatory.
* Wired: Optional.

**action** `string` *required*

Action to perform on the device. Pass `initiate_checkout`.

**initiate\_checkout** `object` *required*

Checkout details.

**initiate\_checkout**

**amount** `integer` *required*

Payment amount in the smallest currency sub-unit. Must match the order amount.

**currency** `string` *required*

ISO code of the currency. For example, `INR`.

**order\_id** `string` *required*

Unique identifier of the order returned by the [Create an Order API](https://razorpay.com/docs/api/pos/create-order.md).

**type** `string` *required*

Type of checkout. Pass `in_person`.

**name** `string`

Your business name.

**description** `string`

Description of the transaction.

**prefill** `object`

Customer details to show on the device.

**prefill**

**name** `string`

Customer's name.

**email** `string`

Customer's email address.

**contact** `string`

Customer's phone number.

**method** `string`

Payment method to open on the device. Possible values: `card` and `upi`.

**notes** `json object`

Key-value pairs to store additional information.

## Response Parameters

The response is a [device activity entity](https://razorpay.com/docs/api/pos/device-activity-entity.md). Wireless Push responses do not include `device_id` or `created_at`. Wired responses include `device_id`, `notes` and `created_at`.

**id** `string`

Unique identifier of the device activity.

**entity** `string`

Name of the entity. Here, it is `device.activity`.

**device\_id** `string`

Unique identifier of the POS device that received the checkout. Wired only.

**store\_id** `string`

Unique identifier of the store.

**action** `string`

Action performed on the device. Here, it is `initiate_checkout`.

**initiate\_checkout** `object`

Checkout details you passed in the request.

**notes** `json object`

Key-value pairs you passed in the request. Wired only.

**status** `string`

Status of the device activity. For example, `processing`.

**created\_at** `integer`

Unix timestamp at which the device activity was created. Wired only.

## Errors

The request is rejected with HTTP status `400` in these cases:

> [accordion] The amount does not match the order.
>
> The `initiate_checkout.amount` is different from the order amount.
>
> **Solution:** Pass the same amount you used to create the order.

> [accordion] The order is already paid or authorised.
>
> A payment on this order is already complete.
>
> **Solution:** [Fetch the order](https://razorpay.com/docs/api/pos/fetch-order.md) to check its status before you send the checkout again.

> [accordion] A checkout for this order is already open on the device.
>
> The device already shows a checkout for the same order.
>
> **Solution:** Wait for the customer to complete the payment, or [close the checkout](https://razorpay.com/docs/api/pos/close-checkout.md) first.

If the device does not show the payment screen, [fetch the order](https://razorpay.com/docs/api/pos/fetch-order.md) and close the checkout before you retry. This makes sure the customer is not charged twice.
