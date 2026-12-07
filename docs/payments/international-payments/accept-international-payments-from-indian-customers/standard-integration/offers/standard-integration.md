> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Integrate Offers with Standard Checkout

> Display general or order-specific Offers on Standard Checkout.

Available in
🇮🇳 India

After creating [offers](https://razorpay.com/docs/payments/international-payments/accept-international-payments-from-indian-customers/standard-integration/offers/create.md) from the Dashboard, you have to integrate them on Razorpay Standard Checkout so that your customers can avail them while making payments.

> [!WARNING]
>
> **Integrate Offers with Orders API**
>
> If you use our JS, SDK files or other Ecommerce plugins, you **should** integrate offers with the Orders API.

## Exception

You need **not** integrate offers with Orders API if you use any of the following Razorpay products or plugins to accept payments:

* Plugins: Razorpay Magento, Shopify, or WooCommerce.
* Products: Payment Links, Payment Buttons, Payment Pages and Invoices.

This is because Razorpay automatically creates orders for these products or plugins when customers initiate payment at the Checkout.

> [!NOTE]
>
> **Handy Tips**
>
> As per the RBI guidelines, the original card number is replaced with a surrogate value called a token. However, we will continue to support BIN-based offers post tokenisation. Note that BIN-based offers will not work on saved American Express (AMEX) cards.

## Validation Criteria

Only those offers that pass the following validations are be displayed at the Checkout:

| Criteria | Description |
| - | - |
| **Amount Match** | Order amount should be more than or equal to the [Minimum Order Amount](https://razorpay.com/docs/payments/international-payments/accept-international-payments-from-indian-customers/standard-integration/offers/create.md#instant) set in an offer. |
| **Validity** | Offer should be in the active or enabled state. |
| **Date Validation** | The current date lies within the range of the offer's `start` and `end` dates. |
| **Usage** | You can define the maximum number of times an offer can be availed. The offer will not be displayed at the Checkout if this limit is met. |
| **Show Offer on Checkout** | This option must be enabled while creating the offer. This determines whether the offer will be displayed at the Checkout. |

## Display Offers at Checkout

There are two ways in which you can display offers at Razorpay Checkout:

* [Display Offers by Default](#method-1-display-offers-by-default)
* [Display Limited Offers](#method-2-display-limited-offers)

### Method 1: Display Offers by Default

This is the easiest way to display offers at the Checkout. While creating the offer from the Dashboard, enable the **Show Offer on Checkout** option.  The offer automatically appears at the Checkout.

![Enable the Show Offer on Checkout option](https://razorpay.com/docs/build/browser/assets/images/offers-no-cost-emi-offer-validity.jpg)

### Method 2: Display Limited Offers

To display a specific offer at the Checkout, you should associate the offer with an order. You can pass the `offers` array as a request attribute in the Create Orders API.

Some use cases:

* If you have multiple product lines running on the same account and certain business logic on your side for displaying offers.
* The discount has already been applied, and you would like to restrict the payment method to avail the offer.

> [!WARNING]
>
> **Watch Out!**
>
> To display an Offer for a particular customer:\\
>
> * **Do not** select the Show Offer on the Checkout check box while creating an Offer.\\
>
> * Specify the offer\_id; for example, `offer_ANZoaxsOww2X53` in the `offers` array while creating an order.

To display offers:

1. [Create an Offer](#step-1-create-an-offer-from-the-dashboard).
2. [Pass the Offer in Orders API](#step-2-pass-the-offer-in-orders-api).
3. [Pass order\_id and Trigger Checkout](#step-3-pass-order_id-and-trigger-the-checkout).

### Step 1: Create an Offer from the Dashboard

You can [create offers](https://razorpay.com/docs/payments/international-payments/accept-international-payments-from-indian-customers/standard-integration/offers/create.md#create-offers) from the [Dashboard](https://razorpay.com/docs/payments/international-payments/accept-international-payments-from-indian-customers/standard-integration/offers/create.md).

![Create offers from the Razorpay Dashboard](https://razorpay.com/docs/build/browser/assets/images/offers-offer-dashboard.jpg)

Let us say you have created an offer `offer_ANZoaxsOww2X53`, such that a discount of ₹200 is applicable on all transactions done through AXIS netbanking only.

### Step 2: Pass the Offer in Orders API

Create an order and pass the offer in the `offers` array as a request parameter in the [Orders API](https://razorpay.com/docs/api/orders).

> [!NOTE]
>
> **Handy Tips**
>
> To display specific offers at checkout, pass them in the `offers` array (see the sample code below). If you don't include anything in the `offers` array, the default offers will automatically appear at checkout.

#### Sample Code

```bash Curl theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X POST https://api.razorpay.com/v1/orders \
-H "Content-Type: application/json" \
-d '{
  "amount": 1000000,
  "currency": "INR",
  "offers": [
    "offer_ANZoaxsOww2X53"
  ]
}'
```

```java Java theme={null}
RazorpayClient razorpay = new RazorpayClient("[YOUR_KEY_ID]", "[YOUR_KEY_SECRET]");

       ArrayList Offer = new ArrayList<String>();
        Offer.add("offer_JTUADI4ZWBGWur");

        JSONObject orderRequest = new JSONObject();
        orderRequest.put("amount", 1000000); // amount in the smallest currency unit
        orderRequest.put("currency", "INR");
        orderRequest.put("offers", Offer);

        Order order = razorpayclient.orders.create(orderRequest);
        System.out.print(order);
```

```python Python theme={null}
import razorpay
client = razorpay.Client(auth=("YOUR_ID", "YOUR_SECRET"))

client.order.create({
  "amount": 1000000,
  "currency": "INR",
  "receipt": "receipt#1",
  "offers": [
    "offer_ANZoaxsOww2X53"
  ]
})
```

```php PHP theme={null}
$api = new Api($key_id, $secret);

$api->order->create(array('amount' => 1000000, 'currency' => 'INR', 'offers'=> array('offer_JTUADI4ZWBGWur')));
```

```ruby Ruby theme={null}
require "razorpay"
Razorpay.setup('YOUR_KEY_ID', 'YOUR_SECRET')

order = Razorpay::Order.create amount: 50000, currency: 'INR', receipt: 'receipt#1',  offers: [
    'offer_ANZoaxsOww2X53"'
]
```

```javascript Node.js theme={null}
var instance = new Razorpay({ key_id: 'YOUR_KEY_ID', key_secret: 'YOUR_SECRET' })

instance.orders.create({
  amount: 1000000,
  currency: "INR",
  receipt: "receipt#1",
  offers: [
    "offer_ANZoaxsOww2X53"
  ]
})
```

```go Go theme={null}
import ( razorpay "github.com/razorpay/razorpay-go" )
client := razorpay.NewClient("YOUR_KEY_ID", "YOUR_SECRET")

data := map[string]interface{}{
 "amount": 50000,
 "currency": "INR",
 "receipt": "receipt#1",
  "offers": []interface{}{
  "offer_JTUADI4ZWBGWur",
  },
}
body, err := client.Order.Create(data, nil)
```

```json Response theme={null}
{
  "id": "order_CjyoZFRpB8r0AH",
  "entity": "order",
  "amount": 1000000,
  "amount_paid": 0,
  "amount_due": 1000000,
  "currency": "INR",
  "receipt": null,
  "offer_id": "offer_ANZoaxsOww2X53",
  "offers": [
    "offer_ANZoaxsOww2X53"
  ],
  "status": "created",
  "attempts": 0,
  "notes": [],
  "created_at": 1561018912
}
```

#### Request Parameters

**amount** `integer` *required*

Enter the amount for which the order is to be created in currency subunits. For example, for an amount of ₹10000, enter `1000000`.

**currency** `string` *required*

ISO code of the currency associated with the order amount. Here, it is `INR`.

**offers** `array` *required*

Unique identifier of the offer. Pass the offer\_id obtained from the response of the previous step.

### Step 3: Pass Order\_id and Trigger the Checkout

The `order_id` obtained in the previous step can be passed to the Checkout form as follows:

```javascript Checkout theme={null}
<button id="rzp-button1">Pay</button>
<script src="https://checkout.razorpay.com/v1/checkout.js"></script>
<script>
var options = {
    "key": "[YOUR_KEY_ID]",
    "amount": "1000000",
    "currency": "INR",
    "order_id":"order_FIL1vBOsWFllnO",
    "name": "Acme Corp",
    "description": "Test Transaction",
    "image": "https://cdn.razorpay.com/logos/F9Yhfb7ZXjXmIQ_medium.jpg",
    "handler": function (response){
        alert(response.razorpay_payment_id);
        alert(response.razorpay_order_id);
        alert(response.razorpay_signature)
    },
    "prefill": {
        "name": "Gaurav Kumar",
        "email": "gaurav.kumar@example.com",
        "contact": "9999988999"
    },
    "notes": {
        "address": "Razorpay Corporate Office"
    },
    "theme": {
        "color": "#3399cc"
    }
};
var rzp1 = new Razorpay(options);
document.getElementById('rzp-button1').onclick = function(e){
    rzp1.open();
    e.preventDefault();
}
</script>
```

Know more about [Standard Checkout](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard.md).

## Next Steps

After the customer has availed the offers and made the payment at the Checkout, you can  track the status of the payments:

* From the Dashboard.
* By [configuring webhooks](https://razorpay.com/docs/webhooks/setup-edit-payments.md).
* By polling our [payment APIs](https://razorpay.com/docs/api/payments/fetch-with-id.md).

### Related Information

* [About Offers](https://razorpay.com/docs/payments/international-payments/accept-international-payments-from-indian-customers/standard-integration/offers.md)
* [Create Offers](https://razorpay.com/docs/payments/international-payments/accept-international-payments-from-indian-customers/standard-integration/offers/create.md)
* [Tutorial - How to Create Offers](https://razorpay.com/docs/payments/international-payments/accept-international-payments-from-indian-customers/standard-integration/offers/tutorial.md)
* [Disable Offers](https://razorpay.com/docs/payments/international-payments/accept-international-payments-from-indian-customers/standard-integration/offers/create.md#disabling-offers)
* [Offers FAQs](https://razorpay.com/docs/payments/international-payments/accept-international-payments-from-indian-customers/standard-integration/offers/faqs.md)
