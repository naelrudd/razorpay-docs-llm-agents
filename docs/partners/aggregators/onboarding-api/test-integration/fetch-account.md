> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch Account Tests

> Test fetching sub-merchant account on Onboarding APIs in Test Mode.

Available in
🇮🇳 India

Fetch sub-merchant account in test mode, read their requirements and follow each product's status before you go live.

`GET /v1/accounts/{account_id}` returns the account, the `verification` of each element and each product's `status` and `requirements`. Fetch to see the account's current state at any time. Webhooks tell you when it changes.

Start with the [overview](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration) for test credentials and headers.

## 1. Test Mode Coverage

### Test Mode Differences

The table below lists how fetching and listing behave in each mode:

| Behaviour | Live mode | Test mode |
| - | - | - |
| The fetch response | The account, its verifications and its requirements. | The same response as live mode, for accounts created in test mode. |
| Checks that run after the response | A check, such as the website check, can take much longer to settle. | The check settles a few seconds after the response. |
| Review after submission | A review can take hours. `under_review` can stay until a reviewer acts. | The outcome of a review arrives about 5 sec after submission. |

### What You Can Test

The table below lists the areas to test on these endpoints:

| Area | What to test | In test mode |
| - | - | - |
| Fetch an account | The account, its verifications and its requirements | Available |
| Requirements | `id`, `requirement_code`, `requirement_level`, `requirement_type`, `requirement_reason`, `field_path`, `value_type`, `options`, `fulfillment_criteria`, `sub_requirements` and `status`, recomputed on every fetch as in live mode | Available |
| Status changes | Checks that settle after the response, and the product's status after submission | Available |
| Identifiers | Identity numbers and account numbers in full, as in live mode | Available |

## 2. Before You Begin

Prepare the following before you run the scenarios:

* Create an account, as in scenario 1 on [Create an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/create-account.md).

### Fetch an Account

The response below is Ananya Iyer's account with the phone, email, PAN, Central KYC Records Registry (CKYC) record, bank account and category verified. Only `accept_terms_of_service` is still due.

```bash Curl theme={null}
curl -X GET https://api.razorpay.com/v1/accounts/acc_U43Ub73dBLZCiQ \
-u rzp_test_partner_[CLIENT_ID]:[CLIENT_SECRET]
```

> [accordion] Fetch Response: HTTP 200
>
> ```json Response theme={null}
> {
>   "id": "acc_U43Ub73dBLZCiQ",
>   "country": "IN",
>   "user": {
>     "email": "ananya.iyer@example.com",
>     "phone": "+916011753101",
>     "name": "Ananya Iyer",
>     "is_email_verified": true,
>     "is_phone_verified": true,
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
>       "individual_ckyc": {
>         "type": "individual_ckyc",
>         "value": "70000000020001",
>         "verification": {
>           "status": "verified"
>         },
>         "metadata": {
>           "ckyc_mobile": "XXXXXX0011"
>         },
>         "is_skipped": false
>       },
>       "individual_pan": {
>         "type": "individual_pan",
>         "value": "AANPI2846K",
>         "verification": {
>           "status": "verified"
>         },
>         "is_skipped": false
>       }
>     },
>     "documents": {
>       "aadhaar_back": {
>         "id": "file_U44KEOvj1H7zc2",
>         "type": "aadhaar_back",
>         "verification": {
>           "status": "verified"
>         },
>         "metadata": {
>           "source": "ckyc"
>         }
>       },
>       "aadhaar_front": {
>         "id": "file_U44KEOvj1H7zc2",
>         "type": "aadhaar_front",
>         "verification": {
>           "status": "verified"
>         },
>         "metadata": {
>           "source": "ckyc"
>         }
>       }
>     },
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
>     "addresses": [
>       {
>         "type": "registered_address",
>         "line1": "No 12, 3rd Main Road, Indiranagar",
>         "city": "Bengaluru",
>         "state": "KA",
>         "postal_code": "560038",
>         "country": "IN"
>       },
>       {
>         "type": "operational_address",
>         "line1": "No 12, 3rd Main Road, Indiranagar",
>         "city": "Bengaluru",
>         "state": "KA",
>         "postal_code": "560038",
>         "country": "IN"
>       }
>     ],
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
>           "id": "req_U1cRDtbhIWQke8",
>           "requirement_code": "accept_terms_of_service",
>           "requirement_level": "mandatory",
>           "requirement_type": "input",
>           "description": "Accept the terms of service: send device_fingerprint_id and ip to submit the product.",
>           "field_path": "products.payment_gateway.terms_of_service_acceptance",
>           "metadata": {
>             "required": [
>               "ip",
>               "device_fingerprint_id"
>             ]
>           }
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
>       "updated_at": 1795535592
>     }
>   },
>   "created_at": 1795532659,
>   "updated_at": 1795535592
> }
> ```

