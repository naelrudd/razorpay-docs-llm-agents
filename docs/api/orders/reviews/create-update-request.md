> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an Update Request

> Create a Review Update Request using the Razorpay Orders Review API.

Available in
🇮🇳 India

Use this endpoint to ask a customer to reconsider a submitted review. The message goes out in the next send window, never on the request itself. Update requests apply to `product` reviews only.

> [!NOTE]
>
> **Handy Tips**
>
> A repeat for the same `review_id` returns `200` with the existing entity, before any guard is evaluated. There can be at most one update request per review, ever.

> [!WARNING]
>
> **Watch Out: Server-side guards**
>
> The request returns `400` when any of these guards fails. The targeted review must be:
>
> * A `product` review, organic and at least a configured number of days old.
> * In the `published` or `hidden` state.
> * Rated at or below the merchant threshold (default 3 or lower).
> * Carrying a public merchant reply, which becomes the message content.
>
> The customer must also have no other active update request.

```bash Curl theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X POST https://api.razorpay.com/v1/orders/reviews/update_requests \
-H "content-type: application/json" \
-d '{
  "review_id": "ordrev_Ndx6bRq2Xw44kl"
}'
```

```json Success theme={null}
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

```json Failure theme={null}
{
  "error": {
    "code": "BAD_REQUEST_ERROR",
    "description": "The review is not eligible for an update request.",
    "source": "business",
    "step": "payment_initiation",
    "reason": "input_validation_failed",
    "field": "review_id"
  }
}
```

## Request Parameters

**review\_id** `string` *required*

The `order.review` to target. It must be a `product` review that satisfies the server-side guards above.

## Response Parameters

See the [Update Request entity](https://razorpay.com/docs/api/orders/reviews/update-request-entity.md) for the full list of response parameters.

## Errors

> [accordion] Authentication failed.
>
> **Code:** `401`
>
> The API credentials passed in the API call differ from the ones generated on the Dashboard.
>
> **Solution:** The API keys must be active and entered correctly with no whitespace before or after the keys.

> [accordion] The review is not eligible for an update request.
>
> **Code:** `400`
>
> A server-side guard failed. The review is not a `product` review, is not organic, is not `published` or `hidden`, is younger than the configured age, is rated above the threshold, has no public merchant reply, or the customer already has an active update request.
>
> **Solution:** Confirm the review meets every guard listed above before triggering an update request.

> [accordion] Duplicate request. This request has already been processed.
>
> **Code:** `200`
>
> An update request already exists for this `review_id`. The existing entity is returned.
>
> **Solution:** No action needed. There can be at most one update request per review, ever.

> [accordion] The review\_id provided does not exist.
>
> **Code:** `404`
>
> The `review_id` does not exist or does not belong to the requestor.
>
> **Solution:** Ensure you use a valid review id that belongs to the requestor.
