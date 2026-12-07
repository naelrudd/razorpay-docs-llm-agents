> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# POS API Errors

> How the Razorpay POS Unified APIs report errors in Wired and Wireless modes, and how your billing system should handle them safely.

Available in
🇮🇳 India

Error responses differ between Wired (POS Gateway) and Wireless (Razorpay API) integration. Base your error handling on the HTTP status and the order status, not on a specific error code.

## Known Errors

| Scenario | API | Response |
| - | - | - |
| The API keys are not valid. | Create an Order and Fetch an Order (Wireless) | Request rejected with `AUTHENTICATION_ERROR`. |
| A mandatory field is missing or the amount is less than ₹1.00. | [Create an Order](https://razorpay.com/docs/api/pos/create-order.md) (Wireless) | Request rejected with `BAD_REQUEST_ERROR`. |
| The amount does not match the order, the order is already paid or authorised, or a checkout for the same order is already open on the device. | [Initiate Checkout](https://razorpay.com/docs/api/pos/initiate-checkout.md) | Request rejected with HTTP status `400`. |
| The device cannot be reached. | Initiate Checkout and Close Checkout (Wireless) | HTTP status `500`. |

## Handle Errors Safely

* After a timeout, a network failure or a server error, [fetch the order](https://razorpay.com/docs/api/pos/fetch-order.md) before you retry. If a payment is already `authorized` or `captured`, do not create a new order. This makes sure the customer is not charged twice.
* Close the open checkout before you send a new one to the same device. A device handles one checkout at a time.
* Log the request, the response and the order ID for every error.

For errors shown on the POS device, refer to [POS Error Codes and Troubleshooting](https://razorpay.com/docs/errors/pos.md).
