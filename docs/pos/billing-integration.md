> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# About Billing System Integration

> Integrate your billing system with Razorpay POS devices over a USB cable or the internet using one set of POS Unified APIs.

Available in
🇮🇳 India

Integrate your billing system with Razorpay POS devices so the cashier does not have to key in the amount on the device. Your billing system sends the order to the device, the customer pays on the device and your billing system reads the payment result.

You use the same [POS Unified APIs](https://razorpay.com/docs/api/pos) and fields whether the device is connected with a USB cable or over the internet. Responses differ slightly by mode.

## Advantages

* **One integration for all modes**: Build once and switch between wired and wireless as your store needs.
* **No hardware lock-in**: The same Razorpay POS devices work in every mode.
* **Business continuity**: Switch to the other mode if one connection fails.
* **Fewer billing errors**: The amount goes from your billing system to the device, with no manual entry.
* **Faster checkout**: Prefill customer details and the payment method on the device.

## Integration Modes

Choose a mode based on how your billing system connects to the POS device. The base URL you call decides the mode.

> [tab] Wired
>
> The device is connected to your billing system with a USB Type-C cable. The POS Gateway app on your billing system receives your API requests and sends the checkout to the device.
>
> ```mermaid theme={null}
> sequenceDiagram
>     participant B as Billing System
>     participant G as POS Gateway App
>     participant D as POS Device
>     B->>G: 1. Create an order (POST /v1/orders)
>     G-->>B: order_id
>     B->>G: 2. Initiate checkout with store_id (POST /v1/devices/activity)
>     G->>D: Checkout sent over USB
>     Note over D: Customer selects a method and pays
>     B->>G: 3. Poll order status every 10 seconds (GET /v1/orders/:id)
>     G-->>B: Payment result
> ```

> [tab] Wireless Push
>
> The device is connected to the internet. You pass the `device_id` and Razorpay pushes the checkout to that device.
>
> ```mermaid theme={null}
> sequenceDiagram
>     participant B as Billing System
>     participant R as Razorpay API
>     participant D as POS Device
>     B->>R: 1. Create an order (POST /v1/orders)
>     R-->>B: order_id
>     B->>R: 2. Initiate checkout with device_id (POST /v1/devices/activity)
>     R->>D: Checkout pushed to the device
>     Note over D: Customer selects a method and pays
>     B->>R: 3. Poll order status every 10 seconds (GET /v1/orders/:id)
>     R-->>B: Payment result
> ```

> [tab] Wireless Claim
>
> The devices are connected to the internet. You pass the `store_id` when you create the order, and Razorpay creates a 6-digit checkout code. On any device in the store, the cashier opens **Pending Orders** and selects the order, or taps **Enter code** and enters the checkout code. You do not call the Initiate Checkout API.
>
> ```mermaid theme={null}
> sequenceDiagram
>     participant B as Billing System
>     participant R as Razorpay API
>     participant D as Any POS Device in the Store
>     B->>R: 1. Create an order with store_id (POST /v1/orders)
>     R-->>B: order_id and 6-digit checkout code
>     D->>R: 2. Cashier selects the order in Pending Orders or enters the code
>     R-->>D: Checkout details
>     Note over D: Customer selects a method and pays
>     B->>R: 3. Poll order status every 10 seconds (GET /v1/orders/:id)
>     R-->>B: Payment result
> ```

## Prerequisites

* An active Razorpay account.
* API keys (key ID and key secret). Contact your Razorpay account manager or the Solutions team to get them.
* Your `store_id` (Wired and Wireless Claim) and `device_id` (Wireless Push). The Razorpay POS Integrations team shares these with you. To get them, email [pos-support@razorpay.com](mailto:pos-support@razorpay.com) and ask for the POS Integrations team.
* A PAX A910S device with the Razorpay POS app and its login credentials.
* For Wired integration, a billing system that runs Windows 10 or later, or a Linux distribution such as Ubuntu, Debian or CentOS, with a USB port and administrator (`sudo`) access.
* An internet connection for initial setup and for Wireless integration.

## Downloads

Download the POS Gateway for Windows (x64), the Razorpay POS app and the .NET SDK for POS from [Razorpay POS Bridge Releases](https://github.com/razorpay/razorpay-pos-bridge/releases) on GitHub. For the other files, or if the link does not open, email [pos-support@razorpay.com](mailto:pos-support@razorpay.com) and ask for the POS Integrations team.

> [card] POS Gateway
>
> Windows MSI installer for x64 on [GitHub Releases](https://github.com/razorpay/razorpay-pos-bridge/releases). For the ARM64 installer, the launcher and the Linux archive, email [pos-support@razorpay.com](mailto:pos-support@razorpay.com). Needed for Wired integration.
>
> [Install](https://razorpay.com/docs/pos/billing-integration/install-pos-gateway.md)

> [card] PAX USB Driver
>
> Windows USB driver for the PAX device. Email [pos-support@razorpay.com](mailto:pos-support@razorpay.com) for it. Needed for Wired integration on Windows.
>
> [Install](https://razorpay.com/docs/pos/billing-integration/install-pos-gateway.md)

> [card] Razorpay POS App
>
> `pos-bridge-application-pos-app.apk` for the PAX A910S device, on [GitHub Releases](https://github.com/razorpay/razorpay-pos-bridge/releases).
>
> [Set up the device](https://razorpay.com/docs/pos/billing-integration/set-up-device.md)

> [card] .NET SDK for POS
>
> `RazorpaySDK_NET6.zip` on [GitHub Releases](https://github.com/razorpay/razorpay-pos-bridge/releases). For Wired integration on .NET only. This is a separate POS build, not the Razorpay .NET package on NuGet.

> [card] Postman Collection
>
> Wired, Wireless Push, Wireless Claim and Troubleshooting requests. Email [pos-support@razorpay.com](mailto:pos-support@razorpay.com) for it.
>
> [Test](https://razorpay.com/docs/pos/billing-integration/test.md)

## Integration Steps

**1. Install the POS Gateway**

For Wired integration, [install the POS Gateway app and the USB driver](https://razorpay.com/docs/pos/billing-integration/install-pos-gateway.md) on your billing system.

**2. Set up the POS device**

[Install the Razorpay POS app](https://razorpay.com/docs/pos/billing-integration/set-up-device.md) on the PAX A910S device and log in.

**3. Integrate the APIs**

[Create an order, send the checkout to the device and track the payment](https://razorpay.com/docs/pos/billing-integration/integrate.md).

**4. Test the integration**

[Test card and UPI payments and error scenarios](https://razorpay.com/docs/pos/billing-integration/test.md) before you go live.

## Related Information

* [POS Unified APIs](https://razorpay.com/docs/api/pos)
* [Troubleshoot the Integration](https://razorpay.com/docs/pos/billing-integration/troubleshoot.md)
* [POS Partnership](https://razorpay.com/docs/partners/pos.md)
