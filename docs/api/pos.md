> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# About POS APIs

> Use the Razorpay POS Unified APIs to send payments from your billing system to Razorpay POS devices over a USB cable or the internet.

Available in
🇮🇳 India

The Razorpay POS Unified APIs connect your billing system to Razorpay POS devices. You use the same APIs and fields whether the device is connected to your billing system with a USB cable or over the internet. Responses differ slightly by mode.

Know more about the [integration modes and setup](https://razorpay.com/docs/pos/billing-integration).

## Integration Modes

| Mode | Connection | How the device receives the payment |
| - | - | - |
| **Wired** | USB Type-C cable between the billing system and the device. | The POS Gateway app on your billing system sends the checkout to the device. |
| **Wireless Push** | Internet. | Razorpay pushes the checkout to the device whose `device_id` you pass. |
| **Wireless Claim** | Internet. | Razorpay creates a 6-digit checkout code. The cashier picks the order on any device in the store. |

## Base URLs

The base URL decides the mode. There is no mode header.

| Mode | Base URL |
| - | - |
| Wired | `http://localhost:8080` (the POS Gateway app running on your billing system). If you installed the gateway on a custom port, use that port. |
| Wireless Push and Wireless Claim | `https://api.razorpay.com` |

## Authentication

All POS APIs use Basic Auth with your [API keys](https://razorpay.com/docs/payments/dashboard/account-settings/api-keys.md), in every mode, including Wired:

| API | `Authorization` header |
| - | - |
| [Initiate Checkout](https://razorpay.com/docs/api/pos/initiate-checkout.md) and [Close Checkout](https://razorpay.com/docs/api/pos/close-checkout.md) | `Basic base64(key_id:)`: the key ID followed by a colon, with an empty password. In cURL, pass `-u [YOUR_KEY_ID]:`. |
| [Create an Order](https://razorpay.com/docs/api/pos/create-order.md), [Create an Order With Checkout Code](https://razorpay.com/docs/api/pos/create-order-checkout-code.md) and [Fetch an Order With Payments](https://razorpay.com/docs/api/pos/fetch-order.md) | `Basic base64(key_id:key_secret)`: the key ID and key secret. |

To get API keys for the POS integration, contact your Razorpay account manager or the Solutions team.

## Store and Device IDs

The Razorpay POS Integrations team shares these IDs with you. To get them, email [pos-support@razorpay.com](mailto:pos-support@razorpay.com) and ask for the POS Integrations team.

* `store_id`: Needed for Wired and Wireless Claim. The format is `store_` followed by letters and numbers.
* `device_id`: Needed for Wireless Push.

## APIs

> [card] [Create an Order](https://razorpay.com/docs/api/pos/create-order.md)
>
> `POST` `/v1/orders`
>
> Creates an order for Wired and Wireless Push integration.

> [card] [Create an Order With Checkout Code](https://razorpay.com/docs/api/pos/create-order-checkout-code.md)
>
> `POST` `/v1/orders`
>
> Creates an order and a 6-digit checkout code for Wireless Claim integration.

> [card] [Initiate Checkout](https://razorpay.com/docs/api/pos/initiate-checkout.md)
>
> `POST` `/v1/devices/activity`
>
> Sends the checkout to the POS device.

> [card] [Close Checkout](https://razorpay.com/docs/api/pos/close-checkout.md)
>
> `POST` `/v1/devices/activity`
>
> Closes an open checkout on the POS device.

> [card] [Fetch an Order With Payments](https://razorpay.com/docs/api/pos/fetch-order.md)
>
> `GET` `/v1/orders/:id`
>
> Fetches the order and its payment status.

> [card] [Check POS Gateway Health](https://razorpay.com/docs/api/pos/gateway-health.md)
>
> `GET` `/health`
>
> Checks that the POS Gateway app is running.

To refund a POS payment, use the [Refunds APIs](https://razorpay.com/docs/pos/refunds/apis.md).

## Related Information

* [Billing System Integration](https://razorpay.com/docs/pos/billing-integration)
* [Device Activity Entity](https://razorpay.com/docs/api/pos/device-activity-entity.md)
* [POS API Errors](https://razorpay.com/docs/api/pos/errors.md)
