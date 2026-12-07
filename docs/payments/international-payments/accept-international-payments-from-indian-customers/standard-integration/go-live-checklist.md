> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# 3. Go-live Checklist

Available in
🇮🇳 India

Consider these steps before taking the integration live.

## 1. Accept Live Payments

You can perform an end-to-end simulation of funds flow in the Test Mode. Once confident that the integration is working as expected, switch to the Live Mode and start accepting payments from customers. However, make sure that you **swap the Test API Key with the Live Key**.

To generate an API Key in Live Mode:

1. Log in to the Dashboard and switch to **Live Mode** on the menu.
2. Navigate to **Account & Settings** → **API Keys** → **Generate Key** to generate the API Key for Live Mode.
3. Download the keys and save them securely.
4. Replace the Test API Key with the Live Key in the Checkout code and start accepting actual payments.

## 2. Payment Capture

After payment is `authorized`, you need to capture it to settle the amount to your bank account as per the settlement schedule. Payments that are not captured are auto-refunded after a fixed time.

> [!WARNING]
>
> **Watch Out**
>
> * You should deliver the products or services to your customers only after the payment is captured. Razorpay automatically refunds all the uncaptured payments.
> * You can track the payment status using our [Fetch a Payment API](https://razorpay.com/docs/api/payments/fetch-with-id.md) or webhooks.

> [tab] Auto-capture Payments (Recommended)
>
> Authorized payments can be automatically captured. You can auto-capture all payments [using global settings](https://razorpay.com/docs/payments/payments/capture-settings.md#auto-capture-all-payments) on the Razorpay Dashboard. Know more about [capture settings for payments](https://razorpay.com/docs/payments/payments/capture-settings.md).
>
> > [!WARNING]
> >
> > **Watch Out!**
> >
> > Payment capture settings work only if you have integrated with Orders API on your server side. Know more about the [Orders API](https://razorpay.com/docs/api/orders/create.md).

> [tab] Manually Capture Payments
>
> Each authorized payment can also be captured individually. You can manually capture payments using [Payment Capture API](https://razorpay.com/docs/api/payments/capture.md) or [Dashboard](https://razorpay.com/docs/payments/payments/dashboard.md#manually-capture-payments). Know more about [capture settings for payments](https://razorpay.com/docs/payments/payments/capture-settings.md).
