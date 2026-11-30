> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Individual Tests

> Test individual onboarding on Onboarding APIs in Test Mode, including PAN, CKYC and bank verification scenarios.

Available in
🇮🇳 India

An individual is an unregistered business. The owner's PAN is the business identity, and the business name comes from the PAN. This page tests an individual's onboarding from account creation to activation, including the Central KYC Records Registry (CKYC) fetch and video KYC.

Before you start, check that your test credentials and headers work. See [Test Your Integration](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration). Every request and response body is on the API test pages, starting with [Create an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/create-account.md).

## 1. Test Mode Coverage

### Test Mode Differences

The table below compares live mode and test mode for this business type:

| Behaviour | Live mode | Test mode |
| - | - | - |
| PAN and CKYC | The PAN registry confirms the PAN and returns its holder name. The CKYC registry says whether the person has a record. | The PAN you send decides both outcomes, from the [Test Values](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/test-values.md). We return the test business name and match it against the bank account for real. |
| Bank account | A penny drop to the account returns the holder name, which must match the name on the PAN. | The account number decides the outcome. The name match runs for real, so use the bank account from the same test business. |
| Phone and email codes | We send a 6-digit code by SMS and email when you run `send_phone_otp` or `send_email_otp`. The sub-merchant types it into your form. | We send no SMS or email. The action responds as in live mode. The code `000007` verifies. Any other 6 digits is a wrong code. Test mode cannot show whether your sub-merchants receive the messages. |
| The CKYC code | If the person's PAN has a CKYC record, `send_ckyc_otp` sends a code to that record's mobile number. The code fetches the record. | The PAN in the test business decides whether a record exists. We do not send the code. Any 6 digits other than `000000` verifies it. |
| Video KYC | The sub-merchant joins a short video call with a Razorpay agent at the link that `create_video_kyc_link` returns. | The link opens a hosted test page where you pick the call outcome: **Approved**, **Rejected** or **Unable to verify**. No camera or agent is involved. |
| Status webhooks | We send an event when a product moves to `under_review`, `edd_pending`, `needs_clarification`, `activated`, `rejected` or `suspended`. We also send one when requirements change without a call from you, such as an `in_progress` check that settles later. | The same events go to your test mode webhook URL with `mode: test`, a few seconds after each change. |

### What You Can Test

The table below lists what this page tests:

| Area | What to test |
| - | - |
| Activation | The whole journey from account creation to `activated`: scenario 1 step by step and scenario 2 in one call. |
| Video KYC | `edd_pending` to `activated`: scenario 3. |

### Endpoint Coverage in Test Mode

The table below lists the endpoints this business type uses:

