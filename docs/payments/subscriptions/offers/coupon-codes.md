> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Coupon Codes on Subscription Offers

> Let customers unlock a Subscription Offer by entering or selecting a coupon code on Razorpay Checkout.

Available in
🇮🇳 India

You can attach a coupon code to a [Subscription Offer](https://razorpay.com/docs/payments/subscriptions/offers.md) so that the discount applies only when your customer uses the code. Use coupon codes to run campaigns for specific channels, such as email, influencers or your CRM, and track how each one performs.

> [!NOTE]
>
> **Feature Request**
>
> This is an on-demand feature. Raise a request with our [Support team](https://razorpay.com/support/) to enable this feature for your account.

## Coupon Types

You can create 2 types of coupon codes for Subscription Offers:

| Coupon Type | Description | Who Creates It |
| - | - | - |
| Generic | A single public code, such as `SAVE10`, that any customer can use. The offer is listed on the checkout and customers can select it. | You, from the Dashboard. |
| Personalised | A set of unique, private codes mapped to one offer. Each code can be redeemed only once. Share each code with a specific customer, for example, through your CRM. | Razorpay, on your request to the Support team. |

## Prerequisites

* Integrate [Razorpay Subscriptions](https://razorpay.com/docs/payments/subscriptions/integration-guide.md) with [Standard Checkout](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard.md).
* Get the coupon codes feature enabled on your account.

> [!WARNING]
>
> **Watch Out!**
>
> Coupon codes on Subscription Offers are available only on Razorpay Standard Checkout. They are not available on [Subscription Links](https://razorpay.com/docs/payments/subscriptions/create-subscription-links.md).

## Create an Offer With a Generic Coupon Code

To create a Subscription Offer with a generic coupon code:

1. Follow the steps to [create a Subscription Offer](https://razorpay.com/docs/payments/subscriptions/offers/create.md#create-offers) from the Dashboard.
2. In the **Description** tab, under **OPTIONAL SETTINGS**, select **Create this as a Generic coupon based offer**.
3. Enter the code in the **Coupon Code** field. For example, `SAVE10`. The code must:

   * Have 4–20 characters. You can use letters, numbers and underscores.
   * Be unique across your active offers.

   Codes are not case-sensitive. For example, `save10` and `SAVE10` are the same code.
4. In the **Applicable On** tab, select the **Payment Method** on which the offer applies. You can select **Card**, **UPI** or **All Payment Methods**. **All Payment Methods** covers card and UPI payments, the only methods supported for Subscription Offers. Select it to use one offer for both instead of creating a separate offer for each.
5. Complete the remaining tabs and click **Create Offer**.

The offer appears on the checkout for every Subscription that meets the offer conditions. Customers can select it from the list of offers or enter the code.

## Create an Offer With Personalised Coupon Codes

Razorpay maps personalised coupon codes to your offer. You can let Razorpay generate the codes or share your own list of unique codes. To set them up:

1. [Create a Subscription Offer](https://razorpay.com/docs/payments/subscriptions/offers/create.md#create-offers) from the Dashboard. This is the base offer to which the codes are mapped. Do not select **Create this as a Generic coupon based offer**.
2. Raise a request with our [Support team](https://razorpay.com/support/) with the offer ID of the base offer and one of the following. If you have not created the base offer, share the offer details and the Razorpay team creates it for you.
   * **To let Razorpay generate the codes**: The number of codes you need and the format of the codes, such as a prefix.
   * **To use your own codes**: Your list of unique codes.
3. Razorpay maps the codes to your offer. If Razorpay generates the codes, they are shared with you as a CSV file.
4. Distribute the codes to your customers.

Customers enter their code on the checkout to apply the offer. Personalised codes are not listed on the checkout.

## Usage Limits

Usage limits on coupon code offers work the same way as on other Subscription Offers. For example, use **Max Usage** to limit the number of times the offer can be used and **Max Usage Per Card** to limit how many times a card can avail the offer. Know more about [customising Subscription Offers](https://razorpay.com/docs/payments/subscriptions/offers.md#customise-subscription-offers).

## Customer Experience

The **Offers & Coupons** section on the checkout shows the offers available for the Subscription. The customer clicks **View all** to open the **Save more** screen, where they can select an offer or enter a coupon code.

### Generic Coupon Codes

1. The customer clicks **View all** in the **Offers & Coupons** section.
2. The **Save more** screen lists the offers with generic coupon codes. Each offer shows the discount, the number of billing cycles it applies to and the coupon code.
3. The customer clicks **Apply** next to an offer or enters the generic code in the **Enter coupon code** field and clicks **Apply**.
4. The offer is applied and the checkout shows the amount charged now and the amount charged in each billing cycle after that.

![Offers and Coupons section on the Subscription checkout with an offer applied and the recurring payment note](https://mintcdn.com/razorpay-881012b3/_-PQXXxu8S4bQm7C/static/docs-home/assets/subscriptions-coupon-codes-generic-offers-coupons.png?fit=max\&auto=format\&n=_-PQXXxu8S4bQm7C\&q=85\&s=7ca149527c35db21ea828bb289fa3a75)

![Save more screen listing offers with generic coupon codes](https://mintcdn.com/razorpay-881012b3/_-PQXXxu8S4bQm7C/static/docs-home/assets/subscriptions-coupon-codes-generic-save-more.png?fit=max\&auto=format\&n=_-PQXXxu8S4bQm7C\&q=85\&s=4ab1a00e095e369ba7d5290dd34dc444)

### Personalised Coupon Codes

1. The customer clicks **View all** in the **Offers & Coupons** section.
2. The customer enters their personalised code in the **Enter coupon code** field and clicks **Apply**.
3. Razorpay validates the code. If the code is valid, the offer is applied and the discounted amount is displayed. If the code is invalid or already used, an error is displayed and the customer can still pay without the offer.
4. The customer clicks **View Details** to see the **Price summary**, which shows the amount charged during the offer period and the regular charge after it.

![Customer entering a personalised coupon code on the Save more screen](https://mintcdn.com/razorpay-881012b3/_-PQXXxu8S4bQm7C/static/docs-home/assets/subscriptions-coupon-codes-personalised-enter-code.png?fit=max\&auto=format\&n=_-PQXXxu8S4bQm7C\&q=85\&s=c322df36a9cd832d994ce4e66daa69ea)

![Offer applied confirmation showing the discounted amount](https://mintcdn.com/razorpay-881012b3/_-PQXXxu8S4bQm7C/static/docs-home/assets/subscriptions-coupon-codes-personalised-offer-applied.png?fit=max\&auto=format\&n=_-PQXXxu8S4bQm7C\&q=85\&s=9a8bb681aa2873afc04977c06da4d23a)

![Price summary showing the charge for the offer period and the regular monthly charge](https://mintcdn.com/razorpay-881012b3/_-PQXXxu8S4bQm7C/static/docs-home/assets/subscriptions-coupon-codes-price-summary.png?fit=max\&auto=format\&n=_-PQXXxu8S4bQm7C\&q=85\&s=3a9cc758dc12f65b1e32927f7e76002b)

### Later Billing Cycles

The discount applies to later billing cycles based on the **Redemption Type** of the offer: **Single Use**, **Limited number of cycles** or **Forever**. Know more about [Subscription Offer types](https://razorpay.com/docs/payments/subscriptions/offers.md#customise-subscription-offers).

### Related Information

* [About Offers](https://razorpay.com/docs/payments/subscriptions/offers.md)
* [Create Subscription Offers](https://razorpay.com/docs/payments/subscriptions/offers/create.md)
* [Link an Offer to a Subscription](https://razorpay.com/docs/payments/subscriptions/offers/link.md)
