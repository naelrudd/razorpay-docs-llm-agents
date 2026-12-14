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

# Handle the Payment Result

> Read the Razorpay POS Android SDK response in your app, check the transaction status, receive webhooks and handle payment failures.

Available in
🇮🇳 India

Read the result in your app, optionally receive it on your server as well, and use the transaction status to decide whether the payment succeeded.

## Response in Your App

The SDK returns the transaction response to your app in `onActivityResult`.

`resultCode` is `RESULT_OK` for success and `RESULT_CANCELED` for failure. The result intent has a string extra `response` that holds the response JSON.

### Read the Response

```java theme={null}
@Override
protected void onActivityResult(int requestCode, int resultCode, Intent intent) {
    super.onActivityResult(requestCode, resultCode, intent);
    if (requestCode == REQUEST_CODE_PAY) {             // check against your request code
        try {
            if (intent != null && intent.hasExtra("response")) {
                JSONObject response = new JSONObject(intent.getStringExtra("response"));
                if (resultCode == RESULT_OK) {
                    JSONObject txn = response.getJSONObject("result").getJSONObject("txn");
                    String txnId = txn.getString("txnId");
                    // Payment successful: record the transaction details and complete the order
                } else if (resultCode == RESULT_CANCELED) {
                    JSONObject error = response.getJSONObject("error");
                    String errorCode = error.getString("code");
                    String errorMessage = error.getString("message");
                    // Show the error to the user so that they can act on it
                }
            }
        } catch (Exception e) {
            // Handle the exception
        }
    }
}
```

### Response Fields

