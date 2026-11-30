> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch an Update Request

> Fetch a Review Update Request using the Razorpay Orders Review API.

Available in
🇮🇳 India

Use this endpoint to retrieve an update request by its id. The same object is embedded on the review at `reviews[].update_request`.

```bash Curl theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X GET https://api.razorpay.com/v1/orders/reviews/update_requests/ordrvu_Ndx5aQ8mLp01xy
```

```json Success theme={null}
{
  "id": "ordrvu_Ndx5aQ8mLp01xy",
  "entity": "order.review.update_request",
  "review_id": "ordrev_Ndx6bRq2Xw44kl",
  "status": "updated",
  "rating_at_request": 2,
  "created_at": 1753003200,
  "sent_at": 1753006800,
  "opened_at": 1753010400,
  "completed_at": 1753014000,
  "expires_at": 1753262400,
  "updated_rating": 4,
  "rating_delta": 2
}
```

```json Failure theme={null}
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

## Path Parameters

**id** `string` *required*

Unique identifier of the update request to be retrieved. The prefix is `ordrvu_`.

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

> [accordion] The id provided does not exist.
>
> **Code:** `404`
>
> The update request id does not exist or does not belong to the requestor.
>
> **Solution:** Ensure you use a valid update request id that belongs to the requestor.