| API | Endpoint | Available in test mode |
| - | - | - |
| Create an account | [`POST /v1/accounts`](https://razorpay.com/docs/api/partners/accounts/create) | Available |
| Fetch one account | [`GET /v1/accounts/{account_id}`](https://razorpay.com/docs/api/partners/accounts/fetch) | Available |
| Update an account | [`PATCH /v1/accounts/{account_id}`](https://razorpay.com/docs/api/partners/accounts/update) | Available |
| Send the phone and email codes | [`POST /v1/accounts/{account_id}/actions/send_phone_otp`](https://razorpay.com/docs/api/partners/accounts/run-action) and `…/send_email_otp` | Available |
| Send the CKYC code | [`POST /v1/accounts/{account_id}/actions/send_ckyc_otp`](https://razorpay.com/docs/api/partners/accounts/run-action) | Available |
| Create the video KYC link | [`POST /v1/accounts/{account_id}/actions/create_video_kyc_link`](https://razorpay.com/docs/api/partners/accounts/run-action) | Available |
| Upload a document | [`POST /v1/accounts/{account_id}/documents`](https://razorpay.com/docs/api/partners/accounts/upload-document) | Available |
| Accept the terms and submit | [`PATCH /v1/accounts/{account_id}`](https://razorpay.com/docs/api/partners/accounts/update) with `products.payment_gateway.terms_of_service_acceptance` | Available |

### Webhooks

An onboarding fires the events below. Test mode accounts send them to your test mode webhook URL.

The table below lists each webhook and what to do when it arrives:

| Webhook | Fires when and what to do | In test mode |
| - | - | - |
| `account.product.under_review` | A product was submitted, its video KYC call finished or it was resubmitted after a clarification. Lock the KYC details in your app. | Coming soon (7th December, 2026) |
| `account.product.edd_pending` | The product needs video KYC before review continues. Show the video KYC link. | Coming soon (7th December, 2026) |
| `account.product.needs_clarification` | A reviewer flagged points. Fetch the account and show only those points. | Coming soon (7th December, 2026) |
| `account.product.activated` | The product is live. Turn on payments for the shop. | Coming soon (7th December, 2026) |
| `account.product.rejected` | The application was not approved. Stop offering changes. | Coming soon (7th December, 2026) |
| `account.product.suspended` | An activated product was suspended, and `status_reason` says why. Stop payments and ask for what `requirements` lists. | Coming soon (7th December, 2026) |
| `account.requirements.updated` | Requirements changed without a call from you. A check finished after the response, or the sub-merchant completed a step at a link. Fetch the account and render the requirements again. | Coming soon (7th December, 2026) |
| `account.consent.withdrawn` | The sub-merchant withdrew your access through Razorpay. Stop calling the API for the account. | Coming soon (7th December, 2026) |

### Webhooks Each Scenario Fires

The table below lists the webhooks that key scenarios fire:

| Scenario | Webhooks | In test mode |
| - | - | - |
| 1: Activated | `account.requirements.updated` (as the website check settles), `account.product.activated` | Coming soon (7th December, 2026) |
| 3: Video KYC | `account.requirements.updated` (as the website check settles), `account.product.edd_pending`, `account.requirements.updated`, `account.product.under_review`, `account.product.activated` | Coming soon (7th December, 2026) |
| A failed check | None, because the response carries it. The website check fires `account.requirements.updated`. | Coming soon (7th December, 2026) |

### Before You Trust a Webhook

Follow these rules before you act on any webhook:

* **Verify the signature** on the raw body with your webhook secret before you parse it. Reject anything that fails.
* **Expect repeats.** An event can arrive more than once. Use `X-Razorpay-Event-Id` to process each event once.
* **Expect events out of order.** Compare `payload.account.updated_at`, or fetch the account and act on its current status.
* **Do not wait on webhooks.** The payload carries only what changed: the complete product, with its status and requirements. Fetch the account for the rest, and fetch when an event is late.

### Product Statuses

Take payments only while the product is `activated`. Every status is reachable in test mode.

The table below lists the product statuses:

| Status | Means | Accepts payments | Available in test mode |
| - | - | - | - |
| `created` | The product is on the account | No | Available |
| `in_progress` | Values are coming in. `requirements` lists what is left | No | Available |
| `under_review` | Submitted for Razorpay review | No | Available |
| `edd_pending` | Submitted with video KYC due | No | Available |
| `needs_clarification` | A reviewer flagged points to answer | No | Available |
| `activated` | Live | Yes, in live mode | Available |
| `rejected` | Not approved, with no further changes | No | Available |
| `suspended` | Stopped after being live | No | Available |

## 2. Before You Begin

Set up the following before you start:

* Generate your app's **test** key and secret pair on the Partner Dashboard. The test pair sends every request to test mode. Its key starts with `rzp_test_partner_`.
* Use the same endpoints and request bodies as in live mode. Only the key changes. Every write carries an `X-Idempotency-Key` header.
* Send each input's value at its `field_path`, in the order that `requirements` lists them.
* Subscribe a test mode webhook URL on the Partner Dashboard to receive each scenario's webhooks.

No registry or bank sits on the other end, so the value you send decides each check outcome. We match names for real, so take every value from one test business.

For example, send PAN `ABCPD1234A` and it verifies with the name `Rzp Test QA Merchant`, with `ckyc_fetch` due. Send `ABCPD1234K` and the PAN `verification` is `rejected` with `pan_not_found`.

Keep these rules in mind when you pick values:

* **To succeed**, use test business A or C.
* **You need no real details.** Nothing reaches a registry, a bank or the sub-merchant. Skip the real PAN, bank account, phone and video call.
* **Any other value** fails as if the registry or bank were down, so a typo looks like an outage.

### Test Businesses

Every individual test business uses the Indian Financial System Code (IFSC) `HDFC0123456` for its bank account.

The table below lists the individual test businesses:

| Value | A: CKYC found | B: no CKYC | C: CKYC found | D: no CKYC |
| - | - | - | - | - |
| Name (from the PAN) | `Rzp Test QA Merchant` | `Rzp Test QA Merchant` | `Rohan Kulkarni` | `Zoya Qureshi` |
| PAN | `ABCPD1234A` | `ABCPD7891B` | `ROHPK5163M` | `ZOYPQ7428D` |
| CKYC | Found, so `ckyc_fetch` is due | Not found, so video KYC follows submission | Found | Not found |
| Bank account | `1234567890` | `1234567890` | `5566770004` | `5566770005` |
| Aadhaar files | `AADHAARCKYCCOMPLETE.jpg` | `AADHAARCKYCCOMPLETE.jpg` | `AADHARFRONT_ROHPK5163M.jpg`, `AADHARBACK_ROHPK5163M.jpg` | `AADHARFRONT_ZOYPQ7428D.jpg`, `AADHARBACK_ZOYPQ7428D.jpg` |
| Outcome after submission | `activated` | `edd_pending`, then video KYC | `activated` | `edd_pending`, then video KYC |

Every individual also uses these values:

* Phone and email codes: `000007`.
* CKYC code: any 6 digits other than `000000`.
* Website: `https://curlec.com` with Merchant Category Code (MCC) `5732`.
* Statement descriptor (`statement_descriptor.value`): any value.
* Business-model questions: any option for each question.

To pick another outcome, send one of the [outcome accounts](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/test-values.md#3-after-submission) as the settlement account instead.

## 3. Test Scenarios

This section lists every scenario to run against your integration for this business type before you go live. We group the scenarios by what each one proves. Work down the page in order to cover the integration end to end.

The scenarios fall into 2 groups:

* **Must-build**: The successful path and the outcomes you are almost certain to meet once live. Run these first.
* **Other common scenarios**: Scenarios shared with the other business types, so the same handling must work on every one.

Each scenario's steps end with the webhooks it fires and the status it leaves. In test mode, the webhooks go to your test mode webhook URL.

### 3.1 Must-Build Scenarios

**Live** scenarios work in test mode today. **Coming soon** scenarios are not available in test mode yet.

The table below lists the must-build scenarios:

<table>
  <colgroup>
    <col width="5%" />

    <col width="20%" />

    <col width="20%" />

    <col width="55%" />
  </colgroup>

  <thead><tr><th>#</th><th>Scenario</th><th>Trigger</th><th>What to confirm</th></tr></thead>

  <tbody>
    <tr>
      <td>1</td>
      <td>Activated end to end Live</td>
      <td>Test business A, step by step</td>

      <td>
        <ol>
          <li>Create the account with `country`, the user and `products: { "payment_gateway": { "payment_channels": {} } }`. See [Create an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/create-account.md). Confirm `business_type` and the `verify_owner_phone` and `verify_owner_email` composites are due.</li>
          <li>Run `send_phone_otp` and `send_email_otp`, then send `000007` as `phone_otp` and `email_otp`.</li>
          <li>Send `business_type: individual`, then the PAN `ABCPD1234A` at `business_profile.authorized_person.identity_numbers.individual_pan`.</li>
          <li>Confirm the PAN is `verified` with the name `Rzp Test QA Merchant`, and `ckyc_fetch` is due as `send_ckyc_otp` or `skip_ckyc`.</li>
          <li>Run `send_ckyc_otp`. Confirm its `metadata` has a `request_id` and its `requirements` list `ckyc_otp` and `ckyc_request_id`.</li>
          <li>Send any 6 digits other than `000000` as `individual_ckyc.otp`, with that request ID as `individual_ckyc.request_id`. Confirm `individual_ckyc` is `verified` and no proof of address is due.</li>
          <li>If `requirements` lists `registered_address` or `operational_address`, send them under `business_profile.addresses`. Each is `all_of` its lines, city, state, postal code and country. Otherwise a CKYC record, DigiLocker or a Goods and Services Tax (GST) record fills them.</li>
          <li>Send bank account `1234567890` with IFSC `HDFC0123456` under `bank_accounts.settlements_primary`. Confirm it is `verified`.</li>
          <li>Send the category `ecommerce` with the subcategory `computers_peripheral_equipment_software` (MCC `5732`) and a description.</li>
          <li>Send the website `https://curlec.com` and a statement descriptor at `statement_descriptor.value`.</li>
          <li>The test category, `computers_peripheral_equipment_software`, asks no business-model questions. To test them, see scenario 6 on [Update an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/update-account.md).</li>
          <li>Show Razorpay's terms of service to the sub-merchant. Then send the sub-merchant's `ip` and `device_fingerprint_id` in `products.payment_gateway.terms_of_service_acceptance`. See [Terms and Submission](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/terms-and-submission.md).</li>
          <li>Confirm the response is `activated`.</li>
          <li>Webhooks received: `account.requirements.updated` (as the website check settles), `account.product.activated`.</li>
          <li>Status changes: `in_progress` → `activated`.</li>
        </ol>
      </td>
    </tr>

    <tr>
      <td>2</td>
      <td>Create everything at once Live</td>
      <td>The Create Account sample request in one account creation call</td>

      <td>
        <ol>
          <li>Send the sample request on [Create an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/create-account.md).</li>
          <li>Confirm `201`, with the PAN, the bank account and the statement descriptor `verified`.</li>
          <li>Confirm `requirements` lists `verify_owner_phone`, `verify_owner_email` and `ckyc_fetch`.</li>
          <li>Verify the phone and email. Run `send_ckyc_otp` and send the code with its request ID. Accept the terms.</li>
          <li>Webhooks received: `account.requirements.updated` (as the website check settles), `account.product.activated`.</li>
          <li>Status changes: `in_progress` → `activated`.</li>
        </ol>
      </td>
    </tr>

    <tr>
      <td>3</td>
      <td>No CKYC record: video KYC Live</td>
      <td>Test business B</td>

      <td>
        <ol>
          <li>Run scenario 1 with PAN `ABCPD7891B`. Confirm `ckyc_fetch` is not due and `proof_of_address_for_individual` is.</li>
          <li>Send `AADHAARCKYCCOMPLETE.jpg` as both `aadhaar_front` and `aadhaar_back` in one update. `poa_via_aadhaar_documents` is an `all_of` pair, so the composite clears.</li>
          <li>Accept the terms. Confirm the response is `edd_pending`, with `create_video_kyc_link` due as an `action`.</li>
          <li>Run `create_video_kyc_link`. The link is in its response `metadata`, and the action stays due.</li>
          <li>Open the `url` and pick **Approved**.</li>
          <li>Fetch the account after 5 sec. Confirm `activated`.</li>
          <li>Webhooks received: `account.requirements.updated` (as the website check settles), `account.product.edd_pending`, `account.requirements.updated`, `account.product.under_review`, `account.product.activated`.</li>
          <li>Status changes: `in_progress` → `edd_pending` → `under_review` → `activated`.</li>
        </ol>
      </td>
    </tr>
  </tbody>
</table>

### 3.2 Other Common Scenarios

The table below lists the other common scenarios:

<table>
  <colgroup>
    <col width="5%" />

    <col width="20%" />

    <col width="20%" />

    <col width="55%" />
  </colgroup>

  <thead><tr><th>#</th><th>Scenario</th><th>Trigger</th><th>What to confirm</th></tr></thead>

  <tbody>
    <tr>
      <td>4</td>
      <td>The PAN card instead of the number Coming soon (7th December, 2026)</td>
      <td>`PERSONALPANFRONT.jpg`</td>

      <td>
        <ol>
          <li>Upload the file with `type: individual_pan_document`. See [Documents](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/documents.md).</li>
          <li>Attach its `id` at `business_profile.authorized_person.documents.individual_pan_document`.</li>
          <li>Confirm the card is `verified` and `individual_pan` cleared.</li>
          <li>Webhooks received: none.</li>
          <li>Status changes: none. The product stays `in_progress`.</li>
        </ol>
      </td>
    </tr>
  </tbody>
</table>

## 4. Common Integration Gaps

These mistakes most often stall an onboarding or leave an account in the wrong state after go-live. **Test with** points to the scenario that proves you handled each one.

**Requirements and Values**

The table below lists gaps in handling requirements and values:

| Gap | What goes wrong in production | What to do | Test with |
| - | - | - | - |
| Mixing test businesses | The bank name match fails. It looks like a bug. | Use one test business per account. | Scenario 1 |
| A fixed form per business type | A requirement added after a failed check or review never reaches the sub-merchant. | Render `requirements` as returned, after every response. | Scenario 2 |

**Status and Webhooks**

The table below lists gaps in handling status and webhooks:

| Gap | What goes wrong in production | What to do | Test with |
| - | - | - | - |
| No path for video KYC | Sub-merchants without a CKYC record never activate. | Show the link when `create_video_kyc_link` is due, and keep it one tap away until it clears. | Scenario 3 |

## 5. Best Integration Practices

These practices apply to every onboarding integration. **On this page** says what each one means here. **Test it** points to the scenario that tests it.

The table below lists the best integration practices:

| Topic | What to know | On this page | Test it | Read more |
| - | - | - | - | - |
| Requirements per business type | The business type decides every other requirement, and it locks once the PAN verifies. | Send `business_type: individual` and the owner's PAN. An individual sends no business name or Goods and Services Tax Identification Number (GSTIN). | Scenario 1 | [Fetch an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/fetch-account.md) |
| Actions, then values | A requirement with `requirement_type: action` names an action to run. Its response lists what is due next, such as a code to send or a link the sub-merchant completes. | The CKYC code, video KYC and the ₹1 UPI link all come as actions. | Scenario 1 | [Actions](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/actions.md) |

### Related Information

* [Test Your Integration](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration)
* [Proprietorship](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/proprietorship.md)
* [Private Limited](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/private-limited.md)
* [Public Limited](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/public-limited.md)
* [Other Business Types](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/other-business-types.md)
* [Test Values](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/test-values.md)
* [Error Index](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/error-index.md)
* [Create an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/create-account.md)
* [Fetch an Account](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/fetch-account.md)
* [Terms and Submission](https://razorpay.com/docs/partners/aggregators/onboarding-api/test-integration/terms-and-submission.md)
