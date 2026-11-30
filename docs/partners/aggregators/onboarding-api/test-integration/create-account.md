> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Account Tests

> Test account creation on Onboarding APIs in Test Mode, including one-shot, idempotency and validation scenarios.

Available in
🇮🇳 India

Create a sub-merchant's account and its products in test mode, and check every validation and idempotency path before you go live.

`POST /v1/accounts` creates the sub-merchant's account. With `products`, it also requests each product listed. Send `country` and the `user` at minimum, and any KYC you already hold. Values that fail a check are still saved. The response shows their `verification`, and `requirements` lists what is left.

Start with the [overview](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration) for test credentials and headers.

## 1. Test Mode Coverage

### Test Mode Differences

The table below lists how account creation behaves in each mode:

| Behaviour | Live mode | Test mode |
| - | - | - |
| The account | Razorpay creates the sub-merchant's account, which goes live once its product is activated. | Razorpay creates a test account that exists only in test mode and can never go live. |
| Checks at creation | Registries and banks check each value. | The value decides each outcome, from the [Test Values](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/test-values.md). Names are matched for real. |
| Codes for the user's contacts | The user receives real codes after `send_phone_otp` and `send_email_otp`. | No SMS or email is sent. The code `000007` verifies. |
| Request validation and idempotency | Razorpay validates every request and remembers an idempotency key for 24 h. | The same as live mode. |
| Document links | Razorpay downloads the link once and keeps its own copy. | The same as live mode. |

### What You Can Test

The table below lists the areas to test on this endpoint:

| Area | What to test | In test mode |
| - | - | - |
| Create with the user | The account, the product and the first requirements | Available |
| Create with KYC (one-shot) | Every value checked in one call | Available |
| Codes for the user's contacts | `verify_owner_phone` and `verify_owner_email` due at creation | Available |
| Request validation | Every `invalid_request`, `invalid_format` and `invalid_option` | Available |
| Idempotency | A retry with the same key, and a key reused with a different body | Available |
| Document links at account creation | `url` documents, and links that cannot be fetched | Available |
| Business types | All 13, each end to end, with the test businesses on its page | Available |

### Endpoint Coverage in Test Mode

The table below lists the endpoints this page uses:

