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

# Accept Payments

> Accept card, UPI, remote, QR, wallet, cash and cheque payments with the Universal Pay API and payment-mode APIs of the Razorpay POS Android SDK.

Available in
🇮🇳 India

Use the Universal Pay API to offer every enabled payment mode, or call the API for one payment mode.

## Universal Pay API

The universal Pay API offers every payment mode that is enabled for the merchant through a single API call, so you do not need to call a separate method for each mode (such as card, remote pay or QR).

The request, its fields and the response structure follow. How to read the result and handle a failed payment is in [Response in Your App](https://razorpay.com/docs/pos/android-sdk/payment-result.md#response-in-your-app) and [Handle Failures](https://razorpay.com/docs/pos/android-sdk/payment-result.md#handle-failures).

### Request

```java theme={null}
private static final int REQUEST_CODE_PAY = 10015;

// References
JSONObject jsonReferences = new JSONObject();
jsonReferences.put("reference1", "aaaaa");
jsonReferences.put("reference2", "bbbbb");
jsonReferences.put("reference3", "ccccc");

JSONArray additionalReferences = new JSONArray();
additionalReferences.put("addRef_xx1");
additionalReferences.put("addRef_xx2");
jsonReferences.put("additionalReferences", additionalReferences);

// Customer
JSONObject jsonCustomer = new JSONObject();
jsonCustomer.put("name", "xyz");
jsonCustomer.put("mobileNo", "1234567890");
jsonCustomer.put("email", "abc@xyz.com");

// Optional parameters
JSONObject jsonOptions = new JSONObject();
jsonOptions.put("references", jsonReferences);
jsonOptions.put("customer", jsonCustomer);

// Request
JSONObject jsonRequest = new JSONObject();
jsonRequest.put("amount", 390.00);
jsonRequest.put("options", jsonOptions);

RazorpayAPI.pay(this, REQUEST_CODE_PAY, jsonRequest);
```

### Sample Request

```json theme={null}
{
    "amount": 390.0,
    "options": {
        "references": {
            "reference1": "aaaaa",
            "reference2": "bbbbb",
            "reference3": "ccccc",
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
    }
}
```

### Request Fields

| Field | Required | Description |
| - | - | - |
| `amount` | Yes | The amount to collect from the customer, in rupees (for example 390.00 for ₹390), not paise. Send it as a number with up to two decimal places. |
| `options.references.reference1` | No | Primary reference, such as an order, invoice or receipt number. Make it unique for each payment: it is how you look the payment up later. |
| `options.references.reference2` to `reference7` | No | Further references. Up to seven references in total. Each reference is limited to 56 characters. |
| `options.references.additionalReferences` | No | An array for extra context, such as the items in the order, the store location or the type of item. |
| `options.customer` | No | Customer `name`, `mobileNo` and `email`. They are recorded with the payment and used to send e-receipts. |

### Response Structure

> [!NOTE]
>
> A payment is successful only when `status` is `success` and `result.txn.status` is `AUTHORIZED`. Use `result.txn.txnId` to identify the payment. Other fields may or may not be present, depending on the payment mode and other conditions.

The response depends on the payment mode the customer chose. The sample below shows its structure. The complete response of each payment mode, with every field, is in the section of that payment mode ([Card Payment API](https://razorpay.com/docs/pos/android-sdk/accept-payments.md#card-payment-api) to [Cheque Payment](https://razorpay.com/docs/pos/android-sdk/accept-payments.md#cheque-payment)). For a card payment, the `card` object has the same fields as `cardDetails` in the [Card Payment API](https://razorpay.com/docs/pos/android-sdk/accept-payments.md#card-payment-api) response.

```json theme={null}
{
    "status": "success",
    "error": "",
    "result": {
        "txn": {
            "transaction details: see the section of the payment mode"
        },
        "references": {
            "external references, if available"
        },
        "cheque": {
            "cheque payments only: as in Cheque Payment"
        },
        "customer": {
            "customer details"
        },
        "receipt": {
            "receipt information"
        },
        "upi": {
            "UPI payments only: see UPI Payment"
        },
        "card": {
            "card payments only: same fields as cardDetails in Card Payment API"
        }
    }
}
```

## Card Payment API

In addition to the Pay API, the Card Payment API is available for card payments.

The request fields and samples follow. How to read the result is in [Response in Your App](https://razorpay.com/docs/pos/android-sdk/payment-result.md#response-in-your-app).

### Request Fields

| Field | Required | Description |
| - | - | - |
| `mode` | Yes | The type of card transaction: `SALE`, `CASHBACK` or `CASH@POS`. |
| `amount` | Yes | The amount to charge, in rupees. |
| `options.amountCashback` | No | Cashback amount. Must be 0 for a `SALE`. |
| `options.amountTip` | No | Tip amount. |
| `options.references`, `options.customer` | No | As for the [Pay API](https://razorpay.com/docs/pos/android-sdk/accept-payments.md#universal-pay-api). |
| `options.payToAccount` | No | An account label provided by Razorpay POS, to collect into a specific account. |

### Sample Request

```json theme={null}
{
    "amount": 123.00,
    "options": {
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

### Sample Response

> [!NOTE]
>
> A payment is successful only when `status` is `success` and `result.txn.status` is `AUTHORIZED`. Use `result.txn.txnId` to identify the payment. Other fields may or may not be present, depending on the payment mode and other conditions.

```json theme={null}
{
    "status": "success",
    "error": "",
    "result": {
        "txn": {
            "txnId": "pay_Ab12Cd34Ef56Gh",
            "cardType": "MasterCard",
            "cardLastFourDigit": "9533",
            "cardTxnTypeDesc": "EMV with PIN",
            "voidable": "true",
            "refundable": "false",
            "onlineRefundable": "false",
            "txnDate": "1575050130000",
            "amount": "123",
            "amountOriginal": "123",
            "amountCashBack": "0",
            "amountAdditional": "0",
            "additionalAmount": "0",
            "currencyCode": "INR",
            "paymentMode": "CARD",
            "authCode": "D30438",
            "deviceSerial": "6B404948",
            "mid": "103049534982345",
            "tid": "33212345",
            "emiId": "",
            "signReqd": "true",
            "status": "AUTHORIZED",
            "txnType": "CHARGE",
            "emiDetails": "",
            "acquirerCode": "HDFC",
            "issuerCode": "ICICI",
            "emiInterestRate": "",
            "emiStatus": "",
            "emiTerm": "",
            "totalPayBack": "",
            "totalCashBack": "",
            "serviceFeeAmount": "",
            "settlementStatus": "PENDING",
            "postingDate": "1575050130000",
            "rrNumber": "RRC460F65FBAD3",
            "invoiceNumber": "30",
            "pgInvoiceNumber": "30",
            "batchNumber": "9"
        },
        "references": {
            "reference1": "1234",
            "additionalReferences": [
                "addRef_xx1",
                "addRef_xx2"
            ]
        },
        "cardDetails": {
            "maskedCardNo": "453960XXXXXX9533",
            "cardBrand": "MASTER_CARD",
            "cardType": "CREDIT",
            "cardIssuer": "ICICI",
            "nameOnCard": "XYZ"
        },
        "merchant": {
            "merchantName": "XYZ Corporation",
            "merchantCode": "XYZ_CORP"
        },
        "customer": {
            "name": "xyz",
            "mobileNo": "1234567890",
            "email": "abc@xyz.com"
        },
        "receipt": {
            "receiptDate": "2019-11-29T17:55:30+0530",
            "receiptUrl": "https://api.razorpay.com/v1/payments/<PAYMENT_ID>/chargeslip/<HASH>"
        }
    }
}
```

> [!NOTE]
>
> Contactless card payments return `authCode` `N/A`. `issuerCode` can be `NONE`. If you do not send customer details, `customer.name` contains the name on the card.

## UPI Payment

Takes a UPI payment. Send the payer's VPA in the `upi` object.

### Sample Request

```json theme={null}
{
    "amount": 123.00,
    "options": {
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
    "upi": {
        "payerVPA": "xyz@upi"
    }
}
```

```java theme={null}
RazorpayAPI.upiTransaction(this, REQUEST_CODE_UPI, jsonRequest);
```

> [!NOTE]
>
> Send the `upi` object at the top level of the request, as shown, not inside `options`.

### Sample Response

> [!NOTE]
>
> A payment is successful only when `status` is `success` and `result.txn.status` is `AUTHORIZED`. Use `result.txn.txnId` to identify the payment. Other fields may or may not be present, depending on the payment mode and other conditions.

```json theme={null}
{
    "error": "",
    "status": "success",
    "result": {
        "txn": {
            "txnId": "pay_Ij78Kl90Mn12Op",
            "voidable": "false",
            "refundable": "true",
            "amount": "123",
            "amountOriginal": "123",
            "currencyCode": "INR",
            "paymentMode": "UPI",
            "authCode": "NA",
            "deviceSerial": "",
            "mid": "103049534982345",
            "tid": "33212345",
            "signReqd": "false",
            "status": "AUTHORIZED",
            "txnType": "CHARGE",
            "settlementStatus": "SETTLED",
            "rrNumber": "1677340000"
        },
        "references": {
            "reference1": "1234"
        },
        "receipt": {
            "receiptDate": "2018-12-12T12:43:13+0530",
            "receiptUrl": "https://api.razorpay.com/v1/payments/<PAYMENT_ID>/chargeslip/<HASH>"
        }
    }
}
```

## Remote Payment

Sends the customer an SMS with a payment link, so that the customer can pay through the link. Send the customer's `mobileNo`.

The SDK waits until the payment link reaches a final state, for example paid or expired, and only then returns the result to your app.

### Sample Request

```json theme={null}
{
    "amount": 123.00,
    "options": {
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
    }
}
```

```java theme={null}
RazorpayAPI.remotePayment(this, REQUEST_CODE_REMOTE_PAY, jsonRequest);
```

### Sample Response

> [!NOTE]
>
> A payment is successful only when `status` is `success` and `result.txn.status` is `AUTHORIZED`. Use `result.txn.txnId` to identify the payment. Other fields may or may not be present, depending on the payment mode and other conditions.

```json theme={null}
{
    "error": "",
    "status": "success",
    "result": {
        "txn": {
            "txnId": "181212072035471E020064191",
            "txnDate": "1544619035000",
            "amount": "123",
            "amountOriginal": "123",
            "amountCashBack": "",
            "amountAdditional": "",
            "currencyCode": "INR",
            "paymentMode": "CNP",
            "authCode": "350572110",
            "deviceSerial": "",
            "mid": "",
            "tid": "",
            "emiId": "",
            "signReqd": "false",
            "status": "AUTHORIZED",
            "txnType": "REMOTE_PAY",
            "settlementStatus": "SETTLED",
            "postingDate": "1544619035000",
            "rrNumber": "117538341",
            "invoiceNumber": "",
            "pgInvoiceNumber": "",
            "batchNumber": ""
        },
        "customer": {
            "name": "xyz",
            "mobileNo": "1234567890",
            "email": "abc@xyz.com"
        },
        "receipt": {
            "receiptDate": "2018-12-12T12:50:36+0530",
            "receiptUrl": "<RECEIPT_URL>"
        },
        "references": {
            "reference1": "1234",
            "additionalReferences": [
                "addRef_xx1",
                "addRef_xx2"
            ]
        },
        "cardDetails": {
            "maskedCardNo": "",
            "cardBrand": "",
            "cardType": "",
            "cardIssuer": ""
        }
    }
}
```

## QR Code Payment

Takes a payment by QR code. The response follows the structure below; each quoted sentence stands for the fields of that object.

### Sample Request

```json theme={null}
{
    "amount": 123.00,
    "options": {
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
    }
}
```

```java theme={null}
RazorpayAPI.qrCodeTransaction(this, REQUEST_CODE_QR_CODE_TXN, jsonRequest);
```

### Sample Response

> [!NOTE]
>
> A payment is successful only when `status` is `success` and `result.txn.status` is `AUTHORIZED`. Use `result.txn.txnId` to identify the payment. Other fields may or may not be present, depending on the payment mode and other conditions.

```json theme={null}
{
    "status": "success",
    "error": "",
    "result": {
        "txn": {
            "transaction details"
        },
        "references": {
            "External references, if available"
        },
        "merchant": {
            "merchant details"
        },
        "receipt": {
            "receipt information"
        }
    }
}
```

> [!NOTE]
>
> A Bharat QR paid from a UPI app returns `paymentMode` `UPI`.

## Wallet Payment

Takes a wallet payment. The response follows the structure below; each quoted sentence stands for the fields of that object.

### Sample Request

```json theme={null}
{
    "amount": 123.00,
    "options": {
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
    }
}
```

```java theme={null}
RazorpayAPI.walletTransaction(this, REQUEST_CODE_WALLET_TXN, jsonRequest);
```

### Sample Response

> [!NOTE]
>
> A payment is successful only when `status` is `success` and `result.txn.status` is `AUTHORIZED`. Use `result.txn.txnId` to identify the payment. Other fields may or may not be present, depending on the payment mode and other conditions.

```json theme={null}
{
    "status": "success",
    "error": "",
    "result": {
        "txn": {
            "transaction object"
        },
        "customer": {
            "customer object"
        },
        "receipt": {
            "receipt object"
        },
        "merchant": {
            "merchant information"
        },
        "wallet": {
            "wallet details"
        },
        "references":{
            "reference details, if available"
        }
    }
}
```

## Cash Payment

Records a cash payment.

### Sample Request

```json theme={null}
{
    "amount": 123.00,
    "options": {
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
    }
}
```

```java theme={null}
RazorpayAPI.cashTransaction(this, REQUEST_CODE_CASH_TXN, jsonRequest);
```

### Sample Response

> [!NOTE]
>
> A payment is successful only when `status` is `success` and `result.txn.status` is `AUTHORIZED`. Use `result.txn.txnId` to identify the payment. Other fields may or may not be present, depending on the payment mode and other conditions.

```json theme={null}
{
    "error": "",
    "status": "success",
    "result": {
        "txn": {
            "txnId": "181212065513125E010066101",
            "txnDate": "1544617513000",
            "amount": "123",
            "amountOriginal": "123",
            "amountCashBack": "",
            "amountAdditional": "",
            "currencyCode": "INR",
            "paymentMode": "CASH",
            "authCode": "",
            "deviceSerial": "",
            "mid": "",
            "tid": "",
            "emiId": "",
            "signReqd": "false",
            "status": "AUTHORIZED",
            "txnType": "CHARGE",
            "settlementStatus": "SETTLED",
            "postingDate": "1544617513000",
            "rrNumber": "",
            "invoiceNumber": "",
            "pgInvoiceNumber": "",
            "batchNumber": ""
        },
        "customer": {
            "name": "xyz",
            "mobileNo": "1234567890",
            "email": "abc@xyz.com"
        },
        "receipt": {
            "receiptDate": "2018-12-12T12:25:13+0530",
            "receiptUrl": "<RECEIPT_URL>"
        },
        "references": {
            "reference1": "1234",
            "additionalReferences": [
                "addRef_xx1",
                "addRef_xx2"
            ]
        },
        "cheque": "",
        "cardDetails": "",
        "upi": ""
    }
}
```

## Cheque Payment

Records a payment by cheque, with the cheque details.

### Sample Request

```json theme={null}
{
    "amount": 123.00,
    "options": {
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
    "cheque": {
        "chequeNumber": "123456",
        "bankCode": "icic0000234",
        "bankName": "xyz bank",
        "bankAccountNo": "1234567890",
        "chequeDate": "2019-01-01"
    }
}
```

```java theme={null}
RazorpayAPI.chequeTransaction(this, REQUEST_CODE_CHEQUE_TXN, jsonRequest);
```

> [!NOTE]
>
> Send the `cheque` object at the top level of the request, as shown, not inside `options`. `chequeDate` is in the format `YYYY-MM-DD`.

### Sample Response

> [!NOTE]
>
> A payment is successful only when `status` is `success` and `result.txn.status` is `AUTHORIZED`. Use `result.txn.txnId` to identify the payment. Other fields may or may not be present, depending on the payment mode and other conditions.

```json theme={null}
{
    "error": "",
    "status": "success",
    "result": {
        "txn": {
            "txnId": "181212065513125E010066101",
            "txnDate": "1544617513000",
            "amount": "123",
            "amountOriginal": "123",
            "amountCashBack": "",
            "amountAdditional": "",
            "currencyCode": "INR",
            "paymentMode": "CHEQUE",
            "authCode": "",
            "deviceSerial": "",
            "mid": "",
            "tid": "",
            "emiId": "",
            "signReqd": "false",
            "status": "AUTHORIZED",
            "txnType": "CHARGE",
            "settlementStatus": "SETTLED",
            "postingDate": "1544617513000",
            "rrNumber": "",
            "invoiceNumber": "",
            "pgInvoiceNumber": "",
            "batchNumber": ""
        },
        "customer": {
            "name": "xyz",
            "mobileNo": "1234567890",
            "email": "abc@xyz.com"
        },
        "receipt": {
            "receiptDate": "2018-12-12T12:25:13+0530",
            "receiptUrl": "<RECEIPT_URL>"
        },
        "references": {
            "reference1": "1234",
            "additionalReferences": [
                "addRef_xx1",
                "addRef_xx2"
            ]
        },
        "cheque": {
            "chequeNumber": "123456",
            "bankCode": "ICIC0000298",
            "bankName": "xyz bank",
            "bankAccountNo": "1234567890",
            "chequeDate": "2019-01-01"
        },
        "cardDetails": "",
        "upi": ""
    }
}
```

## Payment Request Rules

The server checks every payment request against these rules. A request that breaks one fails with the error shown (see [Error Codes](https://razorpay.com/docs/pos/android-sdk/error-codes.md)).

| Rule | Applies to | Error code |
| - | - | - |
| The amount must be within the per-payment limits of your account. | All payments | `RZP_0000050`, `RZP_0000162` |
| The number of payments and their total amount per day are limited. | All payments | `RZP_0000051`, `RZP_0000052` |
| The currency must be INR. | `currencyCode` in [Request](https://razorpay.com/docs/pos/android-sdk/set-up.md#request) | `RZP_0000097`, `RZP_1000019` |
| A payment with the same reference and amount as an earlier payment is rejected as a duplicate, whatever the status of the earlier payment, including a failed one. To retry a declined payment for the same order, send a new `reference1` for each attempt and keep your order ID in `reference2`. | `references.reference1` | `RZP_0000033` |
| References must not contain unsupported characters. The error names the character. | `references` | `RZP_0000037` |
| A second payment of the same amount with the same card is blocked for a set time. | Card payments | `RZP_0000084` |
| The customer's mobile number must have fewer than 13 digits, and the email address must be valid. | `customer` | `RZP_0000010`, `RZP_0000006` |
| Tip must be enabled for your account and is capped. | `amountTip` | `RZP_0000048`, `RZP_0000047` |
| Cashback must be enabled for your account, more than 0 and within the configured maximum. | `amountCashback` | `RZP_0000166`, `RZP_0000158`, `RZP_0000163` |
| Cash and cheque payments must be enabled for your account. | [Cash Payment](https://razorpay.com/docs/pos/android-sdk/accept-payments.md#cash-payment), [Cheque Payment](https://razorpay.com/docs/pos/android-sdk/accept-payments.md#cheque-payment) | `RZP_0000168`, `RZP_0000169` |
| A cheque payment needs the bank code, cheque number and cheque date. | `cheque` | `RZP_0000170` |
