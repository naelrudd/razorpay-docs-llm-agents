---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://razorpay.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Go Live

> Move your Razorpay POS Android SDK integration from the EXT-DEV environment to production, and find support and resources.

Available in
🇮🇳 India

When you have finished your integration and testing in the `EXT-DEV` environment, ask the Razorpay POS team to verify your integration.

Once the team has confirmed and tested the integration and its scenarios, you are eligible to go live:

1. Order production devices from Razorpay POS through your Solutions team. Razorpay POS sets up the devices for your account and creates a Razorpay POS user for each terminal.
2. On Razorpay POS terminals, share the production build of your app (APK) with the Razorpay POS team. After reviewing it, the team installs it on your terminals.
3. The Razorpay POS team gives you the production app key. Add it to your `initialize` request.
4. Check your transactions and settlements in **Transaction History** on the Razorpay POS App, and on the Razorpay Merchant Dashboard.
5. Change `appMode` from `EXT-DEV` to `PROD`. On the production device, open your app from the Razorpay POS App menu or home page, as described in [Request](https://razorpay.com/docs/pos/android-sdk/set-up.md#request).

> [!NOTE]
>
> **Settlement**
>
> Payments settle to the merchant when the batch settles. The settlement time depends on the payment gateway, for example 8:30 PM, 9:30 PM or 11:30 PM. Until then, a payment can be voided ([Void or Refund a Payment](https://razorpay.com/docs/pos/android-sdk/other-operations.md#void-or-refund-a-payment)); after that, refund it.

> [!NOTE]
>
> **Best Practice**
>
> Make a few test transactions of ₹1 and verify the transaction flow and the information shown in Transaction History and on the Dashboard.

## Support and Resources

For any questions about your integration, contact [pos-integrations@razorpay.com](mailto:pos-integrations@razorpay.com).

| Resource | Link |
| - | - |
| SDK, sample apps and integration guide | [POS payments SDK on GitHub](https://github.com/razorpay/pos-payments-sdk) |
| Initialize API | [Initialize the SDK](https://razorpay.com/docs/pos/android-sdk/set-up.md#initialize-the-sdk) |
| Universal Pay API | [Universal Pay API](https://razorpay.com/docs/pos/android-sdk/accept-payments.md#universal-pay-api) |
| Error codes | [Error Codes](https://razorpay.com/docs/pos/android-sdk/error-codes.md) |
| EXT-DEV portal | [EXT-DEV portal sign-in](https://eze-portal.ext.dev.razorpay.in/portal/) |
