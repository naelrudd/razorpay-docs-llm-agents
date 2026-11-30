> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Action Tests

> Test Onboarding APIs actions in Test Mode, including phone, email and CKYC code scenarios.

Available in
🇮🇳 India

Send verification codes on a test account and check each outcome before you go live.

`POST /v1/accounts/{account_id}/actions/{action}` sends a code. Run an action only when a requirement names it (`requirement_type: action`).

Start with the [overview](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration) for test credentials and headers.

## 1. Test Mode Coverage

### Test Mode Differences

The table below lists how each action behaves in each mode:

| Action | Live mode | Test mode |
| - | - | - |
| `send_phone_otp`, `send_email_otp` | The user receives real One-Time Password (OTP) codes. | No SMS or email is sent. The code `000007` verifies. |
| `send_ckyc_otp` | The code goes to the mobile on the Central KYC Records Registry (CKYC) record. | No code reaches a phone. Any 6 digits other than `000000` verify. |

### What You Can Test

The table below lists the areas to test on this endpoint:

| Area | What to test | In test mode |
| - | - | - |
| `send_phone_otp`, `send_email_otp` | Send, resend and the rate limit | Available |
| `send_ckyc_otp` | Send, a mobile that is not on the record and the registry not answering | Available |

### Endpoint Coverage in Test Mode

The table below lists the endpoints this page uses:

| API | Endpoint | Available in test mode |
| - | - | - |
| [Run an Action](https://razorpay.com/docs/api/partners/accounts/run-action.md) | `POST /v1/accounts/{account_id}/actions/{action}` | Available |
| [Update an Account](https://razorpay.com/docs/api/partners/accounts/update.md) | `PATCH /v1/accounts/{account_id}` | Available |

## 2. Before You Begin

Prepare the following before you run the scenarios:

* Get an account with an action due. The action appears in `requirements` with `requirement_type: action`.
* For `send_ckyc_otp`, send the owner's mobile as `phone` in the body, `+91` followed by 10 digits.

### Sample Request

The request below sends the CKYC code. The response returns the `request_id` and the masked mobile in `sent_to`.

```bash Curl theme={null}
curl -X POST https://api.razorpay.com/v1/accounts/acc_U43Ub73dBLZCiQ/actions/send_ckyc_otp \
-u rzp_test_partner_[CLIENT_ID]:[CLIENT_SECRET] \
-H "Content-Type: application/json" \
-H "X-Idempotency-Key: [UNIQUE_KEY]" \
-d '{
  "phone": "+916011753101"
}'
```

Know more about the [request parameters](https://razorpay.com/docs/api/partners/accounts/run-action.md).

### Sample Response

Send the code back with the `request_id` in an update. Fetch the account to see what is due next.

> [accordion] Code Response: HTTP 200
>
> ```json Response theme={null}
> {
>   "request_id": "req_20001_AANPI2846K",
>   "sent_to": "XXXXXX3101"
> }
> ```

## 3. Test Scenarios

Work through these scenarios in order. Each row gives the trigger to send and what to confirm in the response.

### 3.1 Scenarios

**Live** scenarios work in test mode today. **Coming soon** scenarios are not available in test mode yet.

<table>
  <colgroup>
    <col width="6%" />

    <col width="22%" />

    <col width="24%" />

    <col width="48%" />
  </colgroup>

  <thead><tr><th>#</th><th>Scenario</th><th>Trigger</th><th>What to confirm</th></tr></thead>

  <tbody>
    <tr><td>1</td><td>Send the phone code Live</td><td>An account with `send_phone_otp` due</td><td>Run `send_phone_otp`. Confirm `completed`, a masked `sent_to` and `requirements` listing `phone_otp`. Send `000007`, as in scenario 1 on [Update an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/update-account.md).</td></tr>
    <tr><td>2</td><td>Send the email code Live</td><td>An account with `send_email_otp` due</td><td>Run `send_email_otp`. Confirm `completed` and `email_otp` in `requirements`.</td></tr>
    <tr><td>3</td><td>Send the CKYC code Live</td><td>PAN `AANPI2846K` verified</td><td>Run `send_ckyc_otp`, as in the [sample request](#sample-request). Confirm the response has `request_id` and `sent_to`. Send any 6 digits other than `000000` as `individual_ckyc.otp`, with the `request_id` as `individual_ckyc.request_id`.</td></tr>
    <tr><td>4</td><td>An action that does not exist Live</td><td>`send_sms_otp`</td><td>Confirm `400 invalid_option`.</td></tr>
  </tbody>
</table>

### 3.2 Scenario Details

The details below expand the scenarios that need more than one step:

> [accordion] 3. Send the CKYC Code
>
> **Before you begin:** Verify PAN `AANPI2846K`, as in scenario 4 on [Update an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/update-account.md).
>
> **How to test:** Send the [sample request](#sample-request).
>
> **Expected result:** HTTP 200 with the `request_id` and the masked mobile `XXXXXX3101` in `sent_to`.
>
> **Your integration should:** Ask for the code in your form. Send it as `individual_ckyc.otp`, with the `request_id` as `individual_ckyc.request_id`. A resend replaces the open code and its request ID.

### 3.3 Errors to Handle

Every error returns the same object. Branch on `error.reason` and `error.field`, because the description can change. The [overview](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration) lists the errors every operation shares.

The table below lists the errors this endpoint returns:

| Trigger | HTTP | `error.reason` | `error.field` |
| - | - | - | - |
| `send_sms_otp` | 400 | `invalid_option` | `action` |
| An action with nothing due | 400 | `step_not_due` | `action` |

### Related Information

* [Test Your Integration](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration)
* [Create an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/create-account.md)
* [Fetch an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/fetch-account.md)
* [Update an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/update-account.md)
* [Documents](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/documents.md)
* [Terms and Submission](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/terms-and-submission.md)
* [Needs Clarification](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/needs-clarification.md)
* [Webhooks](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/webhooks.md)
* [Test Values](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/test-values.md)
* [Error Index](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/error-index.md)
