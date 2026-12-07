> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Disputes: How to Test Your Integration

> Test receiving, contesting and accepting disputes through the Disputes APIs and webhooks in Test Mode.

Available in
🇮🇳 India

In live mode, a dispute starts when your customer's bank questions a payment. Your Test Mode account comes with test disputes already created, so you can start testing straight away. Fetch, contest and accept work as they do in live mode. Your test disputes have `deduct_at_onset: false`, so nothing was deducted when they were created. If a dispute is lost or you accept it, the amount is deducted then and your settlement numbers change.

For request and response formats, see the [Disputes API reference](https://razorpay.com/docs/api/disputes). For webhook payloads, see [Disputes Webhook Events](https://razorpay.com/docs/webhooks/disputes.md).

## 1. Test Mode Coverage

### How live mode and test mode differ

| Behaviour | Live mode | Test mode |
| - | - | - |
| How a dispute starts | The customer's bank raises it. You receive `payment.dispute.created`. | Test disputes are already in your Test Mode account. See [Your test disputes](#2-1-your-test-disputes). |
| Deadline (`respond_by`) | Set from the bank's timeline. | Already set on each test dispute. |
| The bank's decision | Within 15 to 30 days, the dispute moves to `won` or `lost`. | Live only. A dispute you submit stays `under_review`. See [How outcomes happen](#2-2-how-outcomes-happen). |
| Deduction | The disputed amount is deducted when the dispute is `lost`. On some disputes it is deducted as soon as the dispute is created, and credited back if you win. | Your test disputes have `deduct_at_onset: false`: `amount_deducted` stays `0` until the dispute is `lost` or you accept it. Then the amount is deducted and your settlement numbers change. |
| Fees | Pre-arbitration and arbitration fees show in `fee`. | Same, on test disputes. |
| Webhooks | Sent to your live webhook URL. | Same events and payloads, sent to your Test Mode webhook URL. `payment.dispute.action_required` is live only. |

### What you can test

| Area | What you can test |
| - | - |
| Receiving | Finding your test disputes with Fetch All Disputes, recording them, and alerting your team before `respond_by`. |
| Fetching | One dispute by ID and all disputes, with `reason`, `fee` and `is_balance_sufficient`. |
| Contesting | Drafts, submits, full and partial contests, and every published contest error. Requests for more evidence are live only. |
| Accepting | Accepting an open dispute, and every published accept error. |
| Money | `amount_deducted` on accepted disputes, and dispute fees. |
| Webhooks | `under_review` when you submit, and `lost` when you accept. The others are live only. |

### Endpoint coverage in test mode

| API | Endpoint | Available on test mode |
| - | - | - |
| Fetch All Disputes | `GET /v1/disputes` | Available |
| Fetch a Dispute With ID | `GET /v1/disputes/:id` | Available |
| Contest a Dispute | `PATCH /v1/disputes/:id/contest` | Available |
| Accept a Dispute | `POST /v1/disputes/:id/accept` | Available |
| Upload a document | `POST /v1/documents`, `purpose: dispute_evidence` | Available |

### Webhooks: what fires, and what it lets you decide

| Webhook | Fires when | What it lets you decide | In test mode |
| - | - | - | - |
| `payment.dispute.created` | A dispute is raised against a payment. | Record it and alert your team with `respond_by`. | Live only |
| `payment.dispute.under_review` | You submit evidence. | The dispute is with the bank. | Available |
| `payment.dispute.action_required` | The evidence is insufficient, unreadable or doesn't match the contested amount. | Alert your team again and add evidence. | Live only |
| `payment.dispute.won` | You win the dispute. | Close the case. | Live only |
| `payment.dispute.lost` | You lose or accept the dispute. | Book the loss from `amount_deducted`. | Available |
| `payment.dispute.closed` | The dispute is closed. | Close the case. | Live only |

**Which webhooks each scenario fires**

| Scenario | Webhooks |
| - | - |
| Dispute created (live only) | `payment.dispute.created` |
| Contest saved as a draft | None |
| Contest submitted | `payment.dispute.under_review` |
| More evidence needed (live only) | `payment.dispute.action_required` |
| Won (live only) | `payment.dispute.won` |
| Lost, or accepted | `payment.dispute.lost` |
| Closed (live only) | `payment.dispute.closed` |
| Request rejected | None. Read the API error. |

> [!NOTE]
>
> **Handy tip.** A webhook can arrive more than once. Process each `x-razorpay-event-id` once. See [Validate and Test Webhooks](https://razorpay.com/docs/webhooks/validate-test.md).

### Dispute states

You can contest or accept only while a dispute is `open`, and only until `respond_by`.

| State | Means | Contest? | Accept? | Webhook |
| - | - | - | - | - |
| `open` | Indicates that the dispute has been created. | Yes | Yes | `created` |
| `under_review` | Indicates that the issuing bank is reviewing the dispute. | No | No | `under_review` |
| `won` | Indicates that the bank has accepted the remedial documents, and you have won the chargeback. | No | No | `won` |
| `lost` | Indicates that the bank did not accept the remedial documents, and you have lost the chargeback. | No | No | `lost` |
| `closed` | Indicates that the fraudulent transaction was closed after you provided either the transaction details or made a refund to the customer. | No | No | `closed` |

## 2. Before you begin

* Generate Test Mode API keys. Keep them on your server, never in code or in an app.
* Use the same endpoints and request bodies as in live mode. Only the keys change.
* If you are a partner testing on behalf of a sub-merchant, send the `X-Razorpay-Account` header with the sub-merchant's account ID on every request. Without it, the request fails with 401 `Authentication failed`.
* Send every amount in currency subunits.
* Add a Test Mode webhook URL and secret, and subscribe to all six `payment.dispute.*` events.
* Your test disputes are already in your Test Mode account. See [Your test disputes](#2-1-your-test-disputes).
* Upload evidence with the [Documents API](https://razorpay.com/docs/api/documents), `purpose: dispute_evidence`.

### 2.1 Your test disputes

Your Test Mode account already has test disputes on test payments, ready for every scenario below. Find them with Fetch All Disputes.

| Dispute | What it is | Used in |
| - | - | - |
| A | Open chargebacks for the full amount of a ₹100 payment. Use a new one for each scenario that ends a dispute. "A new dispute like A" means another of these. | Most scenarios |
| B | An open chargeback for ₹40 of a ₹100 payment (`amount: 4000`). | #25 |
| C | An open pre-arbitration on a chargeback that was won. | #4, #9 |
| D | A chargeback whose `respond_by` has passed. | #20, #28 |
| E | A chargeback that was won. | #21, #26 |

All of them have `deduct_at_onset: false`, so `amount_deducted` is `0` while a dispute is `open`.

### 2.2 How outcomes happen

As in live mode, contest with `action: submit` moves a dispute to `under_review`, and accept moves it to `lost` at once. The bank's decision after review, `won` or `lost`, and requests for more evidence happen in live mode only (#16, #19).

### 2.3 Read the error object

Dispute API errors return the standard error object:

```json theme={null}
{
  "error": {
      "code": "BAD_REQUEST_ERROR",
      "description": "The id provided does not exist",
      "source": "business",
      "step": "payment_initiation",
      "reason": "input_validation_failed",
      "metadata": {}
  }
}
```

| HTTP | Meaning |
| - | - |
| 400 | The request is invalid, or the dispute's ID, status or deadline doesn't allow the action. `description` says which. |
| 401 | `The api key provided is invalid` |
| 401 | `Authentication failed`: a partner request without the `X-Razorpay-Account` header. |

A rejected request fires no webhook and doesn't change the dispute.

## 3. Scenarios to Test Your Integration

Scenarios are grouped by API, in the order you'll use them: fetch, list, then contest or accept. Every test dispute has `deduct_at_onset: false`, shown in each trigger.

**Must-have.** These scenarios cover the core flow and how a dispute usually ends. Run them first.

**Other scenarios.** Partial amounts, drafts, more evidence, escalations, fees and reconciliation.

**Error scenarios.** Requests the API rejects, with the published error. Also confirm that the dispute didn't change and no webhook fired.

**Not available in test mode.** Live-only behaviour. Check it on your first live disputes.

### 3.1 Fetch a Dispute With ID

`GET /v1/disputes/:id`

Fetch before you act on any webhook. The response includes `reason`, `fee` and `is_balance_sufficient`.

| # | Scenario | Trigger / setup | Steps to follow |
| - | - | - | - |
| 1 | Fetch a new dispute **Must-have** | Dispute A `deduct_at_onset: false` | Confirm `status: open`, `respond_by` in the future, and `evidence.amount` equal to the dispute amount, returned as a string. Nothing is deducted: `amount_deducted` is not returned, and your balance shows no deduction. |
| 2 | Read the dispute reason **Must-have** | Dispute A `deduct_at_onset: false` | Confirm `reason.code` equals `reason_code`, and `reason` carries the network, its code and description, the category and, when there are suggestions, `suggested_evidence_documents`. Show the suggested documents in your team's alert. |
| 3 | Check the balance | Dispute A `deduct_at_onset: false` | Confirm `is_balance_sufficient` is present. If `false`, alert finance to add funds before the dispute is decided. If missing, treat the balance as unknown. |
| 4 | Read the dispute fee | Dispute C `deduct_at_onset: false` | Confirm `phase: pre_arbitration`. Where fees apply, confirm `fee.phase: pre_arbitration`, `fee.amount`, `fee.currency` and `fee.reversed: false`. No fee charged means no `fee`. |
| 5 | Follow a dispute after you submit | The dispute submitted in #15 `deduct_at_onset: false` | Fetch after `payment.dispute.under_review`: `status: under_review` and `evidence.submitted_at` set. The response matches the published example. |

**Error scenarios**

| # | Scenario | Trigger / setup | Error object | Steps to follow |
| - | - | - | - | - |
| 6 | ID that doesn't exist or isn't yours | A made-up `disp_` ID, another account's dispute, a `pay_` ID, a test dispute with live keys `deduct_at_onset: false` | 400 `code` `BAD_REQUEST_ERROR` `description` `The id provided does not exist` | Fetch each. Confirm your system doesn't retry. |
| 7 | Malformed ID | Not 14 characters after `disp_`, or with symbols `deduct_at_onset: false` | 400 `description` `_id is not a valid id.` | Fetch it. |

### 3.2 Fetch All Disputes

`GET /v1/disputes`

Your reconciliation job, and your fallback when a webhook is late. Each item includes `reason`, `fee` and `is_balance_sufficient`.

| # | Scenario | Trigger / setup | Steps to follow |
| - | - | - | - |
| 8 | List and match your records **Must-have** | Your test disputes A to D `deduct_at_onset: false` | Confirm `entity: collection`, `has_more`, and `count` equal to the number of `items` (`count` is a string). Each item's `id`, `payment_id`, `amount`, `status`, `phase` and `respond_by` match your records. Items with nothing deducted have no `amount_deducted`. |
| 9 | Reason, fee and balance on each item **Must-have** | Your test disputes, including C `deduct_at_onset: false` | Confirm each item has `reason` and `is_balance_sufficient`, and C has `fee` where fees apply. Values match Fetch by ID. |
| 10 | Page through the list | Five or more disputes `deduct_at_onset: false` | `count: 2`, then `skip: 2` and `skip: 4`. Confirm no duplicates and no gaps. |
| 11 | Filter by creation time | Your test disputes `deduct_at_onset: false` | Send `from` and `to` (Unix timestamps) around their `created_at`. Only disputes created in that window come back. A window before them returns none. |
| 12 | Catch a missed webhook | Your test disputes, before your system has recorded them `deduct_at_onset: false` | Your daily Fetch All job finds each one and records it once. Running the job again doesn't create a second record. |
| 13 | Test and live stay apart | Your test disputes `deduct_at_onset: false` | Fetch all with live keys. None of your test disputes appear. |

**Error scenarios**

| # | Scenario | Trigger / setup | Error object | Steps to follow |
| - | - | - | - | - |
| 14 | Invalid API key | A wrong key secret `deduct_at_onset: false` | 401 `description` `The api key provided is invalid` | Confirm your job alerts on 401 instead of retrying in a loop. |

### 3.3 Contest a Dispute

`PATCH /v1/disputes/:id/contest`

Only while `open` and before `respond_by`. Only `action: submit` sends evidence for review. A draft is never submitted automatically.

| # | Scenario | Trigger / setup | Steps to follow |
| - | - | - | - |
| 15 | Submit evidence **Must-have** | Dispute A and an uploaded document `deduct_at_onset: false` | Contest with `action: submit`, a `summary` of up to 1000 characters, and the document under the right proof type. Confirm `under_review`, `evidence.submitted_at` set and `payment.dispute.under_review`. |
| 16 | The bank's decision | **Live only.** | After you submit, the bank decides. On `payment.dispute.won`, confirm `amount_deducted: 0`. On `payment.dispute.lost`, confirm `amount_deducted` equal to the dispute amount and the same deduction in your settlement numbers, then book the loss. |
| 17 | Save a draft, then submit | A new dispute like A `deduct_at_onset: false` | Contest with `action: draft`, one document in each of the ten proof lists and one `others` entry with a `type`. Confirm `open`, `submitted_at: null`, no webhook, and each document under its field. Contest again without `action` and get the same result. Then submit, and confirm `under_review`. |
| 18 | Partial contest | A new dispute like A (`amount: 10000`) `deduct_at_onset: false` | Submit with `"amount": 9000`. Confirm `evidence.amount: 9000`. If the bank rules for you, `amount_deducted` will be 1000, the part you didn't contest. |
| 19 | More evidence needed | **Live only.** A test dispute doesn't move back to `open`. | On live disputes: when `payment.dispute.action_required` arrives, alert your team, add evidence and submit again before `respond_by`. |

**Error scenarios**

| # | Scenario | Trigger / setup | Error object | Steps to follow |
| - | - | - | - | - |
| 20 | Miss the deadline **Must-have** | Dispute D `deduct_at_onset: false` | 400 `description` `Action not allowed as deadline to respond has elapsed.` | Contest it. |
| 21 | Dispute not open | Dispute E (won), the dispute from #23 (lost), and the one from #15 (under review) `deduct_at_onset: false` | 400 `description` `Action not allowed when dispute is in won status.` (or `lost`, `under_review`) | Contest each. |
| 22 | Invalid contest request | A new dispute, with each of: `amount` 1 subunit over the dispute amount · `"action": "submitted"` · a made-up `doc_` ID · an unlisted field such as `invalid_proof_type` `deduct_at_onset: false` | 400 `description`, in order: `contest amount cannot be greater than dispute amount.` · `The selected action is invalid.` · `Invalid file id provided or merchant is unauthorized to access the fileId(s) provided` · `invalid_proof_type is/are not required and should not be sent.` | Send each on its own. Confirm the dispute stays `open`. |

### 3.4 Accept a Dispute

`POST /v1/disputes/:id/accept`

Moves an `open` dispute to `lost` at once. It can't be undone.

| # | Scenario | Trigger / setup | Steps to follow |
| - | - | - | - |
| 23 | Accept an open dispute **Must-have** | A new dispute like A `deduct_at_onset: false` | Accept with no body. Confirm 200, `status: lost`, `amount_deducted` equal to the dispute amount, `payment.dispute.lost`, and the same deduction in your settlement numbers. Book the loss. |
| 24 | Accept is final | The dispute from #23 `deduct_at_onset: false` | Contest it. Confirm 400 `Action not allowed when dispute is in lost status.` and that it is still `lost`. |
| 25 | Accept part of a payment | Dispute B (`amount: 4000`) `deduct_at_onset: false` | Accept it. Confirm `amount_deducted: 4000`, not the payment amount, and a 4000 deduction in your settlement numbers. |

**Error scenarios**

| # | Scenario | Trigger / setup | Error object | Steps to follow |
| - | - | - | - | - |
| 26 | Already decided | The dispute from #23 (lost) and dispute E (won) `deduct_at_onset: false` | 400 `description` `Action not allowed when dispute is in lost status.` (or `won`) | Accept each. |
| 27 | Under review | A submitted dispute `deduct_at_onset: false` | 400 `description` `Action not allowed when dispute is in under_review status.` | Accept it. |
| 28 | After the deadline | Dispute D `deduct_at_onset: false` | 400 `description` `Action not allowed as deadline to respond has elapsed.` | Accept it. |
| 29 | Request body sent | A new dispute like A `deduct_at_onset: false` | 400 `description` `invalid_proof_type is/are not required and should not be sent.` | Accept with `{"invalid_proof_type": ["doc_…"]}`. Accept takes no parameters. |

### 3.5 Not available in test mode

| # | Scenario | Label | What your integration has to do, and what to check |
| - | - | - | - |
| 30 | Real decision times | Live only | Banks decide within 15 to 30 days. Keep `under_review` disputes open that long without timing out. |
| 31 | Disputes raised by a bank | Live only | Start your workflow from `payment.dispute.created`, not from your test data. |
| 32 | Deductions in settlement reports | Live only | Match each settlement-report deduction to `amount_deducted`, and each fee to `fee.amount`. |

## 4. Common Integration Gaps to Avoid

**Deadlines**

| Gap | What goes wrong in production | What to do |
| - | - | - |
| `respond_by` not tracked | Contest and accept are refused after the deadline. | Store `respond_by` from `payment.dispute.created` and alert your team well before it. |
| A draft treated as a response | The deadline passes with evidence still in draft. | Contest with `action: submit` and confirm `under_review`. |
| `action_required` ignored | The bank needed more evidence and nobody acted. | Subscribe to `payment.dispute.action_required` and submit again. |

**Evidence**

| Gap | What goes wrong in production | What to do |
| - | - | - |
| Submitting without a document | The submit is refused. | Attach at least one document ID. |
| Fields not in the API reference | Refused with `invalid_proof_type is/are not required and should not be sent.` | Send only the listed proof types. Put anything else under `others` with a `type`. |
| Summary over 1000 characters | The contest is refused. | Keep it short. Put detail in an `explanation_letter` document. |
| Generic evidence | The bank rules against you. | Follow the [evidence guide](https://razorpay.com/docs/payments/disputes/submit-evidence.md) for the `reason_code`. |

**Money and status**

| Gap | What goes wrong in production | What to do |
| - | - | - |
| Accept called by mistake | The dispute is lost and the amount deducted, irreversibly. | Put accept behind a confirmation. Call it only on `open` disputes. |
| Deduction booked from `status` | A partial contest that is won still has a deduction. A dispute with `deduct_at_onset: true` is deducted while it is still `open`. | Book from `amount_deducted`. |
| Fees ignored | Your books miss a pre-arbitration fee, or a fee credited back. | Book `fee.amount` separately. Check `fee.reversed`. |
| `is_balance_sufficient` ignored | Your balance can't cover a dispute you lose. | When it's `false`, alert finance to add funds. |
| `under_review` treated as final | The dispute comes back with `action_required`. | Only `won`, `lost` and `closed` are final. |

**Webhooks and the Fetch APIs**

| Gap | What goes wrong in production | What to do |
| - | - | - |
| Duplicate webhooks processed twice | Double alerts, or a loss booked twice. | Process each `x-razorpay-event-id` once. |
| Events trusted in arrival order | An older event overwrites a newer status. | Fetch the dispute before acting. |
| No fallback for late webhooks | A dispute raised during downtime is never worked on. | Run Fetch All Disputes daily against your records. |

## 5. Best Integration Practices

| Topic | What to know | On disputes | Test it | Read more |
| - | - | - | - | - |
| Webhooks and Fetch APIs | Verify `X-Razorpay-Signature` against the raw body. Process each event once. | Subscribe to all six events. Run Fetch All Disputes daily. | 8, 12 | [Validate and Test Webhooks](https://razorpay.com/docs/webhooks/validate-test.md) |
| Deadlines | You can respond only until `respond_by`. | Alert your team from `respond_by`. | 20, 28 | [Chargeback fees and penalties](https://razorpay.com/docs/payments/disputes/chargeback-fees-and-penalties.md) |
| Money | `amount_deducted` is the amount taken from your balance. | Book losses from `amount_deducted` and fees from `fee.amount`. | 23, 25 | [About Disputes](https://razorpay.com/docs/payments/disputes) |
| Evidence that wins | Evidence has to answer the dispute's reason. | Start from `reason.suggested_evidence_documents`. | 2, 15, 17 | [Submit evidence](https://razorpay.com/docs/payments/disputes/submit-evidence.md) |
| Customer data in evidence | Evidence often holds names, addresses and messages. | Upload only what the dispute needs. Never passwords, OTPs or full card numbers. | — | [Documents API](https://razorpay.com/docs/api/documents) |
| API keys | Your key secret can accept disputes. | Keep keys on your server, in environment variables or a secrets manager. | 14 | [Authentication](https://razorpay.com/docs/api/authentication.md) |
| Preventing chargebacks | The cheapest dispute is the one that never happens. | — | — | [Chargeback types and prevention](https://razorpay.com/docs/payments/disputes/chargeback-types-and-prevention.md) |

## 6. Go-Live Checklist

* Every **Must-have** scenario passes (1, 2, 8, 9, 15, 20, 23), plus every other scenario that applies to you.
* Live keys, and a live webhook URL and secret subscribed to all six dispute events, are in place.
* Webhook signatures are verified, and duplicates are ignored by `x-razorpay-event-id`.
* Your team is alerted from `respond_by`, early enough to gather evidence.
* Only `action: submit` counts as a response.
* Accept sits behind a confirmation.
* Losses are booked from `amount_deducted`, including on `open` disputes, and fees from `fee.amount`.
* Finance is alerted when `is_balance_sufficient` is `false`.
* Fetch All Disputes runs daily and matches your records.

### Related Information

* [Disputes API reference](https://razorpay.com/docs/api/disputes)
* [Disputes Webhook Events](https://razorpay.com/docs/webhooks/disputes.md)
* [About Disputes](https://razorpay.com/docs/payments/disputes)
* [Submit evidence](https://razorpay.com/docs/payments/disputes/submit-evidence.md)
* [Test card details](https://razorpay.com/docs/payments/payments/test-card-details.md)
* [Test your S2S integration: overview](https://razorpay.com/docs/payments/payment-gateway/s2s-integration/test-s2s.md)
