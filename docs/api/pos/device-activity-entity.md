> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Device Activity Entity

> Parameters and sample of the Razorpay POS device activity entity returned when you initiate or close a checkout on a POS device.

Available in
🇮🇳 India

The device activity entity has the following parameters:

```json Entity theme={null}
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
  "status": "processing",
  "created_at": 1620807547
}
```

**id** `string`

Unique identifier of the device activity.

**entity** `string`

Name of the entity. Here, it is `device.activity`.

**device\_id** `string`

Unique identifier of the POS device. Wired only.

**store\_id** `string`

Unique identifier of the store.

**action** `string`

Action performed on the device. Possible values:

* `initiate_checkout`: Opens the checkout on the device.
* `close_checkout`: Closes the open checkout on the device.

**initiate\_checkout** `object`

Checkout details. Present when `action` is `initiate_checkout`.

**initiate\_checkout**

**name** `string`

Your business name.

**amount** `integer`

Payment amount in the smallest currency sub-unit.

**currency** `string`

ISO code of the currency.

**description** `string`

Description of the transaction.

**order\_id** `string`

Unique identifier of the order.

**prefill** `object`

Customer details shown on the device: `name`, `email` and `contact`.

**close\_checkout** `object`

Details of the checkout that was closed: `order_id`, `amount` and `currency`. Present when `action` is `close_checkout`, in Wired integration only.

**notes** `json object`

Key-value pairs passed in the request. Wired only.

**status** `string`

Status of the device activity. For example, `processing`.

**created\_at** `integer`

Unix timestamp at which the device activity was created. Wired only.
