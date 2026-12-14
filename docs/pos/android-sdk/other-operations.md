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

# Other Operations

> Check incomplete payments, void or refund, fetch payment details and history, send and print receipts with the Razorpay POS Android SDK.

Available in
🇮🇳 India

APIs for other payment-related operations, after or around a payment.

## Check for an Incomplete Payment

Checks whether the user has a payment that was started but never completed. If it finds one, the Razorpay POS App tells the user about the status of that payment; if the payment succeeded, the API returns all its details.

A response may not reach your app because of a timeout on the device, a network outage after the request went through, any other condition that stops the device from receiving the response, because the user pressed Back after the payment had reached the server, or because your app or the Razorpay POS App crashed or was closed. In these cases the Razorpay POS App shows **Response Not Received** and offers **Retrieve Transaction**. If the payment succeeded, the user completes it in the normal flow (including the customer's signature); if it failed, the user is told and can retry.

> [!NOTE]
>
> **Recommendation**
>
> Call this API at suitable points in your app: at login, at app launch, and, if cash is handled outside Razorpay POS, when the user chooses cash. An incomplete payment is otherwise detected only when another SDK API is called.

The call has no request parameters:

```java theme={null}
RazorpayAPI.checkForIncompleteTransaction(this, REQUEST_CODE_CHECK_INCOMPLETE_TXN);
```

The response has the same structure as the [Pay API](https://razorpay.com/docs/pos/android-sdk/accept-payments.md#universal-pay-api) response; for a card payment it is as shown in [Card Payment API](https://razorpay.com/docs/pos/android-sdk/accept-payments.md#card-payment-api).

> [!NOTE]
>
> The receipt fields of a payment returned by this API are empty. A reversed payment is returned as a failure, with the error `invalid_argument`.

## Void or Refund a Payment

Cancels a payment before it is settled, for example when the customer returns the items on the same day. Once settlement has started, a void does not work: refund the payment instead (see [Refund a Payment](https://razorpay.com/docs/pos/android-sdk/other-operations.md#refund-a-payment) below). Pass the transaction ID (`txnId`) of the payment.

```java theme={null}
RazorpayAPI.voidTransaction(this, REQUEST_CODE_VOID, "<TXN_ID>");
```

### Sample Response

```json theme={null}
{
    "error": "",
    "status": "success",
    "result": {
        "message": "Transaction voided."
    }
}
```

> [!NOTE]
>
> A void can return the error `incorrect_request` even though the payment was voided. Before you retry, check the payment with [Fetch Payment Details](https://razorpay.com/docs/pos/android-sdk/other-operations.md#fetch-payment-details) or [Fetch Payment History](https://razorpay.com/docs/pos/android-sdk/other-operations.md#fetch-payment-history). Voiding a payment that is already voided returns `incorrect_request`.

### Refund a Payment

After the batch has settled, a void no longer works: refund the payment instead. Refunds work for card and UPI payments. Pass the payment's `txnId` (the `pay_…` ID) and the amount to refund, in rupees.

* **Full or partial.** An amount less than the refundable amount is a partial refund. A payment can take several partial refunds until nothing is left to refund.
* **Check first.** Fetch the payment with [Fetch Payment Details](https://razorpay.com/docs/pos/android-sdk/other-operations.md#fetch-payment-details) and refund only when `refundable` is `true`.
* **Cashier confirms.** The Razorpay POS App shows the refund on the device for the cashier to confirm. If the cashier cancels, the SDK returns `RESULT_CANCELED`.

### Sample Request

```json theme={null}
{
    "txnId": "<TXN_ID>",
    "amount": 50.00
}
```

```java theme={null}
RazorpayAPI.refundTransaction(this, REQUEST_CODE_REFUND, jsonRequest);
```

### Response

When the refund succeeds, `status` is `success` and `result.txn` carries the refund outcome. The values are strings. The other objects in `result` (`customer`, `receipt`, `references`, `card`) and the other `txn` fields are empty for a refund.

| Field in `result.txn` | Description |
| - | - |
| `txnId` | The payment you refunded (its `pay_…` ID). |
| `amount` | The amount refunded by this request. |
| `status` | The payment's status after the refund. A fully refunded payment is `REFUNDED` (see [Transaction Status](https://razorpay.com/docs/pos/android-sdk/payment-result.md#transaction-status)). |
| `refundable` | `"true"` if more of the payment can still be refunded. |
| `settlementStatus` | The settlement status of the payment. |

### Failures

| Error code | Message | What to do |
| - | - | - |
| `USER_CANCELLED` | refund cancelled or failed | The cashier cancelled the refund on the Razorpay POS App, or the refund failed. Fetch the payment with [Fetch Payment Details](https://razorpay.com/docs/pos/android-sdk/other-operations.md#fetch-payment-details) before you try again. |
| `TXN_NOT_FOUND` | Transaction not found | Check the `txnId`: send the `pay_…` ID returned by the payment. |
| `RZPCLI_323007` | Mandatory parameters are missing | Send both `txnId` and `amount`. |

## Fetch Payment Details

Retrieves a payment by its reference, for example to check or show the payment details. Pass the `reference1` you sent with the payment, as the item of `options.references.additionalReferences`.

### Sample Request

```json theme={null}
{
    "options": {
        "references": {
            "additionalReferences": [
                "<YOUR_REFERENCE1>"
            ]
        }
    }
}
```

```java theme={null}
RazorpayAPI.getTransaction(this, REQUEST_CODE_GET_TXN, jsonRequest);
```

### Sample Response

`data` is an array because there can be more than one payment for the same reference. Each object has the same fields as in the response of its payment mode ([Card Payment API](https://razorpay.com/docs/pos/android-sdk/accept-payments.md#card-payment-api) to [Cheque Payment](https://razorpay.com/docs/pos/android-sdk/accept-payments.md#cheque-payment)).

```json theme={null}
{
    "status": "success",
    "error": "",
    "result": {
        "data": [{
                "txn": {
                    "transaction details"
                },
                "references": {
                    "External references, if available"
                },
                "cheque": {
                    "cheque details, if applicable"
                },
                "card": {
                    "card payments only: same fields as cardDetails in Card Payment API"
                },
                "merchant": {
                    "merchant details"
                },
                "customer": {
                    "customer details, if available"
                },
                "receipt": {
                    "receipt information"
                },
                "wallet": {
                    "wallet details, if applicable"
                }
        }]
    }
}
```

> [!NOTE]
>
> Payment details and payment history ([Fetch Payment History](https://razorpay.com/docs/pos/android-sdk/other-operations.md#fetch-payment-history)) list card, UPI and QR payments under a Razorpay POS transaction ID, which is different from the `pay_…` ID returned by the payment. Find a payment by the `reference1` you sent, as above, and store the `pay_…` ID from the payment response: void ([Void or Refund a Payment](https://razorpay.com/docs/pos/android-sdk/other-operations.md#void-or-refund-a-payment)), send receipt ([Send a Receipt](https://razorpay.com/docs/pos/android-sdk/other-operations.md#send-a-receipt)) and print ([Print the Payment Receipt](https://razorpay.com/docs/pos/android-sdk/other-operations.md#print-the-payment-receipt)) take the `pay_…` ID.

## Fetch Payment History

Returns the payments of a user for a date range, for example to show a list of transactions in your app.

| Field | Description |
| - | - |
| `agentName` | The user whose payments you want: the `userName` you sent to initialize. |
| `startDate` | First day of the search, in the format `YYYY-MM-DD`. |
| `endDate` | Last day of the search, in the format `YYYY-MM-DD`. |

### Sample Request

```json theme={null}
{
    "agentName": "<USER_NAME>",
    "startDate": "2018-05-03",
    "endDate": "2018-05-03"
}
```

```java theme={null}
RazorpayAPI.searchTransaction(this, REQUEST_CODE_SEARCH, jsonRequest);
```

### Sample Response

The response has the same structure as for [Fetch Payment Details](https://razorpay.com/docs/pos/android-sdk/other-operations.md#fetch-payment-details): a `data` array of the matching payments. As in [Fetch Payment Details](https://razorpay.com/docs/pos/android-sdk/other-operations.md#fetch-payment-details), card, UPI and QR payments are listed under their Razorpay POS transaction ID.

## Send a Receipt

Sends the e-receipt of a completed payment by SMS or email, for example to resend a receipt or when your app collects the customer details after the payment. You can also send the customer details with the payment request itself.

### Sample Request

```json theme={null}
{
    "mobileNo": "1234567890",
    "email": "abc@xyz.com",
    "txnId": "<TXN_ID>"
}
```

```java theme={null}
RazorpayAPI.sendReceipt(this, REQUEST_CODE_SEND_RECEIPT, jsonRequest);
```

### Sample Response

```json theme={null}
{
    "error": "",
    "status": "success",
    "result": {
        "message": "Transaction Receipt sent successfully"
    }
}
```

> [!NOTE]
>
> The receipt is sent by SMS to `mobileNo`. It is also sent by email to `email` when email receipts are enabled for the merchant account; ask Razorpay POS to enable them.

## Print the Payment Receipt

On terminals with a built-in printer (see the supported terminals in [Requirements](https://razorpay.com/docs/pos/android-sdk#requirements)), prints the Razorpay charge slip of a payment. Pass the transaction ID. To print your own receipt or invoice, see [Print Custom Receipts](https://razorpay.com/docs/pos/android-sdk/other-operations.md#print-custom-receipts).

> [!NOTE]
>
> The Razorpay POS App prints the charge slip, which is the payment receipt, so your app doesn't build it. Use this API to print it again. Your app's own bills, invoices and other receipts are printed with [Print Custom Receipts](https://razorpay.com/docs/pos/android-sdk/other-operations.md#print-custom-receipts), in addition to the charge slip.

```java theme={null}
RazorpayAPI.printReceipt(this, REQUEST_CODE_PRINT_RECEIPT, "<TXN_ID>");
```

### Sample Response

```json theme={null}
{
    "error": "",
    "status": "success",
    "result": {
        "success": true
    }
}
```

## Close the SDK

Exits the SDK: it clears the configuration set by initialize, closes the connection to the Razorpay POS server, releases the device and exits gracefully. It is the reverse of [initialize](https://razorpay.com/docs/pos/android-sdk/set-up.md#initialize-the-sdk) and the last call to make.

> [!NOTE]
>
> **Recommendation**
>
> Call it before the user logs out of your app or before the app exits. It is optional, but after it you must call initialize again before any other call.

```java theme={null}
RazorpayAPI.close(this, REQUEST_CODE_CLOSE);
```

### Sample Response

```json theme={null}
{
    "error": "",
    "status": "success",
    "result": {
        "message": "User logged out successfully"
    }
}
```

## Service Fee

A convenience fee can be charged to the merchant (the usual case, where the merchant pays the merchant discount rate, MDR, to the bank) or to the customer. When the customer pays the fee, Razorpay POS adds it to the transaction amount as agreed with the merchant. Show two buttons in your app, one for debit card and one for credit card, and send `paymentBy` in `options` with the value `CREDIT`, `DEBIT` or `ANY`.

A fee paid by the customer must first be set up on your merchant account by Razorpay POS: sending `paymentBy` alone adds no fee. Razorpay POS calculates the fee and the amount shown to the customer.

### Sample Request

```json theme={null}
{
    "amount": 123.00,
    "options": {
        "paymentBy": "CREDIT",
        "amountCashback": 0,
        "amountTip": 0,
        "references": {
            "reference1": "1234",
            "additionalReferences": [
                "addRef_xx1",
                "addRef_xx2"
            ]
        },
        "customer": {
            "name": "xyz",
            "mobileNo": "1234567890",
            "email": "abc@xyz.com"
        }
    },
    "mode": "SALE"
}
```

```java theme={null}
RazorpayAPI.cardTransaction(this, REQUEST_CODE_SALE_TXN, jsonRequest);
```

The response is the same as for a [card payment](https://razorpay.com/docs/pos/android-sdk/accept-payments.md#card-payment-api).

## Meal Cards

To accept meal cards (such as Pluxee, formerly Sodexo), send `itemType` inside `options.appData` of the card payment request: `MEAL` allows a meal card payment, `NON_MEAL` does not. If you do not send `itemType`, no restriction is applied.

### Sample Request

```json theme={null}
{
    "amount": 100.0,
    "mode": "SALE",
    "options": {
        "references": {
            "reference1": "Bill No123",
            "additionalReferences": [
                "addRef_xx1",
                "addRef_xx2"
            ]
        },
        "customer": {
            "mobileNo": "9999999999",
            "email": "customer@xyz.com"
        },
        "appData": {
            "itemType": "MEAL"
        }
    }
}
```

```java theme={null}
RazorpayAPI.cardTransaction(this, REQUEST_CODE_SALE_TXN, jsonRequest);
```

The response is the same as for a [card payment](https://razorpay.com/docs/pos/android-sdk/accept-payments.md#card-payment-api).

## Print Custom Receipts

The custom print SDK prints bills, invoices and receipts in any format and layout, in addition to the charge slip.

To print a custom receipt, lay out the details in XML, generate a bitmap of the layout and print it with `printBitmap`. The sample code is below.

Lay out the receipt for 58 mm paper, and keep the bitmap within the printer width. For device-specific values, contact Razorpay POS.

Sample code for bitmap printing:

```java theme={null}
JSONObject jsonRequest = new JSONObject();
JSONObject jsonImageObj = new JSONObject();
try {
    // Draw the laid-out receipt view into a bitmap
    Bitmap bmap = Bitmap.createBitmap(img.getWidth(), img.getHeight(), Bitmap.Config.ARGB_8888);
    Canvas canvas = new Canvas(bmap);
    canvas.drawColor(Color.WHITE);
    img.draw(canvas);
    ByteArrayOutputStream out = new ByteArrayOutputStream();
    bmap.compress(Bitmap.CompressFormat.JPEG, 100, out);
    String encodedImageData = Base64.encodeToString(out.toByteArray(), Base64.DEFAULT);
    // Building Image Object
    jsonImageObj.put("imageData", encodedImageData); // Base64-encoded image
    jsonImageObj.put("imageType", "JPEG");           // JPEG or PNG
    jsonRequest.put("image", jsonImageObj);
    RazorpayAPI.printBitmap(this, REQUEST_CODE_PRINT_BITMAP, jsonRequest);
} catch (JSONException e) {
    e.printStackTrace();
}
```

### Sample Response

```json theme={null}
{
    "error": "",
    "status": "success",
    "result": {
        "success": true
    }
}
```
