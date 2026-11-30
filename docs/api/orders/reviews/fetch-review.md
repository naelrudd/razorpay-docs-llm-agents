> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch a Review

> Fetch a Review using the Razorpay Orders Review API.

Available in
🇮🇳 India

Use this endpoint to retrieve a review by its id.

```bash Curl theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X GET https://api.razorpay.com/v1/orders/reviews/ordrev_Ndx4kpTr77wxyz
```

```json Success theme={null}
{
  "id": "ordrev_Ndx4kpTr77wxyz",
  "entity": "order.review",
  "review_request_id": "rvreq_Nct0mnpQ12abcd",
  "order_id": null,
  "receipt": "RISTA-88921",
  "customer_id": "cust_Nct0mnpQ12cust",
  "customer": {
    "name": "Ananya",
    "contact": "+919812345621",
    "email": "ananya@example.com"
  },
  "applies_to": "product",
  "published_status": "published",
  "rating": 5,
  "body": "Best filter coffee I have had.",
  "media_urls": ["https://ark-media.razorpay.com/r/9f2a1c.jpg"],
  "line_item": {
    "sku": "SKU-BT-114",
    "name": "Attikan Estate",
    "variant_id": "250g-wb"
  },
  "submitted_at": 1752998400,
  "update_request": null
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

Unique identifier of the review to be retrieved. The prefix is `ordrev_`.

## Response Parameters

See the [Review entity](https://razorpay.com/docs/api/orders/reviews/review-entity.md) for the full list of response parameters.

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
> The review id does not exist or does not belong to the requestor.
>
> **Solution:** Ensure you use a valid review id that belongs to the requestor.