| API | Endpoint | Available in test mode |
| - | - | - |
| [Create an Account](https://razorpay.com/docs/api/partners/accounts/create.md) | `POST /v1/accounts` | Available |
| [Fetch Accounts](https://razorpay.com/docs/api/partners/accounts/fetch.md) | `GET /v1/accounts` | Available |

## 2. Before You Begin

Prepare the following before you run the scenarios:

* Pass the credential and header scenarios on the [overview](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration).
* Pick 1 test business per account. Values from different test businesses fail the name match.
* Generate a new `X-Idempotency-Key` for each new request, and reuse it on a retry.

### Sample Request

The request below sends everything test business Individual A can send at creation, as a one-shot. The least it takes is `country` and `user`. Every value is checked as if it were sent in an update.

```bash Curl theme={null}
curl -X POST https://api.razorpay.com/v1/accounts \
-u rzp_test_partner_[CLIENT_ID]:[CLIENT_SECRET] \
-H "Content-Type: application/json" \
-H "X-Idempotency-Key: [UNIQUE_KEY]" \
-d '{
  "country": "IN",
  "user": {
    "email": "ananya.iyer@example.com",
    "phone": "+916011753101",
    "name": "Ananya Iyer"
  },
  "is_mfa_enabled": false,
  "statement_descriptor": {
    "value": "Ananya Iyer"
  },
  "bank_accounts": {
    "settlements_primary": {
      "account_number": "5566770001",
      "routing_code": "HDFC0000008",
      "routing_code_type": "IFSC"
    }
  },
  "business_profile": {
    "business_type": "individual",
    "identity_numbers": {
      "individual_pan": {
        "value": "AANPI2846K"
      }
    },
    "business_category": {
      "category": "ecommerce",
      "subcategory": "fashion_and_lifestyle",
      "business_model_clarifications": {
        "bmc_question_2": {
          "answer": [
            "bmc_question_2_option_1"
          ]
        }
      }
    }
  },
  "products": {
    "payment_gateway": {
      "payment_channels": {
        "website": {
          "primary": "https://www.example.com"
        }
      }
    }
  }
}'
```

Know more about the [request parameters](https://razorpay.com/docs/api/partners/accounts/create.md).

### Sample Response

The PAN and the bank account come back verified.

> [accordion] Response: HTTP 201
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
>     "value": "Ananya Iyer",
>     "verification": {
>       "status": "verified"
>     },
>     "metadata": {}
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
>       "subcategory": "fashion_and_lifestyle",
>       "mcc": "5651",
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
>       "created_at": 1795532659,
>       "updated_at": 1795532676
>     }
>   },
>   "created_at": 1795532659,
>   "updated_at": 1795532676
> }
> ```

## 3. Test Scenarios

Work through these scenarios in order. Each row gives the trigger to send and what to confirm in the response.

### 3.1 Scenarios

**Live** scenarios work in test mode today. **Coming soon** scenarios are not available in test mode yet.

The table below lists 6 scenarios. 5 are live and 1 is coming soon:

<table>
  <colgroup>
    <col width="6%" />

    <col width="22%" />

    <col width="24%" />

    <col width="48%" />
  </colgroup>

  <thead><tr><th>#</th><th>Scenario</th><th>Trigger</th><th>What to confirm</th></tr></thead>

  <tbody>
    <tr><td>1</td><td>Create with the user and the product Live</td><td>An email, phone and name, with an empty `payment_gateway` under `products`</td><td>Call `POST /v1/accounts`. Confirm HTTP 201, an `id` (`acc_…`) and the product created in `in_progress`. Confirm `business_type`, `verify_owner_phone` and `verify_owner_email` in `requirements`. Store the `id` against your shop.</td></tr>
    <tr><td>2</td><td>Provide maximum KYC details in single request Live</td><td>Individual A in one call</td><td>Send the [sample request](#sample-request). Confirm each value's `verification`. Confirm `requirements` holds `verify_owner_phone`, `verify_owner_email` and `ckyc_fetch`.</td></tr>
    <tr><td>3</td><td>Retry account creation after a timeout Live</td><td>The same `X-Idempotency-Key` twice</td><td>Create the account. Send it again with the same key and body. Confirm the same `id`, and only 1 account in `GET /v1/accounts`.</td></tr>
    <tr><td>4</td><td>A value in the wrong format Live</td><td>PAN `ABC123`, phone `9876543210` (no `+91`) or Indian Financial System Code (IFSC) `HDFC123`</td><td>Send each. Confirm `400 invalid_format` with `field` containing the wrong value.</td></tr>
    <tr><td>5</td><td>A value that is not an option Live</td><td>`business_type: "company"`, `country: "US"` or a `products` key `"loans"`</td><td>Confirm `400 invalid_option` with `metadata.allowed_values`.</td></tr>
    <tr><td>6</td><td>LLPs, partnerships, trusts and other types Coming soon (30th December, 2026)</td><td>`business_type: "llp"` with the Limited Liability Partnership (LLP) test business</td><td>Create with the type and send what `requirements` lists. Run the journey on [Other Business Types](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/other-business-types.md).</td></tr>
  </tbody>
</table>

### 3.2 Scenario Details

The details below expand the scenarios that need more than one step:

> [accordion] 1. Create With the User and the Product
>
> **Before you begin:** Keep the test credentials ready.
>
> **How to test:** Send `country`, `user` (`email`, `phone`, `name`) and `products: { "payment_gateway": { "payment_channels": {} } }` only.
>
> **Expected result:** HTTP 201 with the account. The product is created in `in_progress`. `requirements` lists `business_profile.business_type` with its options, then the `verify_owner_phone` and `verify_owner_email` composites.

> [accordion] 2. Provide Maximum KYC Details in a Single Request
>
> **Before you begin:** Pick 1 test business. Values from different test businesses fail the name match.
>
> **How to test:** Send the [sample request](#sample-request).
>
> **Expected result:** HTTP 201, as in the sample response.
>
> **Your integration should:** Send only what you hold. Then read `requirements` and ask the sub-merchant for the same.

### 3.3 Errors to Handle

Every error returns the same object. Branch on `error.reason` and `error.field`, because the description can change. The [overview](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration) lists the errors every operation shares.

The table below lists the errors this endpoint returns:

| Trigger | HTTP | `error.reason` | `error.field` |
| - | - | - | - |
| PAN `ABC123`, phone without `+91` or IFSC `HDFC123` | 400 | `invalid_format` | The path of the value |
| `business_type: "company"` or `country: "US"` | 400 | `invalid_option` | The path of the value |

## 4. Common Integration Gaps

These mistakes most often stall an onboarding or leave an account in the wrong state after go-live. The **Test with** column points to the scenario that proves you have handled each one.

**Creating accounts**

The table below lists the gaps when creating accounts:

| Gap | What goes wrong in production | What to do | Test with |
| - | - | - | - |
| Duplicate accounts after a timeout | Account creation times out. You retry with a new key, and the shop ends up with 2 accounts. | Reuse the idempotency key, or list by email before creating again. | #3 |
| A fixed form per business type | A requirement that appears after a failed check never reaches the sub-merchant. | Render `requirements` as returned. | #2 |
| Values from different test businesses | The holder of the bank account does not match the PAN's name, and the check fails. | Use 1 test business per account. | #2 |

**Errors and messaging**

The table below lists the gaps in error handling and messaging:

| Gap | What goes wrong in production | What to do | Test with |
| - | - | - | - |
| Format errors shown as a failure of the sub-merchant's KYC | The sub-merchant sees a raw validation message and gives up. | Validate before calling. Map `field` to your input. | #4 |

## 5. Best Integration Practices

These practices apply to every onboarding integration. The **On this page** column says what each one means here.

The table below lists the practices for account creation:

| Topic | What to know | On this page | Test it | Read more |
| - | - | - | - | - |
| Requirements drive the form | Each product's `requirements` is recomputed on every response. Send what is listed. Anything else returns `step_not_due`. | Create returns the first `requirements`. | #2, and #11 on [Update an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/update-account.md) | [Collect Requirements](https://razorpay.com/docs/partners/aggregators/onboarding-api/collect-requirements.md) |
| Identifiers in full | Identity numbers and account numbers come back in full. Registry data such as the account holder's name is not returned. | The sample response has the full PAN and account number. | #4 on [Fetch an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/fetch-account.md) | [Fetch an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/fetch-account.md) |

### Related Information

* [Test Your Integration](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration)
* [Fetch an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/fetch-account.md)
* [Update an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/update-account.md)
* [Actions](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/actions.md)
* [Documents](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/documents.md)
* [Terms and Submission](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/terms-and-submission.md)
* [Needs Clarification](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/needs-clarification.md)
* [Webhooks](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/webhooks.md)
* [Test Values](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/test-values.md)
* [Error Index](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/error-index.md)
