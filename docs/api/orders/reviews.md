> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Reviews

> Ask customers to review a purchase and moderate the reviews they submit using the Razorpay Orders Review APIs.

Available in
🇮🇳 India

Reviews APIs let you ask a customer to review a purchase, read the reviews they submit and moderate them before they go live. The model is order → review request → review: you create a [review request](https://razorpay.com/docs/api/orders/reviews/review-request-entity.md) against a Razorpay Order or a sale made outside Razorpay, Razorpay reaches the customer, and the [reviews](https://razorpay.com/docs/api/orders/reviews/review-entity.md) they submit come back nested on the request. You can also ask a customer to reconsider a low review through an [update request](https://razorpay.com/docs/api/orders/reviews/update-request-entity.md).

A single resource covers every sales channel: online sales use the Razorpay `order_id`, while POS bills and marketplace orders use the embedded `external_order`.

> [!NOTE]
>
> **Handy Tips**
>
> Set exactly one of `order_id` and `external_order` when you create a review request. Use `order_id` for a Razorpay sale, and `external_order` for a sale made outside Razorpay, such as a POS bill or a marketplace order. Know more about [why external orders are modelled separately from paid Orders](https://razorpay.com/docs/payments/orders).

## Review Requests

> [card] [Create a Review Request](https://razorpay.com/docs/api/orders/reviews/create.md)
>
> `POST` `/v1/orders/review_requests`
>
> Creates a review request against a Razorpay Order or an external order.

> [card] [Fetch a Review Request](https://razorpay.com/docs/api/orders/reviews/fetch-with-id.md)
>
> `GET` `/v1/orders/review_requests/:id`
>
> Retrieves a review request by its id.

> [card] [Fetch All Review Requests](https://razorpay.com/docs/api/orders/reviews/fetch-all.md)
>
> `GET` `/v1/orders/review_requests`
>
> Retrieves the details of all review requests.

> [card] [Update a Review Request](https://razorpay.com/docs/api/orders/reviews/update.md)
>
> `PATCH` `/v1/orders/review_requests/:id`
>
> Sends a delivery signal, cancels a request or updates its notes.

## Reviews

> [card] [Fetch a Review](https://razorpay.com/docs/api/orders/reviews/fetch-review.md)
>
> `GET` `/v1/orders/reviews/:id`
>
> Retrieves a review by its id.

> [card] [Fetch All Reviews](https://razorpay.com/docs/api/orders/reviews/fetch-all-reviews.md)
>
> `GET` `/v1/orders/reviews`
>
> Retrieves the details of all reviews, with moderation filters.

> [card] [Moderate a Review](https://razorpay.com/docs/api/orders/reviews/moderate-review.md)
>
> `PATCH` `/v1/orders/reviews/:id`
>
> Publishes or hides a review.

## Update Requests

> [card] [Create an Update Request](https://razorpay.com/docs/api/orders/reviews/create-update-request.md)
>
> `POST` `/v1/orders/reviews/update_requests`
>
> Asks a customer to reconsider a submitted review.

> [card] [Fetch an Update Request](https://razorpay.com/docs/api/orders/reviews/fetch-update-request.md)
>
> `GET` `/v1/orders/reviews/update_requests/:id`
>
> Retrieves an update request by its id.

## Entities

> [card] [Review Request Entity](https://razorpay.com/docs/api/orders/reviews/review-request-entity.md)
>
> Parameters of the `order.review_request` entity.

> [card] [Review Entity](https://razorpay.com/docs/api/orders/reviews/review-entity.md)
>
> Parameters of the `order.review` entity.

> [card] [Update Request Entity](https://razorpay.com/docs/api/orders/reviews/update-request-entity.md)
>
> Parameters of the `order.review.update_request` entity.

## Authentication, errors and limits

* **Authentication:** HTTP Basic, with `key_id:key_secret`. The merchant identity comes from the key.
* **Errors:** the standard Razorpay error envelope, with `code`, `description`, `source`, `step`, `reason` and `field`. `400` for validation, including the both-or-neither rule on `order_id` and `external_order`, or when the merchant is not enabled; `401` for auth; `404` for an unknown id; `429` for the rate limit; `5xx` for transient errors.
* **Rate limit:** 10 requests per second per merchant on create, with a burst of 20.

## Related Guides

* [About Orders](https://razorpay.com/docs/payments/orders)
