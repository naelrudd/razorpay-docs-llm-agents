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

# Set Up the POS Android SDK

> Get EXT-DEV credentials, add the Razorpay POS Android SDK to your Android app and initialize it before you accept payments.

Available in
🇮🇳 India

## Get EXT-DEV Credentials

Start in the EXT-DEV (External Dev) environment. Validate the flow and your use cases in your app, then move to the production environment.

Your Razorpay POS Solution Consultant shares these details for the EXT-DEV environment:

| You receive | Used for |
| - | - |
| App key | Authenticating your app |
| Test device | Testing payments. The Razorpay POS team installs the Razorpay POS App on it; card payments need a card device. |
| EXT-DEV portal credentials | Signing in to the [EXT-DEV portal](https://eze-portal.ext.dev.razorpay.in/portal/) |

If you have not received these details, share the following with your Sales or Solution Consultant to have an account created in the EXT-DEV environment:

* Your organisation's name
* Your organisation's address
* Contact number and email ID
* Whether you accept card payments, so that a test card device can be arranged

> [!NOTE]
>
> Devices in debug mode show the watermark "DEBUG only, Not for Commercial" at the bottom-right corner of the screen.

## Add the SDK to Your App

The SDK is an Android library that you add to your native Android app. It gives your app access to Razorpay POS services.

### Add the Library

Copy `razorpay-pos-payments-sdk-4.01.aar` into your app module's `libs/` folder (`app/libs/`) and add it to the module's dependencies. No repository setup is needed.

```groovy app/build.gradle theme={null}
dependencies {
    implementation files('libs/razorpay-pos-payments-sdk-4.01.aar')
}
```

```kotlin app/build.gradle.kts theme={null}
dependencies {
    implementation(files("libs/razorpay-pos-payments-sdk-4.01.aar"))
}
```

Add the AAR to your app module. If your payment code is in one of your own library modules, use `compileOnly` with the same `files(...)` line in that module and keep `implementation` in the app module: the Android Gradle Plugin cannot package a local `.aar` inside another library.

### Manifest

You don't need to change your manifest. The SDK's activity, permissions and the `<queries>` entry for the Razorpay POS App are merged automatically, and the SDK does not change your app's own attributes.

> [!NOTE]
>
> **Recommendation**
>
> The SDK keeps login data in your app's private storage. For an app that takes payments, set `android:allowBackup="false"`.

### Sample App

The SDK repository on GitHub has the SDK file and a complete, working sample app:

| Resource | What it contains |
| - | - |
| [POS payments SDK](https://github.com/razorpay/pos-payments-sdk) | What you need for the integration, and the sample app |
| [Native sample](https://github.com/razorpay/pos-payments-sdk/tree/master/samples/android-native) | Sample code for a native Android app |

## Initialize the SDK

`initialize` is the first API to integrate and the first method to call.

It performs three tasks and one optional task:

| Task | What it does |
| - | - |
| Configure the SDK | Initializes the SDK with global configuration settings |
| Connect to the server | Connects to the Razorpay POS server for the application mode (`appMode`): `EXT-DEV` or `PROD` |
| Select the merchant account | Connects to the merchant account that matches the app key you send. The Razorpay POS Solutions team issues the app keys during the integration; a merchant can't generate them. |
| Prepare the device (optional) | Calls prepare device to load the card reader with the latest encryption keys from the bank |

> [!NOTE]
>
> **When to Call Initialize**
>
> After the user logs in to your app or, if your app has no login, when the user reaches its home screen.

The request and its fields are in [Request](https://razorpay.com/docs/pos/android-sdk/set-up.md#request), and a sample response is in [Sample Response](https://razorpay.com/docs/pos/android-sdk/set-up.md#sample-response).

### Request

```java theme={null}
private static final int REQUEST_CODE_INITIALIZE = 10001;

JSONObject jsonRequest = new JSONObject();
jsonRequest.put("demoAppKey", "<YOUR_EXT_DEV_APP_KEY>");
jsonRequest.put("prodAppKey", "<YOUR_PROD_APP_KEY>");
jsonRequest.put("merchantName", "<MERCHANT_NAME>");
jsonRequest.put("userName", "<USER_NAME>");
jsonRequest.put("currencyCode", "INR");
jsonRequest.put("appMode", "EXT-DEV");
jsonRequest.put("captureSignature", "false");
jsonRequest.put("prepareDevice", "false");

RazorpayAPI.initialize(this, REQUEST_CODE_INITIALIZE, jsonRequest);
```

| Parameter | Description | Required |
| - | - | - |
| `appMode` | The environment: `EXT-DEV` for testing, `PROD` for production. | Yes |
| `demoAppKey` | App key of the EXT-DEV environment of your merchant account. The field keeps the name `demoAppKey`. | Yes, unless `appMode` is `PROD` |
| `prodAppKey` | App key of the production environment of your merchant account. | Yes, in every mode |
| `merchantName` | Display name of the merchant. | Yes |
| `userName` | The Razorpay POS user who takes the payment, usually a mobile number. The Razorpay POS setup team creates a user for each terminal; to add or change users, contact Razorpay POS Support. `initialize` signs this user in to the Razorpay POS App, so the user doesn't log in there separately. | Yes |
| `currencyCode` | Currency of the payments, for example `INR`. | Yes |
| `captureSignature` | `"true"` or `"false"`: whether to capture an e-signature for payments. The Razorpay POS App captures the signature on the device screen; your app doesn't need to. | Yes |
| `prepareDevice` | `"true"` or `"false"`: whether to prepare the card reader during initialize. | No |

> [!NOTE]
>
> `prodAppKey` and `captureSignature` are required in every mode. Send the app keys that the Razorpay POS Solutions team shares with you for both environments: the EXT-DEV key in `demoAppKey` and the production key in `prodAppKey`. Keep the keys out of source control, for example by loading them from your build configuration. To rotate or revoke a key, for example if it leaks, contact your Razorpay POS Solutions team: they issue a new key, and the old one stops working.

> [!NOTE]
>
> Send the `appMode` that matches the Razorpay POS App on the device:
>
> **Production devices:** send `PROD`. The production Razorpay POS App connects to the production server by itself. On the Razorpay POS App menu or home page, select your app, and start payments from your app.
>
> **Testing:** send `EXT-DEV`. When you open the Razorpay POS App, select `EXT-DEV` in the environment popup. Then, on the Razorpay POS App menu or home page, select your app, and start payments from your app.

### Sample Response

```json theme={null}
{
    "status": "success",
    "error": "",
    "result": {
        "message": "Initialize successful"
    }
}
```
