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

# About POS Android SDK

> Accept card, UPI, QR and other digital payments from your Android business app on Razorpay POS devices using the Razorpay POS Android SDK.

Available in
🇮🇳 India

This guide explains how to add Razorpay POS payment acceptance to your existing Android app, from testing in the EXT-DEV environment to going live.

## What the SDK Does

The Razorpay POS Android SDK lets your Android app take card, UPI, QR and other digital payments on a Razorpay POS device. Your app calls an SDK API, for example from a **Pay** button, and the SDK hands the payment to the **Razorpay POS App** on the same device. The Razorpay POS App manages every interaction between the card, the device and the Razorpay POS server, and returns the result to your app.

Card data is read and processed only by the Razorpay POS App. Your app never receives full card numbers, the PIN or track data: payment responses carry only masked card details, such as the first six and last four digits of the card number.

> [!NOTE]
>
> **Choose Your Integration**
>
> Use this SDK when your app runs on the same Android device as the Razorpay POS App. If your app runs on another device, for example a billing system on a computer, a web app, or an app on an iPad or iPhone, use [Razorpay POS Bridge](https://razorpay.com/docs/pos/billing-integration) instead: it sends the payment to the Razorpay POS device over the cloud or a wired connection.

## Why Use the SDK

* **Keep your own app.** Your staff take payments from the app they already use for billing or checkout, without switching to a separate payment app.
* **Every payment mode through one API.** The Universal Pay API offers every payment mode enabled on your account, including modes enabled later.
* **No card handling in your app.** The Razorpay POS App reads the card and talks to the payment network, so card data never reaches your app.

## Requirements

| Requirement | Details |
| - | - |
| Android version | Android 5.0 (API level 21) or later |
| App type | Native Android app, written in Java or Kotlin. There is no iOS version, and no wrapper for React Native, Flutter or other cross-platform frameworks. |
| Device | One of these, with the Razorpay POS App installed: <ul><li>**A supported Android POS terminal:** PAX A910, A910S, A99, A920 Pro and A50D; Verifone X990; Aisino A80; Newland N-950 series; Landi Global P10 series; Morefun MF-919. Kozen and Urovo terminals are coming soon.</li><li>**An Android phone** paired with a Razorpay POS card reader for card payments.</li></ul>The Razorpay POS team installs the Razorpay POS App. On Razorpay POS terminals, the team also installs your app after reviewing it: share your APK with your Razorpay POS Solutions team. |
| Credentials | An app key and portal access for the EXT-DEV (External Dev) environment, for testing ([Get EXT-DEV Credentials](https://razorpay.com/docs/pos/android-sdk/set-up.md#get-ext-dev-credentials)); a production app key to go live ([Go Live](https://razorpay.com/docs/pos/android-sdk/go-live.md)) |
| Integration time | Typically 2–3 days |

## Integration at a Glance

| Step | What you do | Section |
| - | - | - |
| 1 | Get your app key and EXT-DEV portal access | [Get EXT-DEV Credentials](https://razorpay.com/docs/pos/android-sdk/set-up.md#get-ext-dev-credentials) |
| 2 | Add the SDK to your app, using the sample code | [Add the SDK to Your App](https://razorpay.com/docs/pos/android-sdk/set-up.md#add-the-sdk-to-your-app) |
| 3 | Call `initialize` after the user logs in | [Initialize the SDK](https://razorpay.com/docs/pos/android-sdk/set-up.md#initialize-the-sdk) |
| 4 | Start payments with the Pay API or a payment-mode API | [Accept Payments](https://razorpay.com/docs/pos/android-sdk/accept-payments.md) |
| 5 | Read the response and check the transaction status | [Handle the Payment Result](https://razorpay.com/docs/pos/android-sdk/payment-result.md) |
| 6 | Switch to production | [Go Live](https://razorpay.com/docs/pos/android-sdk/go-live.md) |

## How the SDK Works

The SDK does not talk to the card reader or the payment network itself: it works through the Razorpay POS App on the device.

### Architecture

* You include the SDK in your mobile app to collect digital payments.
* The SDK works through the Razorpay POS App on the device.
* The Razorpay POS team installs the Razorpay POS App on your devices, and installs your app on Razorpay POS terminals after reviewing it. If the Razorpay POS App is missing, SDK calls return the error `RZPCLI_323049`.
* The Razorpay POS App works with the card device (for card payments) and the Razorpay POS servers to finish processing the payment, and returns the final status to the SDK and your app.

```mermaid theme={null}
flowchart LR
    subgraph D["Android device"]
        M["Merchant app<br/>with the Razorpay POS SDK"]
        P["Razorpay POS App"]
    end
    S["Razorpay POS servers"]
    M -->|1| P
    P -->|2| S
    S -->|3| P
    P -->|4| M
```

1. The merchant app calls an SDK API, and the SDK opens the Razorpay POS App.
2. The Razorpay POS App processes the payment with the Razorpay POS servers, using the card device for card payments.
3. The Razorpay POS servers return the payment result to the Razorpay POS App.
4. The Razorpay POS App returns the result to the SDK, which delivers it to `onActivityResult` in the merchant app.

How to call the SDK and read its response is described in [Calling the SDK](https://razorpay.com/docs/pos/android-sdk#calling-the-sdk) and [Response in Your App](https://razorpay.com/docs/pos/android-sdk/payment-result.md#response-in-your-app).

### Payment Flow

The diagram below shows a complete payment, from a staff member signing in to the merchant app to the merchant server recording the payment.

```mermaid theme={null}
sequenceDiagram
    participant MS as Merchant server
    participant MA as Merchant app with the SDK
    participant PA as Razorpay POS App
    participant PS as Razorpay POS servers
    participant CN as Card network
    participant IB as Issuing bank
    Note over MA: 1. Staff member signs in, app calls initialize
    MS-->>MA: 2. Order details
    MA->>PA: 3. Payment request
    PA->>PS: Payment request
    PS->>CN: 4A. Authorization
    CN->>IB: 4B. Authentication
    PS-->>PA: 5. Payment result
    PA-->>MA: Payment result
    MA->>MS: 6. Payment details
```

1. A staff member signs in to the merchant app, and the merchant app calls `initialize`.
2. The merchant app fetches the order details from the merchant server.
3. The merchant app calls an SDK payment API. The SDK opens the Razorpay POS App, which sends the payment request to the Razorpay POS servers.
4. For a card payment, the card network authorizes the payment (4A) and the issuing bank authenticates and validates it (4B).
5. The payment result returns through the Razorpay POS servers and the Razorpay POS App to the merchant app.
6. The merchant app records the payment details on the merchant server and completes the order.

### Calling the SDK

Every SDK operation is a static method of the `RazorpayAPI` class (`com.eze.api.RazorpayAPI`). A call starts the operation for a result, in the same way as Android's `startActivityForResult`, and the result comes back to `onActivityResult` of the calling activity.

```java theme={null}
RazorpayAPI.pay(this, REQUEST_CODE_PAY, jsonRequest);
```

Each call takes these parameters:

| Parameter | Type | Description |
| - | - | - |
| Context | `Context` | The calling activity. The result is delivered to its `onActivityResult` method. |
| Request code | `int` | A code you choose for the operation. You receive it back in `onActivityResult`, so use a different code for each operation. |
| Request | `JSONObject` | The request details. The fields depend on the operation and are described in the section of each API. |

> [!NOTE]
>
> Pass an `Activity`. The SDK starts the operation with `startActivityForResult` on it, so any other `Context` throws a `ClassCastException`. The result always arrives in that activity's `onActivityResult`, which still works in AndroidX activities although AndroidX marks it deprecated. From a `Fragment`, pass `requireActivity()` and handle the result in the activity. The Activity Result API (`registerForActivityResult`) cannot receive SDK results.

How to read the result is described in [Response in Your App](https://razorpay.com/docs/pos/android-sdk/payment-result.md#response-in-your-app).
