> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Account Tests

> Test account updates on Onboarding APIs in Test Mode, including verification failure and field lock scenarios.

Available in
🇮🇳 India

Send what is due on a test account and check each verification outcome. Test the ordering rules and locks before you go live.

`PATCH /v1/accounts/{account_id}` sends what is due. Values apply in the order sent. Concurrent updates to 1 account apply one at a time.

Start with the [overview](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration) for test credentials and headers.

## 1. Test Mode Coverage

### Test Mode Differences

The table below lists how updates behave in each mode:

| Behaviour | Live mode | Test mode |
| - | - | - |
| Checks on each value | Registries and banks check each value. | The value decides each outcome, from the [Test Values](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/test-values.md). |
| Codes | Real codes go to the user's phone and email, and to the mobile on the Central KYC Records Registry (CKYC) record. | No code reaches anyone. `000007` verifies the phone and email. Any 6 digits other than `000000` verify the CKYC code, and `000000` is a wrong code. |
| Failed checks | HTTP 200, with `rejected`, a `verification.error_code` and the requirement due again. | The same HTTP 200, with the same codes and descriptions. |
| Needs clarification | A reviewer flags points after submission. | Settlement account `000000000003` raises a clarification. See [Needs Clarification](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/needs-clarification.md). |

### What You Can Test

The table below lists the areas to test on this endpoint:

| Area | What to test | In test mode |
| - | - | - |
| Send what is due | Codes, PAN, CKYC code, bank account, category, website and statement descriptor | Available |
| Codes | Right and wrong `phone_otp` and `email_otp` codes, and right and wrong CKYC codes | Available |
| Failed checks | `rejected` with a `verification.error_code`, and the requirement due again | Available |
| The website check | A check that settles after the response | Available |
| Ordering and locks | `step_not_due`, and `field_locked` after submission and on verified values | Available |
| Needs clarification | `products.payment_gateway.clarification_responses` and `submit_clarification` | Available |

### Endpoint Coverage in Test Mode

The table below lists the endpoints this page uses:

