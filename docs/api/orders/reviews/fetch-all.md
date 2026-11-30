> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch All Review Requests

> Fetch all Review Requests using the Razorpay Orders Review API.

Available in
🇮🇳 India

Use this endpoint to retrieve the details of all the review requests you created. In this example, the `status`, `from`, `to`, `count` and `skip` query parameters have been used. You can invoke this API without these query parameters as well.

```bash Curl theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X GET "https://api.razorpay.com/v1/orders/review_requests?status=sent&from=1752710400&to=1752796800&count=25&skip=0"
```

```json Success theme={null}
{
  "entity": "collection",
  "count": 25,
  "items": [
    {
      "id": "rvreq_Nct0mnpQ12abcd",
      "entity": "order.review_request",
      "status": "sent",
      "is_razorpay_order": false,
      "applies_to": ["product", "order"],
      "order_id": null,
      "external_order": {
        "receipt": "RISTA-88921",
        "source": "pos",
        "fulfillment": "instant",
        "line_items": [
          {
            "sku": "SKU-BT-114",
            "name": "Attikan Estate",
            "variant_id": "250g-wb",
            "quantity": 1,
            "image_url": "https://cdn.example.com/attikan.jpg"
          }
        ],
        "purchased_at": 1752739200,
        "delivered_at": 1752739200
      },
      "cancelled_at": null,
      "reviews": [],
      "notes": {},
      "created_at": 1752739210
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

**receipt** `string`

Retrieves the review request that carries the provided merchant order id.

**order\_id** `string`

Retrieves the review request that references the provided Razorpay Order id.

**status** `string`

Retrieves review requests in the given status. Possible values: `created`, `scheduled`, `sent`, `failed`, `cancelled`.

**has\_reviews** `boolean`

Set to `true` to retrieve only requests the customer has answered.

**from** `integer`

Timestamp (in Unix format) from when the review requests should be fetched.

**to** `integer`

Timestamp (in Unix format) up till when review requests are to be fetched.

**count** `integer`

The number of review requests to be fetched. The default value is 10. The maximum value is 100. This can be used for pagination, in combination with `skip`.

**skip** `integer`

The number of review requests to be skipped. The default value is 0. This can be used for pagination, in combination with `count`.

## Response Parameters

See the [Review Request entity](https://razorpay.com/docs/api/orders/reviews/review-request-entity.md) for the full list of response parameters returned for each item.

## Errors

> [accordion] Authentication failed.
>
> **Code:** `401`
>
> The API credentials passed in the API call differ from the ones generated on the Dashboard.
>
> **Solution:** The API keys must be active and entered correctly with no whitespace before or after the keys.
