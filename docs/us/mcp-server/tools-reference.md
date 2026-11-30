> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Razorpay MCP Server Tools Reference

> Complete reference of the Razorpay MCP Server tools available in the United States and the APIs they call.

Available in
🇮🇳 India
🇸🇬 Singapore
🇺🇸 United States

The Razorpay MCP Server provides access to Razorpay APIs through the following tools. Each tool corresponds to a specific Razorpay API endpoint and enables AI assistants to perform payment operations seamlessly.

The server shows only the tools for products offered in your region. This page lists the tools available in the United States.

## Tools Overview

The MCP server provides **29 tools** in the United States, organised across the following categories:

* **Payments** (8 tools): Core payment operations
* **Saved Payment Methods** (2 tools): Customer token management
* **Payment Links** (5 tools): Payment Link management
* **Orders** (5 tools): Order lifecycle management
* **Refunds** (6 tools): Refund processing and tracking
* **Settlements** (3 tools): Settlement and reconciliation

## Complete Tools List

| Tool | Description | API Link |
| - | - | - |
| `capture_payment` | Change the Payment status from authorised to captured. | [API](https://razorpay.com/docs/us/api/payments/capture.md) |
| `fetch_payment` | Fetch Payment details with id. | [API](https://razorpay.com/docs/us/api/payments/fetch-with-id.md) |
| `fetch_payment_card_details` | Fetch card details used for a Payment. | [API](https://razorpay.com/docs/us/api/payments/fetch-payment-expanded-card.md) |
| `fetch_all_payments` | Fetch all Payments with filtering and pagination. | [API](https://razorpay.com/docs/us/api/payments/fetch-all-payments.md) |
| `update_payment` | Update the notes field of a Payment. | [API](https://razorpay.com/docs/us/api/payments/update.md) |
| `initiate_payment` | Initiate a Payment using a saved payment method with order and customer details. | - |
| `resend_otp` | Resend the OTP if the previous one was not received or has expired. | - |
| `submit_otp` | Verify and submit the OTP to complete Payment authentication. | - |
| `fetch_tokens` | Fetch all saved payment methods of a customer. | - |
| `revoke_token` | Revoke a saved payment method (token) of a customer. | - |
| `create_payment_link` | Creates a new Standard Payment Link. | [API](https://razorpay.com/docs/us/api/payments/payment-links/create-standard.md) |
| `fetch_all_payment_links` | Fetch all the Payment Links. | [API](https://razorpay.com/docs/us/api/payments/payment-links/fetch-all-standard.md) |
| `fetch_payment_link` | Fetch details of a Payment Link. | [API](https://razorpay.com/docs/us/api/payments/payment-links/fetch-id-standard.md) |
| `payment_link_notify` | Send or resend the notification for a Payment Link. | [API](https://razorpay.com/docs/us/api/payments/payment-links/resend.md) |
| `update_payment_link` | Update a Standard Payment Link. | [API](https://razorpay.com/docs/us/api/payments/payment-links/update-standard.md) |
| `create_order` | Creates an Order. | [API](https://razorpay.com/docs/us/api/orders/create.md) |
| `fetch_order` | Fetch Order with id. | [API](https://razorpay.com/docs/us/api/orders/fetch-with-id.md) |
| `fetch_all_orders` | Fetch all Orders. | [API](https://razorpay.com/docs/us/api/orders/fetch-all.md) |
| `update_order` | Update an Order. | [API](https://razorpay.com/docs/us/api/orders/update.md) |
| `fetch_order_payments` | Fetch all Payments for an Order. | [API](https://razorpay.com/docs/us/api/orders/fetch-payments.md) |
| `create_refund` | Creates a normal refund. Instant refunds are not available. | [API](https://razorpay.com/docs/us/api/refunds/create-normal.md) |
| `fetch_refund` | Fetch Refund details with id. | [API](https://razorpay.com/docs/us/api/refunds/fetch-with-id.md) |
| `fetch_all_refunds` | Fetch all Refunds. | [API](https://razorpay.com/docs/us/api/refunds/fetch-all.md) |
| `update_refund` | Update Refund notes with id. | [API](https://razorpay.com/docs/us/api/refunds/update.md) |
| `fetch_multiple_refunds_for_payment` | Fetch multiple Refunds for a Payment. | [API](https://razorpay.com/docs/us/api/refunds/fetch-multiple-refund-payment.md) |
| `fetch_specific_refund_for_payment` | Fetch a specific Refund for a Payment. | [API](https://razorpay.com/docs/us/api/refunds/fetch-specific-refund-payment.md) |
| `fetch_all_settlements` | Fetch all Settlements. | [API](https://razorpay.com/docs/us/api/settlements/fetch-all.md) |
| `fetch_settlement_with_id` | Fetch Settlement details. | [API](https://razorpay.com/docs/us/api/settlements/fetch-with-id.md) |
| `fetch_settlement_recon_details` | Fetch Settlement reconciliation report. | [API](https://razorpay.com/docs/us/api/settlements/fetch-recon.md) |

## Tools Not Available in the United States

The following tools are for products that are not offered in the United States, so the server hides them:

* UPI Payment Links
* QR Codes
* Payouts
* Registration Links
* Instant Settlements
* Standard Checkout integration helpers

## Next Steps

* [Local MCP Server](https://razorpay.com/docs/us/mcp-server/local.md)
* [Configuration](https://razorpay.com/docs/us/mcp-server/configuration.md)
* [View Use Cases](https://razorpay.com/docs/us/mcp-server/use-cases.md)
