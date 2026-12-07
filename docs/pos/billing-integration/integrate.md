> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Integrate the POS APIs

> Create an order, send the checkout to a Razorpay POS device and track the payment from your billing system in Wired and Wireless modes.

Available in
🇮🇳 India

Follow these steps to take a payment on a Razorpay POS device from your billing system. Know more about the [integration modes](https://razorpay.com/docs/pos/billing-integration#integration-modes).

## Before You Start

| Mode | Base URL | ID you need |
| - | - | - |
| Wired | `http://localhost:8080` | `store_id` |
| Wireless Push | `https://api.razorpay.com` | `device_id` |
| Wireless Claim | `https://api.razorpay.com` | `store_id` |

* The base URL decides the mode. There is no mode header.
* The Razorpay POS Integrations team shares your `store_id` and `device_id`. To get them, email [pos-support@razorpay.com](mailto:pos-support@razorpay.com) and ask for the POS Integrations team.
* Authenticate every request, in every mode. Initiate Checkout and Close Checkout use the key ID followed by a colon (`Basic base64(key_id:)`, or `-u [YOUR_KEY_ID]:` in cURL). All other APIs use the key ID and key secret (`Basic base64(key_id:key_secret)`). Know more about [authentication](https://razorpay.com/docs/api/pos#authentication).
* For Wired integration, [install the POS Gateway](https://razorpay.com/docs/pos/billing-integration/install-pos-gateway.md) first. For all modes, [set up the POS device](https://razorpay.com/docs/pos/billing-integration/set-up-device.md).

## Payment Flow

```mermaid theme={null}
flowchart TD
    A[1. Create an order] --> B[2. Initiate checkout]
    B --> C[3. Poll the order every 10 seconds]
    C --> D{Order and payment status}
    D -->|Order paid, or payment authorized for cards or captured for UPI| E[4a. Success: store the payment details, update your system, print the receipt]
    D -->|No successful payment yet, including a failed payment| C
    D -->|Customer cannot pay| F[4b. Close the checkout and fetch the order once more]
    F -->|Payment authorized or captured| E
    F -->|No successful payment| G[Treat the bill as unpaid]
```

## Step 1: Create an Order

> [tab] Wired and Wireless Push
>
> Create an order with the amount and currency. Know more about the [Create an Order API](https://razorpay.com/docs/api/pos/create-order.md).
>
> ```bash theme={null}
> curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
> -X POST https://api.razorpay.com/v1/orders \
> -H "content-type: application/json" \
> -d '{
>   "amount": 50000,
>   "currency": "INR",
>   "receipt": "5688947544abc"
> }'
> ```
>
> For Wired integration, send the same request to `http://localhost:8080/v1/orders`.

> [tab] Wireless Claim
>
> Create an order with your `store_id` and `"checkout": {"type": "in_person"}`. The response contains a 6-digit checkout code in `checkout.code`. Know more about the [Create an Order With Checkout Code API](https://razorpay.com/docs/api/pos/create-order-checkout-code.md).
>
> ```bash theme={null}
> curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
> -X POST https://api.razorpay.com/v1/orders \
> -H "content-type: application/json" \
> -d '{
>   "amount": 50000,
>   "currency": "INR",
>   "receipt": "5688947544abc",
>   "store_id": "store_RMABD75wTVjlTi",
>   "checkout": {
>     "type": "in_person"
>   }
> }'
> ```
>
> The checkout code expires after 24 hours unless you pass `expiry_at`.

> [!NOTE]
>
> **Handy Tips**
>
> Pass the amount in the smallest currency sub-unit. For ₹500.00, pass `50000`.

## Step 2: Send the Checkout to the Device

> [tab] Wired and Wireless Push
>
> Call the [Initiate Checkout API](https://razorpay.com/docs/api/pos/initiate-checkout.md) with the `order_id` from Step 1. Pass `store_id` for Wired integration and `device_id` for Wireless Push integration. Authenticate with the key ID followed by a colon.
>
> ```bash theme={null}
> curl -X POST https://api.razorpay.com/v1/devices/activity \
> -u [YOUR_KEY_ID]: \
> -H "content-type: application/json" \
> -d '{
>   "device_id": "KwUpCY5GftjNrr",
>   "action": "initiate_checkout",
>   "initiate_checkout": {
>     "amount": 50000,
>     "currency": "INR",
>     "type": "in_person",
>     "order_id": "order_EKwxwAgItmmXdp"
>   }
> }'
> ```
>
> The device shows the payment screen.
>
> > [!WARNING]
> >
> > **Watch Out!**
> >
> > The `amount` in `initiate_checkout` must match the order amount. Otherwise, the request is rejected.

> [tab] Wireless Claim
>
> You do not call the Initiate Checkout API. On any POS device in the store, the cashier opens **Pending Orders** and selects the order, or taps **Enter code** and enters the checkout code.

## Step 3: Track the Payment

Poll the [Fetch an Order With Payments API](https://razorpay.com/docs/api/pos/fetch-order.md) every 10 seconds once the payment starts. There is no timeout. Stop polling when the order is `paid`, or when a payment is `authorized` (card) or `captured` (UPI). While the customer is still paying, the order stays `created`.

```bash theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X GET 'https://api.razorpay.com/v1/orders/order_EKwxwAgItmmXdp?expand[]=payments.store'
```

> [!NOTE]
>
> **Handy Tips**
>
> Instead of polling, you can subscribe to the [`payment.authorized` (card) and `payment.captured` (UPI) webhooks](https://razorpay.com/docs/webhooks/payments). They include `store_id` and `store` on the payment. [Validate the webhook signature](https://razorpay.com/docs/webhooks/validate-test.md) in the `X-Razorpay-Signature` header before you act on the event.

## Step 4: Handle the Result

| Result | Payment `status` | Next step |
| - | - | - |
| Card payment successful | `authorized` | Store the payment details, update your system and print the receipt. You do not need to capture the payment. Batch clearing captures it automatically and the order moves to `paid`. |
| UPI payment successful | `captured` | Store the payment details, update your system and print the receipt. |
| Payment failed | `failed` | Not final while the checkout is open. The customer can retry on the device, so keep polling. If the customer cannot pay, [close the checkout](https://razorpay.com/docs/api/pos/close-checkout.md) and fetch the order once more. If no payment is `authorized` or `captured`, treat the bill as unpaid. |

| Scenario | Recovery |
| - | - |
| The customer selected the wrong payment method. | Close the checkout, create a new order and initiate the checkout again. |
| The amount must change. | Close the checkout, create a new order with the new amount and initiate the checkout again. |
| The payment timed out or the customer cancelled. | Close the checkout and fetch the order once more. If no payment is `authorized` or `captured`, end the session. |

In Wireless Claim integration, there is no Close Checkout. The checkout code ends when it expires or when the order is paid. Treat the bill as unpaid only after the code expires and a final fetch shows no `authorized` or `captured` payment.

## Use the .NET SDK (Wired Only)

If your billing system is built on .NET, you can use the .NET SDK for POS (`RazorpaySDK_NET6.zip`) for Wired integration. The SDK sends every request, including Initiate Checkout, to the POS Gateway at `http://localhost:8080`. For Wireless Push integration, call the REST APIs shown in the steps above.

```csharp theme={null}
using System;
using System.Collections.Generic;
using Razorpay.Api;

// Wired: Orders and Device Activity both go to the POS Gateway
var client = new RazorpayClient("http://localhost:8080", "YOUR_KEY_ID", "YOUR_KEY_SECRET");

var order = client.Order.Create(new Dictionary<string, object>
{
    { "amount", 50000 }, { "currency", "INR" }, { "receipt", "receipt#1" }
});

var activity = client.DeviceActivity.Create(new Dictionary<string, object>
{
    { "action", "initiate_checkout" },
    { "store_id", "store_XXXXXXXXXXXXXX" },
    { "initiate_checkout", new Dictionary<string, object>
        {
            { "amount", 50000 }, { "currency", "INR" }, { "type", "in_person" },
            { "order_id", order["id"].ToString() },
            { "prefill", new Dictionary<string, object> { { "method", "card" } } }
        }
    }
});

// Poll every 10 seconds until the order is paid or a payment is authorized or captured
var latest = client.Order.Fetch(order["id"].ToString());
```

Use this sample, not the one in the SDK zip. The sample in the zip uses an older request format.

## Retry Safely

After a timeout, a network failure or a server error, always [fetch the order](https://razorpay.com/docs/api/pos/fetch-order.md) before you create a new one. If a payment is already `authorized` or `captured`, do not retry. This makes sure the customer is not charged twice.

A device handles one checkout at a time. Close the open checkout before you send a new one to the same device.

## Reconcile Payments

Store these payment fields in your billing system:

* Payment `id`.
* `acquirer_data.rrn` and `acquirer_data.auth_code`.
* `device_id` and `store_id`.

Card payments move to `captured` automatically at batch clearing. The timing depends on the payment gateway.

To refund a POS payment, use the [Refunds APIs](https://razorpay.com/docs/pos/refunds/apis.md).

## Go-Live Checklist

* Replace your `rzp_test_` keys with `rzp_live_` keys.
* To turn off test mode on the device, email [pos-support@razorpay.com](mailto:pos-support@razorpay.com) and ask for the POS Integrations team.
* For Wired integration, check the firewall rule that restricts ports `8080` and `8181` to your billing system.
* For Wired integration, check that the POS Gateway service runs after the billing system restarts.

## Next Steps

[Test the integration](https://razorpay.com/docs/pos/billing-integration/test.md).