| API | Endpoint | Available in test mode |
| - | - | - |
| [Update an Account](https://razorpay.com/docs/api/partners/accounts/update.md) | `PATCH /v1/accounts/{account_id}` | Available |
| [Run an Action](https://razorpay.com/docs/api/partners/accounts/run-action.md) | `POST /v1/accounts/{account_id}/actions/{action}` | Available |
| [Fetch Accounts](https://razorpay.com/docs/api/partners/accounts/fetch.md) | `GET /v1/accounts/{account_id}` | Available |

## 2. Before You Begin

Prepare the following before you run the scenarios:

* Create an account, as in scenario 1 on [Create an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/create-account.md).
* Send each input's `field_path` as a path in the body.
* Send the phone and email codes (`phone_otp`, `email_otp`) at the top level of the body.

### Sample Request

The request below updates the statement descriptor and the business category, and answers the business-model question for the new subcategory. The response is the whole account.

```bash Curl theme={null}
curl -X PATCH https://api.razorpay.com/v1/accounts/acc_U43Ub73dBLZCiQ \
-u rzp_test_partner_[CLIENT_ID]:[CLIENT_SECRET] \
-H "Content-Type: application/json" \
-H "X-Idempotency-Key: [UNIQUE_KEY]" \
-d '{
  "statement_descriptor": {
    "value": "Ananya I"
  },
  "business_profile": {
    "business_category": {
      "category": "ecommerce",
      "subcategory": "baby_products",
      "business_model_clarifications": {
        "bmc_question_2": {
          "answer": [
            "bmc_question_2_option_1"
          ]
        }
      }
    }
  }
}'
```

Know more about the [request parameters](https://razorpay.com/docs/api/partners/accounts/update.md).

### Sample Response

The statement descriptor comes back verified, and the category is saved with its merchant category code (MCC) and the answer.

> [accordion] Response: HTTP 200
>
> ```json Response theme={null}
> {
>   "id": "acc_U43Ub73dBLZCiQ",
>   "country": "IN",
>   "user": {
>     "email": "ananya.iyer@example.com",
>     "phone": "+916011753101",
>     "name": "Ananya Iyer",
>     "is_email_verified": false,
>     "is_phone_verified": false,
>     "role": "owner"
>   },
>   "is_mfa_enabled": false,
>   "statement_descriptor": {
>     "value": "Ananya I",
>     "verification": {
>       "status": "verified"
>     },
>     "metadata": {}
>   },
>   "risk_profile": {
>     "rating": {
>       "band": "not_rated"
>     }
>   },
>   "business_profile": {
>     "business_type": "individual",
>     "business_name": "Ananya Iyer",
>     "identity_numbers": {
>       "individual_pan": {
>         "type": "individual_pan",
>         "value": "AANPI2846K",
>         "verification": {
>           "status": "verified"
>         },
>         "is_skipped": false
>       }
>     },
>     "documents": {},
>     "business_category": {
>       "category": "ecommerce",
>       "subcategory": "baby_products",
>       "mcc": "5945",
>       "business_model_clarifications": {
>         "bmc_question_2": {
>           "bmc_input_type": "single_select",
>           "question": "What is your average delivery time after receiving an order?",
>           "options": [
>             {
>               "label": "0-7 days",
>               "value": "bmc_question_2_option_1"
>             },
>             {
>               "label": "8-14 days",
>               "value": "bmc_question_2_option_2"
>             },
>             {
>               "label": "15-21 days",
>               "value": "bmc_question_2_option_3"
>             },
>             {
>               "label": "22-35 days",
>               "value": "bmc_question_2_option_4"
>             },
>             {
>               "label": "35+ days",
>               "value": "bmc_question_2_option_5"
>             },
>             {
>               "label": "No shipping required",
>               "value": "bmc_question_2_option_6"
>             }
>           ],
>           "answer": [
>             "bmc_question_2_option_1"
>           ]
>         }
>       }
>     },
>     "shareholders": {},
>     "addresses": [],
>     "clarification_responses": {}
>   },
>   "bank_accounts": {
>     "settlements_primary": {
>       "type": "settlements_primary",
>       "account_number": "5566770001",
>       "routing_code": "HDFC0000008",
>       "routing_code_type": "IFSC",
>       "verification": {
>         "status": "verified"
>       }
>     }
>   },
>   "products": {
>     "payment_gateway": {
>       "type": "payment_gateway",
>       "status": "in_progress",
>       "requirements": [
>         {
>           "id": "req_U1cRDy9xYeEDS7",
>           "requirement_code": "verify_owner_phone",
>           "requirement_level": "mandatory",
>           "requirement_type": "composite",
>           "description": "Verify the owner's phone: run send_phone_otp, then send the code.",
>           "fulfillment_criteria": "all_of",
>           "sub_requirements": [
>             {
>               "id": "req_U1cRDxEnaqAuOU",
>               "requirement_code": "send_phone_otp",
>               "requirement_level": "mandatory",
>               "requirement_type": "action",
>               "description": "Send the code to the owner."
>             },
>             {
>               "id": "req_U1cRDvvEsishdC",
>               "requirement_code": "phone_otp",
>               "requirement_level": "mandatory",
>               "requirement_type": "input",
>               "description": "The 6-digit code.",
>               "field_path": "phone_otp",
>               "value_type": "text",
>               "metadata": {
>                 "constraints": {
>                   "pattern": "^[0-9]{6}$"
>                 }
>               }
>             }
>           ]
>         },
>         {
>           "id": "req_U1cRDy5AzYtdu7",
>           "requirement_code": "verify_owner_email",
>           "requirement_level": "mandatory",
>           "requirement_type": "composite",
>           "description": "Verify the owner's email: run send_email_otp, then send the code.",
>           "fulfillment_criteria": "all_of",
>           "sub_requirements": [
>             {
>               "id": "req_U1cRDxA2qeYFZ8",
>               "requirement_code": "send_email_otp",
>               "requirement_level": "mandatory",
>               "requirement_type": "action",
>               "description": "Send the code to the owner."
>             },
>             {
>               "id": "req_U1cRDuqM9wbUWi",
>               "requirement_code": "email_otp",
>               "requirement_level": "mandatory",
>               "requirement_type": "input",
>               "description": "The 6-digit code.",
>               "field_path": "email_otp",
>               "value_type": "text",
>               "metadata": {
>                 "constraints": {
>                   "pattern": "^[0-9]{6}$"
>                 }
>               }
>             }
>           ]
>         },
>         {
>           "id": "req_U1cRDuNgK83rBi",
>           "requirement_code": "ckyc_fetch",
>           "requirement_level": "mandatory",
>           "requirement_type": "composite",
>           "description": "Fetch the owner's CKYC record with the code sent to the mobile linked to it (XXXXXX0011). Or skip CKYC.",
>           "fulfillment_criteria": "one_of",
>           "sub_requirements": [
>             {
>               "id": "req_U1cRDxOKe0vlFc",
>               "requirement_code": "skip_ckyc",
>               "requirement_level": "conditional",
>               "requirement_type": "input",
>               "description": "Skip CKYC.",
>               "field_path": "business_profile.identity_numbers.individual_ckyc.is_skipped",
>               "value_type": "boolean"
>             },
>             {
>               "id": "req_U1cRDuXGUqfd2c",
>               "requirement_code": "ckyc_otp_verification",
>               "requirement_level": "conditional",
>               "requirement_type": "composite",
>               "description": "Run send_ckyc_otp, then send the code with its request id.",
>               "fulfillment_criteria": "all_of",
>               "sub_requirements": [
>                 {
>                   "id": "req_U1cRDx5GHYUfiA",
>                   "requirement_code": "send_ckyc_otp",
>                   "requirement_level": "mandatory",
>                   "requirement_type": "action",
>                   "description": "Send an OTP to the mobile linked to the owner's CKYC record."
>                 },
>                 {
>                   "id": "req_U1cRDuc1VAHyoM",
>                   "requirement_code": "ckyc_request_id",
>                   "requirement_level": "mandatory",
>                   "requirement_type": "input",
>                   "description": "The request_id send_ckyc_otp returned.",
>                   "field_path": "business_profile.identity_numbers.individual_ckyc.request_id",
>                   "value_type": "text"
>                 },
>                 {
>                   "id": "req_U1cRDuSUi8WJjq",
>                   "requirement_code": "ckyc_otp",
>                   "requirement_level": "mandatory",
>                   "requirement_type": "input",
>                   "description": "The code sent to the CKYC-linked mobile.",
>                   "field_path": "business_profile.identity_numbers.individual_ckyc.otp",
>                   "value_type": "text"
>                 }
>               ]
>             }
>           ]
>         }
>       ],
>       "payment_channels": {
>         "website": {
>           "primary": "https://example.com",
>           "additional": []
>         },
>         "whatsapp_sms_email": false,
>         "offline_store": false
>       },
>       "created_at": 1795779516,
>       "updated_at": 1795780276
>     }
>   },
>   "created_at": 1795779516,
>   "updated_at": 1795780276
> }
> ```

## 3. Test Scenarios

Work through these scenarios in order. Each row gives the trigger to send and what to confirm in the response.

### 3.1 Scenarios

**Live** scenarios work in test mode today. **Coming soon** scenarios are not available in test mode yet.

The table below lists 14 scenarios. 13 are live and 1 is coming soon:

<table>
  <colgroup>
    <col width="6%" />

    <col width="22%" />

    <col width="24%" />

    <col width="48%" />
  </colgroup>

  <thead><tr><th>#</th><th>Scenario</th><th>Trigger</th><th>What to confirm</th></tr></thead>

  <tbody>
    <tr><td>1</td><td>Verify the phone and email Live</td><td>`000007`</td><td>Run `send_phone_otp` and `send_email_otp`, as on [Actions](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/actions.md). Each response lists the code to send. Send `phone_otp` and `email_otp`. Confirm both contacts are verified.</td></tr>
    <tr><td>2</td><td>A wrong code Live</td><td>`123456`</td><td>Send it as `phone_otp`. Confirm HTTP 200, and that `phone_otp` is still due.</td></tr>
    <tr><td>3</td><td>Send the business type Live</td><td>`individual`</td><td>Send it. Confirm the requirements change to those of an individual.</td></tr>
    <tr><td>4</td><td>PAN verified Live</td><td>`AANPI2846K`</td><td>Send the PAN, as in the [sample request](#sample-request). Confirm `verified`, the name and `ckyc_fetch` due.</td></tr>
    <tr><td>5</td><td>Bank account verified Live</td><td>`5566770001` with `HDFC0000008`</td><td>Send it under `bank_accounts.settlements_primary`. Confirm `verified`, and the account number returned in full.</td></tr>
    <tr><td>6</td><td>Category and business-model questions Live</td><td>Subcategory `baby_products`</td><td>Send the category `ecommerce` with this subcategory. Confirm `business_model_clarifications` lists `bmc_question_2`. Answer it with one of its options. Know more about [business model questions](https://razorpay.com/docs/api/partners/accounts/business-model-questions.md).</td></tr>
    <tr><td>7</td><td>Name on statements Live</td><td>A name, such as `Rzp Test Store`</td><td>Send it as `statement_descriptor.value`.</td></tr>
    <tr><td>8</td><td>A value before it is due Live</td><td>A bank account before the business type</td><td>Confirm `400 step_not_due` with `metadata.due`.</td></tr>
    <tr><td>9</td><td>A code in the wrong format Live</td><td>`12345`</td><td>Confirm `400 invalid_format`. A wrong 6-digit code returns HTTP 200 instead (#2).</td></tr>
    <tr><td>10</td><td>A document ID that is not this account's Live</td><td>A `file_` ID from another account, or a deleted one</td><td>Confirm `404 not_found` with the path of the document.</td></tr>
    <tr><td>11</td><td>Empty body Live</td><td>`{}`</td><td>Confirm `400 invalid_request`.</td></tr>
    <tr><td>12</td><td>Retry an update Live</td><td>The same key and body</td><td>Confirm the same response, and that the value applied once.</td></tr>
    <tr><td>13</td><td>Answer a reviewer Live</td><td>A product in `needs_clarification` (settlement account `000000000003`)</td><td>Follow [Needs Clarification](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/needs-clarification.md). Confirm only the flagged points can change.</td></tr>
    <tr><td>14</td><td>Change the bank account after activation Coming soon (30th December, 2026)</td><td>An activated account, then settlement account `000000000001`</td><td>Send the new account under `bank_accounts.settlements_primary`. Confirm HTTP 200, the new account checked and verified and the product still `activated`. Settlements move to the new account once it is verified.</td></tr>
  </tbody>
</table>

### 3.2 Scenario Details

The details below expand the scenarios that need more than one step:

> [accordion] 1. Verify the Phone and Email
>
> **Before you begin:** Create an account without marking the user's contacts verified.
>
> **How to test:**
>
> 1. Call `POST /v1/accounts/{account_id}/actions/send_phone_otp` and `POST /v1/accounts/{account_id}/actions/send_email_otp`. Each response's `requirements` lists `phone_otp` or `email_otp`.
> 2. Send both codes in an update:
>
> ```json theme={null}
> {
>   "phone_otp": "000007",
>   "email_otp": "000007"
> }
> ```
>
> **Expected result:** HTTP 200. `user.is_phone_verified` and `is_email_verified` are `true`, and neither code is due.
>
> **Your integration should:** Collect the code in your form and send it as is. Offer a resend through the action, up to 5 an hour.

> [accordion] 2. A Wrong Code
>
> **How to test:** Send `"phone_otp": "123456"`.
>
> **Expected result:** HTTP 200, not an error, because the code was well-formed but wrong. `phone_otp` is still due. After 3 wrong codes, or once the code expires, `send_phone_otp` is due again as an action.
>
> **Your integration should:** Tell the sub-merchant the code did not match, and let them retry or resend.

### 3.3 Errors to Handle

Every error returns the same object. Branch on `error.reason` and `error.field`, because the description can change. The [overview](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration) lists the errors every operation shares.

The table below lists the errors this endpoint returns:

| Trigger | HTTP | `error.reason` | `error.field` |
| - | - | - | - |
| An empty body, `business_name` for an individual or a read-only key such as `verification` | 400 | `invalid_request` | The key |
| A code of 5 digits, or a bad Indian Financial System Code (IFSC), PIN code or date | 400 | `invalid_format` | The key |

## 4. Common Integration Gaps

These mistakes most often stall an onboarding or leave an account in the wrong state after go-live. The **Test with** column points to the scenario that proves you have handled each one.

**Sending values**

The table below lists the gaps when sending values:

| Gap | What goes wrong in production | What to do | Test with |
| - | - | - | - |
| Sending everything you have in every update | Values not yet due fail with `step_not_due`, and the order matters. | Send what is due. Values earlier in the body are saved. | #8 |
| Treating a wrong code as an error | You show a generic failure and the sub-merchant cannot retry. | Treat a wrong code as HTTP 200, with the code still due. | #2 |

## 5. Best Integration Practices

These practices apply to every onboarding integration. The **On this page** column says what each one means here.

The table below lists the practices for updates:

| Topic | What to know | On this page | Test it | Read more |
| - | - | - | - | - |
| One input, one value | Send each input's value at its `field_path`. The inputs of an `all_of` can go in 1 update, such as the bank account's number, IFSC and routing code type. | The bank account goes under `settlements_primary`. | #5 | [Collect Requirements](https://razorpay.com/docs/partners/aggregators/onboarding-api/collect-requirements.md) |
| Concurrent updates | 2 updates to 1 account apply one at a time, in arrival order. Do not rely on the order of parallel calls. | Send 1 update at a time per account. | Not applicable | Not applicable |

### Related Information

* [Test Your Integration](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration)
* [Create an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/create-account.md)
* [Fetch an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/fetch-account.md)
* [Actions](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/actions.md)
* [Documents](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/documents.md)
* [Terms and Submission](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/terms-and-submission.md)
* [Needs Clarification](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/needs-clarification.md)
* [Webhooks](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/webhooks.md)
* [Test Values](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/test-values.md)
* [Error Index](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/error-index.md)