Know more about the [response parameters](https://razorpay.com/docs/api/partners/accounts/fetch.md).

## 3. Test Scenarios

Work through these scenarios in order. Each row gives the trigger to send and what to confirm in the response.

### 3.1 Scenarios

**Live** scenarios work in test mode today. **Coming soon** scenarios are not available in test mode yet.

The table below lists 5 scenarios, all live:

<table>
  <colgroup>
    <col width="6%" />

    <col width="22%" />

    <col width="24%" />

    <col width="48%" />
  </colgroup>

  <thead><tr><th>#</th><th>Scenario</th><th>Trigger</th><th>What to confirm</th></tr></thead>

  <tbody>
    <tr><td>1</td><td>Fetch the account Live</td><td>An account from scenario 1 on [Create an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/create-account.md)</td><td>Call `GET /v1/accounts/{account_id}`. Confirm it matches the account-creation response.</td></tr>
    <tr><td>2</td><td>Read requirements Live</td><td>The account in the [fetch response](#fetch-an-account)</td><td>For each item, read `requirement_code`, `requirement_type` and `requirement_level`. Read an input's `field_path`, `value_type` and `options`. Read a composite's `fulfillment_criteria` and `sub_requirements`. Render 1 form field per input and 1 button per action. Render a composite's sub-requirements by its criteria: 1 choice for `one_of`, at least one for `any_of` and every one for `all_of`.</td></tr>
    <tr><td>3</td><td>Unknown account Live</td><td>`acc_DoesNotExist01`</td><td>Confirm `404 not_found` with `field: id`.</td></tr>
    <tr><td>4</td><td>Identifiers come back in full Live</td><td>An account with a verified PAN and bank account</td><td>Confirm `individual_pan.value` is `ABCPD1234A` and the API returns the full account number. Confirm no holder name comes back.</td></tr>
    <tr><td>5</td><td>Requirements change with the checks Live</td><td>PAN `ABCPD7891B` (no CKYC record)</td><td>Send the PAN. Confirm `ckyc_fetch` is not due, unlike for `ABCPD1234A`. Confirm `proof_of_address_for_individual` is due.</td></tr>
  </tbody>
</table>

### 3.2 Scenario Details

The details below expand the scenarios that need more than one step:

> [accordion] 2. Read Requirements
>
> **Before you begin:** Complete the earlier steps on the account, so it matches the [fetch response](#fetch-an-account).
>
> **How to test:** Fetch the account, as in the [fetch request](#fetch-an-account).
>
> **Expected result:** Each requirement is 1 thing to do. `requirement_type` says whether to send a value (`input`), run an action (`action`) or answer a composite. Answer a composite's `sub_requirements` as its `fulfillment_criteria` says. The response also shows the following:
>
> * `user.is_phone_verified` and `user.is_email_verified` are `true`.
> * The PAN, the CKYC record, the bank account and the statement descriptor are `verified`.
> * `accept_terms_of_service` is the only requirement left. It is an `input` at `products.payment_gateway.terms_of_service_acceptance`.
>
> **Your integration should:** Render the form from `requirements` as returned. Show `description`. Branch on each element's `verification.error_code` when a check fails.

> [accordion] 4. Identifiers Come Back in Full
>
> **Before you begin:** Use an account with a verified PAN and bank account.
>
> **Expected result:** The PAN and the account number come back in full, as in the fetch response. The CKYC record shows `value: null`, with `ckyc_mobile` in its `metadata`. The holder's name from the bank is not returned. Addresses from registries are not returned. The PAN's name comes back as `business_name`.
>
> **Your integration should:** Show these values only to the sub-merchant. Delete what you collected once Razorpay has it, as your agreement sets. Fetch the account to show them again.

### 3.3 Errors to Handle

Every error returns the same object. Branch on `error.reason` and `error.field`, because the description can change. The [overview](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration) lists the errors every operation shares.

The table below lists the errors these endpoints return:

| Trigger | HTTP | `error.reason` | `error.field` |
| - | - | - | - |
| An account ID that is not yours, or does not exist | 404 | `not_found` | `id` |

## 4. Common Integration Gaps

These mistakes most often stall an onboarding or leave an account in the wrong state after go-live. The **Test with** column points to the scenario that proves you have handled each one.

**Status and requirements**

The table below lists the gaps in reading status and requirements:

| Gap | What goes wrong in production | What to do | Test with |
| - | - | - | - |
| Hard-coded requirements | A sub-merchant without a CKYC record is asked for a code that never arrives. | Read `requirements` after every response. | #5 |

### Related Information

* [Test Your Integration](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration)
* [Create an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/create-account.md)
* [Update an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/update-account.md)
* [Actions](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/actions.md)
* [Documents](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/documents.md)
* [Terms and Submission](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/terms-and-submission.md)
* [Needs Clarification](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/needs-clarification.md)
* [Webhooks](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/webhooks.md)
* [Test Values](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/test-values.md)
* [Error Index](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/error-index.md)
