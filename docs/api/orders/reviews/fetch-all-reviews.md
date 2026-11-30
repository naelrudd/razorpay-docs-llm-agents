> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch All Reviews

> Fetch all Reviews using the Razorpay Orders Review API.

Available in
🇮🇳 India

Use this endpoint to retrieve the details of all the reviews submitted against your review requests. Results are sorted by `submitted_at` in descending order. In this example, the `published_status`, `applies_to`, `count` and `skip` query parameters have been used. You can invoke this API without these query parameters as well.

```bash Curl theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X GET "https://api.razorpay.com/v1/orders/reviews?published_status=awaiting_approval&applies_to=product&count=25&skip=0"
```

```json Success theme={null}
{
  "entity": "collection",
  "count": 25,
  "items": [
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
      "published_status": "awaiting_approval",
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
  ]
}
```

```json Failure theme={null}
{
  "error": {
    "code": "BAD_REQUEST_ERROR",
    "description": "The api key provided is invalid",
    "source": "NA",
    "step": "NA",
    "reason": "NA",
    "metadata": {}
  }
}
```

## Query Parameters

**review\_request\_id** `string`

Retrieves reviews submitted against the given review request.

**order\_id** `string`

Retrieves reviews linked to the given Razorpay Order id.

**receipt** `string`

Retrieves reviews linked to the given merchant order id.

**published\_status** `string`

Retrieves reviews in the given moderation state. Possible values: `awaiting_approval`, `published`, `hidden`.

**applies\_to** `string`

Retrieves reviews of the given type. Possible values: `product`, `order`.

**sku** `string`

Retrieves product reviews for the given SKU.

**from** `integer`

Timestamp (in Unix format) from when the reviews should be fetched.

**to** `integer`

Timestamp (in Unix format) up till when reviews are to be fetched.

**count** `integer`

The number of reviews to be fetched. The default value is 10. The maximum value is 100. This can be used for pagination, in combination with `skip`.

**skip** `integer`

The number of reviews to be skipped. The default value is 0. This can be used for pagination, in combination with `count`.

## Response Parameters

See the [Review entity](https://razorpay.com/docs/api/orders/reviews/review-entity.md) for the full list of response parameters returned for each item.

## Errors

> [accordion] Authentication failed.
>
> **Code:** `401`
>
> The API credentials passed in the API call differ from the ones generated on the Dashboard.
>
> **Solution:** The API keys must be active and entered correctly with no whitespace before or after the keys.
