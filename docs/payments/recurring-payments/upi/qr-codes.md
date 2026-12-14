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

# QR Codes for Recurring Payments

> Display QR Codes on Razorpay Standard Checkout for UPI Autopay to collect Recurring Payments.

Available in
🇮🇳 India

QR codes on Standard Checkout are a great way to provide faster and more convenient options for customers to make payments. It saves time, reduces multiple steps and allows for contactless payments.

> [!WARNING]
>
> **Watch Out!**
>
> The QR code on the checkout is dynamic. The customer can only make a single payment.

## Advantages

* The QR code allows you to easily manage Subscriptions and Recurring Payments and increase the success rate by simplifying the checkout process for customers.
* Customers do not have to remember the VPA. They can make the payment by scanning the QR Code using any PSP app.

## Customer Journey

Below is the customer journey with QR Code on Standard Checkout

1. The QR Code is available on the desktop Standard Checkout for UPI Autopay.

   ![Recurring Payments QR Intent](https://mintcdn.com/razorpay-881012b3/xiZ4XulV2PprwtRc/static/docs-home/assets/qr_rp.gif?s=e205f722001b9a44f0dd55312cd2ebb6)
2. Customers scan the QR Code using any PSP app and approve the payment.

## Frequently Asked Questions (FAQs)

Given below are some of the frequently asked questions.

#### 1. Can I use the QR code to accept international payments?

Yes. You can use the QR Code to accept Recurring payments in any of our [supported international currencies](https://razorpay.com/docs/payments/international-payments#supported-currencies).

#### 2. Are there any additional steps to enable a QR Code on Standard Checkout?

No, QR Codes are enabled by default for all businesses on Standard Checkout.