| Field | Description |
| - | - |
| `status` | The final status of the operation: `success` or `fail`. |
| `result` | The data of a successful operation. Its content is described in the section of each API. |
| `error` | The error of a failed operation, with `code` and `message`. See [Handle Failures](https://razorpay.com/docs/pos/android-sdk/payment-result.md#handle-failures). On success, `error` is an empty string. |

> [!NOTE]
>
> For card, UPI and QR payments, `txnId` is the Razorpay payment ID: `pay_` followed by 14 characters. Store `txnId` as a case-sensitive string.

> [!NOTE]
>
> **Personal Data**
>
> Responses can carry customer details (name, mobile number, email) and payment details such as a bank account number. Don't write them to logs, and store only the fields your business needs.

### Sample Failure Response

```json theme={null}
{
    "status": "fail",
    "error": {
        "code": "RZP_XXXX",
        "message": "Transaction failed with some error"
    }
}
```

## Webhooks

To receive payment updates on your server, use Razorpay webhooks. Card, UPI and QR payments made through the SDK are Razorpay payments (their `txnId` is a `pay_` ID), so Razorpay sends the standard payment and refund webhook events for them.

Every webhook is signed with the `X-Razorpay-Signature` header. Verify the signature with your webhook secret before you trust the payload, and use an HTTPS webhook URL. Events, setup and signature verification are described in [Razorpay webhooks](https://razorpay.com/docs/webhooks); your Razorpay POS Solutions team helps you set them up during the integration.

To check the status of any payment from your app, use [Fetch Payment Details](https://razorpay.com/docs/pos/android-sdk/other-operations.md#fetch-payment-details).

## Transaction Status

To identify a successful transaction, in every payment mode, rely on the `status` field of the transaction (`txn.status`) in the payment response.

| Status | What it means |
| - | - |
| `AUTHORIZED` | The transaction was completed successfully. This is final: your app doesn't need to capture it. The money settles to the merchant when the batch settles; until then, the payment can be voided ([Void or Refund a Payment](https://razorpay.com/docs/pos/android-sdk/other-operations.md#void-or-refund-a-payment)). |
| `FAILED` | The transaction was not completed. No money is deducted. |
| `VOIDED` | The transaction was authorized and has since been voided. |
| `REFUNDED` | The transaction was completed and then refunded. |
| `REVERSED` | The transaction was authorized but couldn't complete, for example because of a timeout or because the response didn't reach the device. It is reversed automatically, and the customer's money is returned. |

> [!NOTE]
>
> A QR code is valid for about 6 minutes by default; the expiry can be configured for your account. An unpaid QR that expires is reported as `FAILED`.

## Handle Failures

Payment failures are of three types:

| Type | Error codes | What to do |
| - | - | - |
| Input validation failures | `RZPCLI_…` | Fix during development. They come from an incorrect SDK setup, wrong input, or an API you are not authorised to call. |
| Server failures | `RZP_…` | Caused by the configuration of your account, an error from the payment gateway, bank or wallet, or a failure to reach them. Show the message to the user in a dialog or toast: it says what happened and what the user can do. |
| Anomalies | `RZPCLI_323009`, `RZPCLI_323037` | The payment was started but its result is unknown. Do not charge again: check the payment first (see [Check for an Incomplete Payment](https://razorpay.com/docs/pos/android-sdk/other-operations.md#check-for-an-incomplete-payment) and [Fetch Payment Details](https://razorpay.com/docs/pos/android-sdk/other-operations.md#fetch-payment-details)). |

### What to Do for Each Result

| Result in `onActivityResult` | What to do |
| - | - |
| `RESULT_OK` | Read the payment details (transaction ID, auth code, RRN) and check that the reference matches the order you sent. Then complete the order. |
| `RESULT_CANCELED` with `RZPCLI_323009` | Call [Check for an Incomplete Payment](https://razorpay.com/docs/pos/android-sdk/other-operations.md#check-for-an-incomplete-payment) to get the payment. |
| `RESULT_CANCELED` with `RZPCLI_323037` | Call [Fetch Payment Details](https://razorpay.com/docs/pos/android-sdk/other-operations.md#fetch-payment-details) to get the payment. |
| `RESULT_CANCELED` with `OPERATION_ABORTED` | The cashier or customer cancelled the payment on the Razorpay POS App screen, or pressed Back (message: *User aborted operation*). Start a new payment if the customer still wants to pay. |
| `RESULT_CANCELED` with any other code | Show the error to the user, who can retry the payment. |
| Any other result code | Call [Check for an Incomplete Payment](https://razorpay.com/docs/pos/android-sdk/other-operations.md#check-for-an-incomplete-payment) to get the payment. |

After [Check for an Incomplete Payment](https://razorpay.com/docs/pos/android-sdk/other-operations.md#check-for-an-incomplete-payment) or [Fetch Payment Details](https://razorpay.com/docs/pos/android-sdk/other-operations.md#fetch-payment-details), complete the order only if the payment's `status` is `AUTHORIZED`. Otherwise show the error to the user, who can retry the payment.

> [!NOTE]
>
> **Timeout**
>
> A payment that waits on the Razorpay POS App, for example for the customer's card, times out after 5 minutes.

### Input Validation Failure

```json theme={null}
{
    "status": "fail",
    "error": {
        "code": "RZPCLI_323007",
        "message": "Mandatory parameters are missing"
    }
}
```

| Error code | Error message |
| - | - |
| `RZPCLI_323003` | Service app installation was cancelled |
| `RZPCLI_323006` | Device not initialized, call INITIALIZE API |
| `RZPCLI_323007` | Mandatory parameters are missing |
| `RZPCLI_323016` | Please fill the amount |
| `RZPCLI_323026` | Please fill the mobile number |
| `RZPCLI_323027` | Please fill the transaction id |
| `RZPCLI_323024` | Email is invalid |

### Server Failure

```json theme={null}
{
    "status": "fail",
    "error": {
        "code": "RZP_1000008",
        "message": "Expired Card / Invalid Expiration Date. Please use a valid card."
    }
}
```

### Anomaly

| Error code | Error message |
| - | - |
| `RZPCLI_323009` | Error occurred during TAKE PAYMENT |
| `RZPCLI_323037` | Error occurred during payment. Call get transaction detail |

### Common Errors

The errors you are most likely to see during transactions:

| Error code | Message |
| - | - |
| `RZP_1000003` | Card Declined. Please try again. If the problem persists, please try another card or contact card issuer. The bank that has issued this card has DECLINED the transaction and has not approved the transaction. |
| `RZP_1000013` | Invalid PIN. Please try again. |
| `RZP_1000001` | Payment Failed. Please try again. If the problem persists, please try another card or contact card issuer. |
| `RZP_0000130` | Operation Failed. New Keys are required by the device. Please prepare the device and try again. |
| `RZP_0000089` | Processing Failed. We were unable to get information from card. Please try again. If the problem persists, try a different card or call Razorpay POS support. |
| `RZP_1000008` | Expired Card / Invalid Expiration Date. Please use a valid card. |
