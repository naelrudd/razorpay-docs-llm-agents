> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Request Entity

> Entity parameters and sample code for the Orders Review Update Request API.

Available in
🇮🇳 India

An update request asks a customer to reconsider a submitted review. You create it through [Create an Update Request](https://razorpay.com/docs/api/orders/reviews/create-update-request.md), and it is returned nested on the review at `reviews[].update_request`. There can be at most one update request per review, ever. Update requests apply to `product` reviews only.

The Update Request entity has the following parameters:

```json Entity theme={null}
{
  "id": "ordrvu_Ndx5aQ8mLp01xy",
  "entity": "order.review.update_request",
  "review_id": "ordrev_Ndx6bRq2Xw44kl",
  "status": "created",
  "rating_at_request": 2,
  "created_at": 1753003200,
  "sent_at": null,
  "opened_at": null,
  "completed_at": null,
  "expires_at": null,
  "updated_rating": null,
  "rating_delta": null
}
```

**id** `string`

The unique identifier of the update request. The prefix is `ordrvu_`.

**entity** `string`

Name of the entity. Here, it is `order.review.update_request`.

**review\_id** `string`

The `order.review` this request targets.

**status** `string`

The status of the update request. Possible values:

* `created`: Merchant triggered it. Queued; the message goes out in the next send window, never on the click itself.
* `sent`: Handed to the provider. The expiry window starts.
* `opened`: The customer followed the message's link.
* `updated`: Terminal. The customer revised the targeted review; `rating_delta` records the outcome.
* `declined`: Terminal. The customer chose to keep the review as it is.
* `expired`: Terminal. The window passed with no outcome.

**rating\_at\_request** `integer`

The review's rating when the merchant triggered the request. This is the baseline for `rating_delta`.

**created\_at** `integer`

Indicates the Unix timestamp when the update request was created.

**sent\_at** `integer`

Unix timestamp when the message was handed to the provider. `null` until then.

**opened\_at** `integer`

Unix timestamp when the customer followed the message's link. `null` until then.

**completed\_at** `integer`

Unix timestamp when the request reached a terminal state. `null` until then.

**expires\_at** `integer`

Unix timestamp when the customer's window to act closes. Set when the request is sent. `null` until then.

**updated\_rating** `integer`

The revised rating. Set when the status is `updated`. `null` otherwise.

**rating\_delta** `integer`

The change in rating against `rating_at_request`. Set when the status is `updated`. `null` otherwise.

## Update request lifecycle

The transitions are:

* `created` to `sent` to `opened` to `updated` or `declined`.
* `sent` or `opened` to `expired`.

| Status | Meaning |
| - | - |
| `created` | Merchant triggered it. Queued; the message goes out in the next send window, never on the click itself. |
| `sent` | Handed to the provider. The expiry window starts. |
| `opened` | The customer followed the message's link. |
| `updated` | Terminal. The customer revised the targeted review; `rating_delta` records the outcome. |
| `declined` | Terminal. The customer chose to keep the review as it is. |
| `expired` | Terminal. The window passed with no outcome. |

## Server-side guards

These guards are part of the contract. An update request is created only when all of them hold:

* The review is organic and at least a configured number of days old.
* The review is `published` or `hidden`.
* The review's rating is at or below the merchant threshold. The default is 3 or lower.
* The customer has no other active update request, and this review has never had one.
* A public merchant reply exists on the review. It is the message content.

> [!NOTE]
>
> **Handy Tips**
>
> The revision a customer makes is an ordinary review update: the `body` and `media_urls` replace the old content. A `hidden` review stays hidden after any revision, in both modes, until the merchant publishes it. For a `published` review, a rating-only change stays `published`. A content change moves it to `awaiting_approval` in manual mode; in auto mode it stays `published` if the revised rating meets the minimum, else it moves to `awaiting_approval`. Every revision emits `order.review.updated` with the resulting status.
