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

# Error Codes

> Server, payment gateway, SDK and Razorpay payment error codes returned by the Razorpay POS Android SDK, with their messages.

Available in
🇮🇳 India

Errors during transactions fall into five types:

* Common errors and input validation errors: [Handle Failures](https://razorpay.com/docs/pos/android-sdk/payment-result.md#handle-failures)
* [Server Errors](https://razorpay.com/docs/pos/android-sdk/error-codes.md#server-errors)
* [Payment Gateway (PG) Errors](https://razorpay.com/docs/pos/android-sdk/error-codes.md#payment-gateway-errors)
* [SDK Errors](https://razorpay.com/docs/pos/android-sdk/error-codes.md#sdk-errors)
* [Razorpay Payment Errors](https://razorpay.com/docs/pos/android-sdk/error-codes.md#razorpay-payment-errors)

Each message describes the event and what the user can do. `{0}` and `{1}` are replaced with the actual values.

> [!NOTE]
>
> **Best Practice**
>
> Handle errors by their code, not by their message text.

Server and payment gateway codes start with `RZP_`, and SDK codes with `RZPCLI_`. Some codes may still arrive in an older form, with a legacy prefix instead of `RZP_`, or `EZECLI_` instead of `RZPCLI_`. They have the same digits and meaning, so match codes by their digits: `RZPCLI_323049` and `EZECLI_323049` are the same error.

## Server Errors

| Error code | Message |
| - | - |
| `RZP_0000000` | An error occurred while processing the request on Razorpay POS. Please try again. |
| `RZP_0000001` | An error occurred while connecting to Razorpay POS payment platform. Please try again. |
| `RZP_0000002` | API version is invalid. |
| `RZP_0000003` | Your session has expired. Please login again. |
| `RZP_0000004` | User cannot perform this operation. |
| `RZP_0000005` | This is an unsupported operation. |
| `RZP_0000006` | Invalid email address detected. Please enter a valid email address. |
| `RZP_0000007` | Name must be more than 3 characters and can containing letters, hyphen, period and space. |
| `RZP_0000008` | Username must be more than 3 characters containing letters and numbers. Recommended to use your mobile number. |
| `RZP_0000010` | Mobile number should have less than 13 digits. You entered \{0}. |
| `RZP_0000011` | App not found with Id: \{0} and version code: \{1} |
| `RZP_0000012` | Bad swipe detected. Please make sure that the Razorpay POS device is connected properly and try again. |
| `RZP_0000013` | Razorpay POS device cannot be used because it is already registered to another merchant. Please contact Razorpay POS support. |
| `RZP_0000014` | Razorpay POS device has been deactivated. Please contact Razorpay POS support. |
| `RZP_0000015` | Unexpected Serial Length: \{0}. Please try again. |
| `RZP_0000016` | Razorpay POS device is already registered with a different serial. |
| `RZP_0000017` | Razorpay POS device Registration or Activation Failed. Please try again. |
| `RZP_0000018` | Razorpay POS device could not be identified. Please make sure that the Razorpay POS device is connected properly and try again. |
| `RZP_0000019` | You cannot use this Razorpay POS device. |
| `RZP_0000020` | Another Razorpay POS device exists with the Serial No: \{0}. |
| `RZP_0000021` | Cannot assign a Terminal to Razorpay POS device. |
| `RZP_0000022` | A device could not be determined. Either session expired or device doesn't exist. Please register the Razorpay POS device and enter Serial No. again. |
| `RZP_0000023` | Invalid Licence Label: \{0} |
| `RZP_0000024` | Signature already captured for \{0} |
| `RZP_0000025` | Invalid Transaction ID: \{0}. |
| `RZP_0000026` | Transaction not found \{0} |
| `RZP_0000027` | Transaction cannot be voided in its current status. |
| `RZP_0000028` | Did not find transactionId: \{0} for automatic void. |
| `RZP_0000029` | Transaction is not authorized. |
| `RZP_0000030` | Processing failed. A Terminal could not be identified for \{0} card. Please try a different card. |
| `RZP_0000031` | Processing failed. Please try again. |
| `RZP_0000032` | Processing Failed. Unable to get response from Razorpay POS payment platform. Please try again. |
| `RZP_0000033` | You have already made a similar payment for the same Ref# \{0} for the same amount \{1}. Please check the status of the payment(s) made before you proceed. |
| `RZP_0000034` | Processing failed. Please try again. |
| `RZP_0000036` | Tip already processed. |
| `RZP_0000037` | Reference number has unsupported characters \{0}. Please try again. |
| `RZP_0000038` | Amount more than original. |
| `RZP_0000039` | Amount is invalid. |
| `RZP_0000040` | Card swiped in pre auth and confirm/release order is not the same. |
| `RZP_0000041` | Processing failed. Please try again. |
| `RZP_0000043` | Automatic void failed. |
| `RZP_0000044` | Please enter card's last 4 digits and try again. |
| `RZP_0000045` | The last 4 digits entered by the user don't match card's last 4 digits. |
| `RZP_0000046` | Tip cannot be processed for this Transaction. |
| `RZP_0000047` | Tip amount is greater than allowed. |
| `RZP_0000048` | Tip is not enabled for this merchant. |
| `RZP_0000049` | Invalid Tip Amount. |
| `RZP_0000050` | Transaction amount is greater than the allowed limit. |
| `RZP_0000051` | Limit for number of transactions allowed per day has been reached. |
| `RZP_0000052` | Limit for total transaction amount for the day has been reached. |
| `RZP_0000054` | The specified process code does not exist for the merchant. Please contact Razorpay POS support. |
| `RZP_0000055` | Specified data could not be deleted. Please contact support. |
| `RZP_0000056` | Terminals not configured for merchant. |
| `RZP_0000057` | An active Terminal could not be found. Please try again. |
| `RZP_0000058` | Terminal could not be found for ID: \{0} |
| `RZP_0000059` | Payment Failed. All terminals are busy. Please try again after some time. |
| `RZP_0000060` | Terminal settlement failed for \{0} |
| `RZP_0000061` | No transaction records found. |
| `RZP_0000062` | Transaction already signed \{0} |
| `RZP_0000070` | Minimum alphanumeric and numeric characters not found. |
| `RZP_0000073` | Invalid credentials. Verify your credentials, login again, or contact your supervisor. |
| `RZP_0000075` | Message cannot be saved without a code. |
| `RZP_0000076` | Payment Succeeded. Data Update Failed. |
| `RZP_0000077` | Receipt could not be sent. |
| `RZP_0000078` | Message not found with code \{0}. |
| `RZP_0000079` | Razorpay POS payment platform received an unauthenticated request. |
| `RZP_0000080` | Terminal was busy processing last transaction. Please try again. |
| `RZP_0000081` | Payment Failed. We are still processing last request from the Razorpay POS device. Payment gateways can take up to 2 minutes to respond. Please try again later. |
| `RZP_0000082` | Payment Failed. Please try again. |
| `RZP_0000083` | The transaction is being updated by another request. Please try again after some time. |
| `RZP_0000084` | You have attempted a similar payment for the same amount \{0} using the same card within \{1}. Please check the status of the payment(s) made before you proceed. To make another payment with the same card, try after \{1}. |
| `RZP_0000085` | You can not create messages. Please contact system administrator. |
| `RZP_0000086` | This message can not be changed or overridden. |
| `RZP_0000087` | Card Declined. Merchant does not support cards starting with \{0}. Please try a different Debit card. |
| `RZP_0000088` | Razorpay POS device has not been registered. Please register the device. |
| `RZP_0000089` | Processing Failed. We were unable to get information from card. Please try again. If the problem persists, try a different card or call Razorpay POS support. |
| `RZP_0000090` | Signature is not required for a failed transaction. |
| `RZP_0000091` | Unsupported payment gateway for this request. |
| `RZP_0000092` | Terminal Settlement Failed. |
| `RZP_0000093` | Terminal not configured properly. Please contact Razorpay POS support. |
| `RZP_0000095` | Error parsing JSON request. |
| `RZP_0000097` | Amount has to be in INR. |
| `RZP_0000098` | \{0} Error : External server responded with failure message - \{1} |
| `RZP_0000099` | Error in configuration of Razorpay POS adapter. Please contact Razorpay POS support |
| `RZP_0000100` | Invalid response from merchant server. Please contact Razorpay POS support. |
| `RZP_0000101` | Integration Error. |
| `RZP_0000104` | \{0} Error : Unable to establish connection with server |
| `RZP_0000106` | EMI Term missing from setup. |
| `RZP_0000107` | Issuer code is invalid or missing from setup. |
| `RZP_0000108` | Merchant acquisition not setup. |
| `RZP_0000109` | Acquirer code is invalid or missing from setup. |
| `RZP_0000110` | Invalid EMI selected. Please try a valid EMI option. |
| `RZP_0000111` | Processing Failed. Amount entered is less than minimum required by the EMI option selected. |
| `RZP_0000112` | Processing Failed. We could not find a terminal for the EMI selected. Please contact Razorpay POS support. |
| `RZP_0000113` | Processing Failed. Card issuing bank doesn't support EMI payments with this card. Please choose a different option to pay or make a full payment. |
| `RZP_0000114` | Processing Failed. EMI is not supported by the merchant. |
| `RZP_0000115` | Processing Failed. The selected EMI option is inactive. |
| `RZP_0000116` | File Upload Failed. Please make sure the size of the file does not exceed 1 MB. |
| `RZP_0000117` | You have a pending Pre auth in the system. Please confirm that pre auth first and then try again. |
| `RZP_0000123` | Operation Failed. Multiple Devices found with the serial selected. |
| `RZP_0000124` | Operation Failed. Labels need to be configured. Please contact Razorpay POS support. |
| `RZP_0000125` | Operation Failed. A terminal matching the given selection could not be found. Please contact Razorpay POS support. |
| `RZP_0000126` | Reversal Failed. Payment reversal is pending. |
| `RZP_0000129` | Please specify process code. If you are not aware of it, please contact Razorpay POS support. |
| `RZP_0000130` | Operation Failed. New Keys are required by the device. Please prepare the device and try again. |
| `RZP_0000131` | Processing Failed. Please prepare the device and try again. |
| `RZP_0000132` | Processing Failed. Random number not found. Please try again. |
| `RZP_0000133` | Pin is required for this transaction. |
| `RZP_0000134` | Pairing Failed. Please try again. |
| `RZP_0000135` | Pairing failed while trying to exchange keys. Please try again. |
| `RZP_0000136` | Pairing Failed. Terminals used by Device need to be settled. Please contact Razorpay POS support. |
| `RZP_0000138` | Chip Card declined transaction. |
| `RZP_0000141` | Failed to find a terminal for device used. Please contact Razorpay POS support. |
| `RZP_0000142` | Device Serial has already been registered with a different Device ID. Please contact Razorpay POS support. |
| `RZP_0000143` | Cache Refresh Failed. |
| `RZP_0000144` | Txn can not be reversed in its current status. |
| `RZP_0000145` | Txn can not be confirmed in its current status. |
| `RZP_0000146` | Merchant Acquisition record not found. |
| `RZP_0000147` | Merchant Acquisition already exists with this combination. |
| `RZP_0000149` | Razorpay POS servers are initializing. Please try after some time. |
| `RZP_0000150` | Processing Failed. Could not connect to Razorpay POS payment platform. Please try after some time. |
| `RZP_0000151` | Processing Failed. Invalid terminal passed. Please contact Razorpay POS support. |
| `RZP_0000152` | Processing Failed. Terminal selected not available for merchant. |
| `RZP_0000153` | Processing Failed. Amount entered is less than minimum required by the terminal. |
| `RZP_0000154` | Processing Failed. Terminal is inactive. Please contact Razorpay POS support. |
| `RZP_0000155` | Processing Failed. Both EMI and Terminal options can't be selected. Please select only one. |
| `RZP_0000156` | Card Not Supported. |
| `RZP_0000157` | Void not allowed For this transaction. |
| `RZP_0000158` | Cash Back amount has to be greater than 0. |
| `RZP_0000160` | Txn Processing Failed. |
| `RZP_0000162` | Transaction amount is less than the allowed limit. |
| `RZP_0000163` | Cash Back amount greater than configured. |
| `RZP_0000164` | Processing Failed. Amount entered is more than maximum allowed for the terminal. |
| `RZP_0000165` | Change not allowed as some terminals are not settled. Please settle terminals before making changes. |
| `RZP_0000166` | Cash Back not allowed. |
| `RZP_0000167` | This transaction is not allowed without PIN. Please enter PIN and try again. |
| `RZP_0000168` | Cash Payment is not enabled for the merchant. Please contact Razorpay POS support. |
| `RZP_0000169` | Cheque Payment is not enabled for the merchant. Please contact Razorpay POS support. |
| `RZP_0000170` | Bank Code, Cheque No. and Cheque Date are mandatory for cheque payment. |
| `RZP_0000171` | Invalid Date format for Cheque Date. Please pass cheque date in yyyy-MM-dd format. |
| `RZP_0000172` | Invalid File. Please check whether file format is different from what is expected. |
| `RZP_0000173` | Invalid no. of headers. Please make sure no. of headers are more than \{0} and less than \{1}. |
| `RZP_0000174` | No. of headers and descriptions don't match. |
| `RZP_0000175` | Duplicate headers found: \{0} |
| `RZP_0000176` | Invalid Start Date: \{0} |
| `RZP_0000177` | Invalid End Date: \{0} |
| `RZP_0000178` | End date occurs before start date. |
| `RZP_0000179` | Invalid Frequency: \{0} |
| `RZP_0000180` | Invalid Frequency Interval: \{0} |
| `RZP_0000181` | Data Received from device serial \{0}. Txn will fail. |
| `RZP_0000182` | NO DATA RECEIVED FROM DEVICE SERIAL \{0}. Txn will fail. |

## Payment Gateway Errors

Errors that the payment gateway can return while it processes a payment.

| Error code | Message |
| - | - |
| `RZP_1000000` | Transaction Approved. |
| `RZP_1000001` | Payment Failed. Please try again. If the problem persists, please try another card or contact card issuer. |
| `RZP_1000002` | Payment Failed. Please try again. If the problem persists, please contact Razorpay POS support. |
| `RZP_1000003` | Card Declined. Please try again. If the problem persists, please try another card or contact card issuer. The bank that has issued this card has DECLINED the transaction and has not approved the transaction. |
| `RZP_1000004` | Payment Failed. Please verify ID and signature of the card holder. |
| `RZP_1000005` | Payment Failed. Please try again. |
| `RZP_1000006` | Partially Approved. |
| `RZP_1000007` | Invalid Amount. Please verify amount and try again. |
| `RZP_1000008` | Expired Card / Invalid Expiration Date. Please use a valid card. |
| `RZP_1000009` | Card Declined. This card can not be used due to security reasons. Please use another card. |
| `RZP_1000010` | Exceeded PIN attempts. Please try another card. |
| `RZP_1000011` | Invalid Checking Account. Please try another card or contact card issuer. |
| `RZP_1000012` | Invalid Savings Account. Please try another card or contact card issuer. |
| `RZP_1000013` | Invalid PIN. Please try again. |
| `RZP_1000014` | Amount Exceeds Card Limit. Please use a card with higher limit. |
| `RZP_1000015` | Card Use Limit Exceeded. Please use another card. |
| `RZP_1000016` | Settlement Failed. Batch already open. |
| `RZP_1000017` | Settlement Failed. Bad batch number. |
| `RZP_1000018` | Key Exchange Failure. |
| `RZP_1000019` | Invalid Currency. Please use INR. |
| `RZP_1000020` | Payment Failed. Card does not have enough points. |
| `RZP_1000021` | Payment Failed. Please try after some time. |
| `RZP_1000022` | Payment Failed. Please try after 5 minutes. |
| `RZP_1000023` | Settlement Failed. Total does not match. |
| `RZP_1000024` | Settlement Failed. Transaction not found. |
| `RZP_1000025` | Settlement Failed. Batch not found. |
| `RZP_1000026` | Approved. Ask customer to call card issuer. |
| `RZP_1000027` | Transaction Failed. Terminal not configured. Please contact Razorpay POS support. |
| `RZP_1000028` | Invalid Merchant Setup. Please contact Razorpay POS support. |
| `RZP_1000029` | Invalid Credit Account. Please contact card issuer. |
| `RZP_1000030` | Invalid Account. Please contact card issuer. |
| `RZP_1000031` | Insufficient Funds. Please use another card. |
| `RZP_1000032` | Cash Limit Exceeded. Please use another card. |
| `RZP_1000033` | International Card Not Accepted. Please try another card. |

## SDK Errors

Errors from the SDK itself, in addition to the input validation errors in [Handle Failures](https://razorpay.com/docs/pos/android-sdk/payment-result.md#handle-failures).

| Error code | Message |
| - | - |
| `RZPCLI_323008` | Error occurred during prepare device |
| `RZPCLI_323010` | Error occurred in Transaction History |
| `RZPCLI_323011` | Error occurred in get Transaction Detail |
| `RZPCLI_323012` | Error occurred in ATTACH SIGNATURE |
| `RZPCLI_323013` | Error occurred in VOID TRANSACTION |
| `RZPCLI_323014` | Error occurred in LOGOUT |
| `RZPCLI_323017` | Error occurred while checking for incomplete transactions |
| `RZPCLI_323018` | Error occurred in PRINT RECEIPT |
| `RZPCLI_323019` | Error occurred in PRINT BITMAP |
| `RZPCLI_323023` | Prepare Device is not supported in initialize device for custom login |
| `RZPCLI_323025` | Error occurred in Initiate Receipt Send API. |
| `RZPCLI_323028` | Error occurred in STOP PAYMENT |
| `RZPCLI_323030` | Error occurred in updating user setting. |
| `RZPCLI_323031` | Error occurred in get device info. |
| `RZPCLI_323032` | API is missing, upgrade SDK or contact Razorpay support |
| `RZPCLI_323043` | Something went wrong / Error occurred while printing Chargeslips |
| `RZPCLI_323046` | Result data is Empty |
| `RZPCLI_323047` | Error occurred while initiating service |
| `RZPCLI_323049` | Razorpay POS App is not installed on this device |

## Razorpay Payment Errors

Card and UPI payments can fail with these codes from the Razorpay payment platform.

| Error code | Message | When it happens |
| - | - | - |
| `incorrect_pin` | Incorrect PIN entered. Please try again | The card PIN was wrong. |
| `gateway_technical_error` | Your payment didn't go through due to a temporary issue. Any debited amount will be refunded. | The payment gateway had a temporary problem. |
| `record_not_found` | Record not found. | The card payment could not be created. A failed payment may still be recorded, so check the payment before you retry. |
| `incorrect_request` | Something went wrong, please try again after sometime. | For example, when you void a payment that is already voided. |
| `invalid_argument` | bad request | The status of a reversed payment was checked. |
