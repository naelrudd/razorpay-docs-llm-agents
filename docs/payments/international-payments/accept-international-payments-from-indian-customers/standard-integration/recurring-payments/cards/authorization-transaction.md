> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# 1. Create the Authorisation Transaction

> Create an authorisation transaction for cards using Razorpay APIs.

Available in
🇮🇳 India

Given below are the steps to create an authorisation transaction using the Razorpay APIs.

> [!NOTE]
>
> **Handy Tips**
>
> Bank downtime can affect success rates when processing recurring payments via debit cards.

## 1.1 Create a Customer

Razorpay links recurring tokens to customers using a unique identifier generated through the Customer API.

You can create [customers](https://razorpay.com/docs/api/customers) with basic information such as `email` and `contact` and use them for various Razorpay offerings. The following endpoint creates a customer.

`POST /customers`

> [accordion] Sample Code
>
> ```bash Curl theme={null}
> curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
> -X POST https://api.razorpay.com/v1/customers \
> -H "Content-Type: application/json" \
> -d '{
>   "name": "<name>",
>   "email": "<email>",
>   "contact": "<phone>",
>   "fail_existing": "0",
>   "notes":{
>     "note_key_1": "September",
>     "note_key_2": "Make it so."
>   }
> }'
> ```
>
> ```java Java theme={null}
> RazorpayClient razorpay = new RazorpayClient("[YOUR_KEY_ID]", "[YOUR_KEY_SECRET]");
>
> JSONObject customerRequest = new JSONObject();
> customerRequest.put("name","<name>");
> customerRequest.put("contact","<phone>");
> customerRequest.put("email","<email>");
> customerRequest.put("fail_existing", "0");
> JSONObject notes = new JSONObject();
> notes.put("notes_key_1","Tea, Earl Grey, Hot");
> notes.put("notes_key_2","Tea, Earl Grey… decaf.");
> customerRequest.put("notes",notes);
>
> Customer customer = razorpay.customers.create(customerRequest);
> ```
>
> ```python Python theme={null}
> import razorpay
> client = razorpay.Client(auth=("YOUR_ID", "YOUR_SECRET"))
>
> client.customer.create({
>     'name': '<name>',
>     'email': '<email>',
>     'contact': '<phone>',
>     'fail_existing': "0",
>     'notes': {'note_key_1': 'September', 'note_key_2': 'Make it so.'}
>     })
> ```
>
> ```go Go theme={null}
> import ( razorpay "github.com/razorpay/razorpay-go" )
> client := razorpay.NewClient("YOUR_KEY_ID", "YOUR_SECRET")
>
> data := map[string]interface{}{
>     "name": "<name>",
>     "contact": "<phone>",
>     "email": "<email>",
>     "fail_existing": "0",
>     "notes": map[string]interface{}{
>         "notes_key_1": "Tea, Earl Grey, Hot",
>         "notes_key_2": "Tea, Earl Grey… decaf.",
>     },
> }
> body, err := client.Customer.Create(data, nil)
> ```
>
> ```php PHP theme={null}
> $api = new Api($key_id, $secret);
>
> $api->customer->create(array('name' => '<name>', 'email' => '<email>','contact'=>'<phone>','fail_existing' => "0", 'notes'=> array('notes_key_1'=> 'Tea, Earl Grey, Hot','notes_key_2'=> 'Tea, Earl Grey… decaf'));
> ```
>
> ```csharp .NET theme={null}
> RazorpayClient client = new RazorpayClient("[YOUR_KEY_ID]", "[YOUR_KEY_SECRET]");
>
> Dictionary<string, object> options = new Dictionary<string,object>();
>
> options.Add("name", "<name>"); 
> options.Add("contact", "<phone>"); 
> options.Add("email", "<email>"); 
> options.Add("fail_existing", "0"); 
>
> Customer customer = Customer.Create(options);
> ```
>
> ```ruby Ruby theme={null}
> require "razorpay"
> Razorpay.setup('YOUR_KEY_ID', 'YOUR_SECRET')
>
> para_attr = {
>   "name": "<name>",
>   "contact": "<phone>",
>   "email": "<email>",
>   "fail_existing": "0",
>   "notes": {
>     "notes_key_1": "Tea, Earl Grey, Hot",
>     "notes_key_2": "Tea, Earl Grey… decaf."
>   }
> }
>
> Razorpay::Customer.create(para_attr)
> ```
>
> ```javascript Node.js theme={null}
> var instance = new Razorpay({ key_id: 'YOUR_KEY_ID', key_secret: 'YOUR_SECRET' })
>
> instance.customers.create({
>   name: "<name>",
>   contact: "<phone>",
>   email: "<email>",
>   fail_existing: "0",
>   notes: {
>     notes_key_1: "Tea, Earl Grey, Hot",
>     notes_key_2: "Tea, Earl Grey… decaf."
>   }
> })
> ```
>
> ```json Response theme={null}
> {
>   "id":"cust_1Aa00000000001",
>   "entity":"customer",
>   "name":"<name>",
>   "email":"<email>",
>   "contact":"<phone>",
>   "gstin":null,
>   "notes":{
>       "note_key_1":"September",
>       "note_key_2":"Make it so."
>   },
>   "created_at":1234567890
> }
> ```

> [accordion] Request Parameters
>
> **name** `string`
>
> The name of the customer. For example, `Gaurav Kumar`.
>
> **email** `string`
>
> The email address of the customer. For example, `gaurav.kumar@example.com`.
>
> **contact** `string`
>
> The phone number of the customer. For example, `9876543210`.
>
> **fail\_existing** `string`
>
> The request throws an exception by default if a customer with the exact details already exists. You can pass an additional parameter `fail_existing` to get the existing customer's details in the response. Possible values:
>
> * `1` (default): If a customer with the same details already exists, throws an error.
> * `0`: If a customer with the same details already exists, fetches details of the existing customer.
>
> **notes** `object`
>
> Key-value pair that can be used to store additional information about the entity. Maximum 15 key-value pairs, 256 characters (maximum) each. For example, `"note_key": "Beam me up Scotty”`.

> [accordion] Response Parameters
>
> **id** `string`
>
> The unique identifier of the customer. For example `cust_1Aa00000000001`.
>
> **entity** `string`
>
> The name of the entity. Here, it is `customer`.
>
> **name** `string`
>
> The name of the customer. For example, `Gaurav Kumar`.
>
> **email** `string`
>
> The email address of the customer. For example, `gaurav.kumar@example.com`.
>
> **contact** `string`
>
> The phone number of the customer. For example, `9876543210`.
>
> **notes** `object`
>
> Key-value pair that can be used to store additional information about the entity. Maximum 15 key-value pairs, 256 characters (maximum) each. For example, `"note_key": "Beam me up Scotty”`.
>
> **created\_at** `integer`
>
> A Unix timestamp, at which the customer was created.
>
> You can create an order once you create a customer for the payment authorisation.

## 1.2 Create an Order

Use the [Orders API](https://razorpay.com/docs/api/orders) to create a unique Razorpay `order_id` that is associated with the authorisation transaction. The following endpoint creates an order.

`POST /orders`

```bash Request theme={null}
curl -u <YOUR_KEY_ID>:<YOUR_KEY_SECRET> \
-X POST https://api.razorpay.com/v1/orders \
-H "Content-Type: application/json" \
-d '{
    "amount": 1000,
    "currency": "INR",
    "merchant_id": "D2eavTHExqy97j",
    "customer_id": "cust_N8fv8Nftx5hato",
    "method": "card",
    "token": {
        "max_amount": 100000000,
        "expire_at": 1709971120,
        "frequency": "monthly"
    },
    "customer_details": {
        "name": "Gaurav Kumar",
        "email": "gaurav.kumar@example.com",
        "contact": "9000090000",
        "shipping_address": {
            "line1": "Mantri apartment",
            "line2": "Koramangala",
            "city": "Bengaluru",
            "country": "IND",
            "state": "Karnataka",
            "zipcode": "560032"
        },
        "insights": {
            "order_count": "22",
            "chargeback_count": "4",
            "tier": "gold",
            "booking_channel": "agent",
            "has_account": true,
            "registered_at": 1234567890
        }
    },
    "receipt": "Receipt No. 1",
    "notes": {
        "notes_key_1": "Tea, Earl Grey, Hot",
        "notes_key_2": "Tea, Earl Grey... decaf."
    }
}'
```

```json Response theme={null}
{
    "amount": 1000,
    "amount_due": 1000,
    "amount_paid": 0,
    "attempts": 0,
    "created_at": 1707389202,
    "currency": "INR",
    "entity": "order",
    "id": "order_NYMDbygGb1DuDd",
    "method": "card",
    "notes": {
        "notes_key_1": "Tea, Earl Grey, Hot",
        "notes_key_2": "Tea, Earl Grey... decaf."
    },
    "offer_id": null,
    "receipt": "Receipt No. 1",
    "status": "created",
    "token": {
        "expire_at": 1709971120,
        "max_amount": 100000000
    }
}
```

> [accordion] Request Parameters
>
> **amount** `integer` *required*
>
> Amount in currency subunits. For cards, the amount should be `100` (₹1).
>
> **currency** `string` *required*
>
> The 3-letter ISO currency code for the payment. Currently, we only support `INR`.
>
> **merchant\_id** `string` *required*
>
> This is the Razorpay merchant ID for your Razorpay account. You can find this by logging in to the Dashboard and clicking the user icon in the top right corner.
>
> **customer\_id** `string` *required*
>
> The unique identifier of the customer. For example, `cust_4xbQrmEoA5WJ01`.
>
> **method** `string`
>
> Payment method used to make the authorisation transaction. Here, it is `card`.
>
> **token** `object`
>
> Details related to the authorisation such as max amount, frequency and expiry information.
>
> **max\_amount** `integer` *required*
>
> The maximum amount that can be auto-debited in a single charge. The minimum value is `100` (₹1), and the maximum value is `100000000` (₹10,00,000). For an amount higher than this or the RBI limit of ₹15,000 (`1500000`), the cardholder should provide an Additional Factor of Authentication (AFA) as per RBI guidelines.
>
> **expire\_at** `integer` *required*
>
> The Unix timestamp that indicates when the authorisation transaction must expire. The card's expiry year is considered a default value.
>
> **frequency** `string` *required*
>
> The frequency at which you can charge your customer. Possible values:
>
> * `weekly`
> * `monthly`
> * `yearly`
> * `as_presented`
>
> **customer\_details** `object` *required*
>
> This contains details about the customer details of the order.
>
> **name** `string` *required*
>
> Customer's name.
>
> * Character length: Between 5 and 50 characters.
> * Allowed characters: Uppercase letters (A-Z), lowercase letters (a-z), and spaces (not at the beginning).
> * Not allowed characters: Numbers, special characters (e.g., @, ", ,, ., etc.), Unicode characters, emojis, and non-Latin scripts or regional languages.
> * Prohibited names: Names must be meaningful and contextually appropriate.
>   * Avoid using repetitive patterns (e.g., aaa, xyz, kkk kk).
>   * Names like litri litri, Hfg Gh, or husi husi are not permitted.
>   * Curse words or offensive names are prohibited.
> * Example: `Gaurav Kumar`.
>
> **email** `string`
>
> The customer's email address. A maximum length of 64 characters for the username. For example, in "[gaurav.kumar@example.com](mailto:gaurav.kumar@example.com)", "gaurav.kumar" must not exceed 64 characters.
>
> **contact** `string`
>
> The customer's phone number. A maximum length of 15 characters including country code. For example, `+919000090000`.
>
> **shipping\_address** `object` *required*
>
> This contains the shipping address of the order.
>
> **line1** `string`
>
> Address Line 1 of the address.
>
> * Character length: Must be between 3 and 100 characters.
> * Allowed characters: Uppercase letters (A-Z), lowercase letters (a-z), numbers (0-9), spaces, and special characters (\*&/-()#\_+\{}\[]:'".,.).
> * Not allowed characters: Regional languages.
>
> **line2** `string`
>
> Address Line 2 of the address.
>
> * Character length: Must be between 3 and 100 characters.
> * Allowed characters: Uppercase letters (A-Z), lowercase letters (a-z), numbers (0-9), spaces, and special characters (\*&/-()#\_+\{}\[]:'".,.).
> * Not allowed characters: Regional languages.
>
> **city** `string` *required*
>
> Name of the city. Must be between 3 and 50 characters in length and can only include uppercase (A-Z) and lowercase (a-z) English letters, and spaces.
>
> **country** `string` *required*
>
> ISO3 country code of the billing address. Only `IND` is allowed.
>
> **state** `string` *required*
>
> Name of the state. It must be between 3 and 50 characters extended and can only include uppercase (A-Z) and lowercase (a-z) English letters and spaces. Please send the full name of the state, for example, Madhya Pradesh.
>
> **zipcode** `string` *required*
>
> The ZIP code must consist of 6-digit numeric characters. Only valid Indian ZIP codes will be accepted. Refer to the [list of supported ZIP codes](https://razorpay.com/docs/build/browser/assets/images/IN_zipcodes.xlsx).
>
> **latitude** `float`
>
> Latitude of the position expressed in decimal degrees (WSG 84), for example, 6.244203. A positive value denotes the northern hemisphere or the equator, and a negative value denotes the southern hemisphere. The number of digits to represent the precision of the coordinate.
>
> **longitude** `float`
>
> Longitude of the position expressed in decimal degrees (WSG 84), for example, -75.581211. A positive value denotes east longitude or the prime meridian, and a negative value denotes west longitude. The number of digits to represent the precision of the coordinate.
>
> **insights** `json object`
>
> Additional details of the customer, including past transaction data.
>
> **order\_count** `integer`
>
> Total orders placed by the account so far on the business platform. For example, 22.
>
> **chargeback\_count** `integer`
>
> Total chargeback received for the customer account on the business platform. For example, 4.
>
> **tier** `string`
>
> Your company's passenger classification, such as with a frequent flyer program. In this case, you might use values such as:
>
> * `standard`
> * `gold`
> * `platinum`
>
> **booking\_channel** `string`
>
> To share if the user is an agent, corporate, or individual. Possible values:
>
> * `agent`
> * `corporate`
> * `individual`
>
> **has\_account** `boolean`
>
> To denote if the buyer is on guest checkout or has logged into the account. Possible values:
> -` 1`: If the user is logged into the account.
>
> * `0`: If the user is on guest
>
> **registered\_at** `integer`
>
> UNIX timestamp when the customer account was created. For example, 1234567890.
>
> **receipt** `string`
>
> A user-entered unique identifier for the order. For example, `Receipt No. 1`. You should map this parameter to the `order_id` sent by Razorpay.
>
> **notes** `object`
>
> Key-value pair you can use to store additional information about the entity. Maximum 15 key-value pairs, 256 characters each. For example, `"note_key": "Beam me up Scotty”`.

> [accordion] Response Parameters
>
> **amount** `integer`
>
> Amount in currency subunits. For cards, the amount should be `100` (₹1).
>
> **amount\_due** `integer`
>
> The amount that the customer has yet to pay.
>
> **amount\_paid** `integer`
>
> The amount that has been paid.
>
> **attempts** `integer`
>
> The number of payment attempts, successful and failed, that have been made against this order.
>
> **created\_at** `integer`
>
> The Unix timestamp at which the order was created.
>
> **currency** `string`
>
> The 3-letter ISO currency code for the payment. Currently, we only support `INR`.
>
> **entity** `string`
>
> Name of the entity. Here, it is `order`.
>
> **id** `string`
>
> A unique identifier of the order created. For example `order_1Aa00000000002`.
>
> **method** `string`
>
> Payment method used to make the authorisation transaction. Here, it is `card`.
>
> **notes** `object`
>
> Key-value pair that can be used to store additional information about the entity. Maximum 15 key-value pairs, 256 characters (maximum) each. For example, `"note_key": "Beam me up Scotty”`.
>
> **receipt** `string`
>
> A user-entered unique identifier of the order. For example, `Receipt No. 1`. You should map this parameter to the `order_id` sent by Razorpay.
>
> **status** `string`
>
> The status of the order.
>
> **token** `object`
>
> Details related to the authorisation such as max amount and bank account information.
>
> **expire\_at** `integer`
>
> The Unix timestamp to indicate till when you can use the token (authorisation on the payment method) to charge the customer subsequent payments. The default value is 10 years for `emandate`. This value can range from the current date to 31-12-2099 (`4102444799`).
>
> **max\_amount** `integer`
>
> The maximum amount in paise a customer can be charged in a transaction. The value can range from `500` to `100000000`. The default value is `9999900` (₹99,999).

You can create a payment against the `order_id` after you create an order.

## 1.3 Create an Authorisation Payment

Create a payment checkout form for customers to make Authorisation Transaction and register their mandate. You can use the Handler Function or Callback URL.

> [accordion] Handler Function or Callback URL
>
> | **Handler Function** | **Callback URL** |
> | - | - |
> | When you use the handler function, the response object of the successful payment (`razorpay_payment_id`, `razorpay_order_id` and `razorpay_signature`) is submitted to the Checkout Form. You need to collect these and send them to your server. | When you use a Callback URL, the response object of the successful payment (`razorpay_payment_id`, `razorpay_order_id` and `razorpay_signature`) is submitted to the Callback URL. |
>
> > [!WARNING]
> >
> > **Watch Out!**
> >
> > The Callback URL is not supported for Recurring Payments created using the registration link.

> [accordion] Sample Code
>
> ```html Checkout with handler functions theme={null}
> <button id = "rzp-button1"> Pay </button>
>   <script src = "https://checkout.razorpay.com/v1/checkout.js"> </script>
>   <script>
>     var options = {
>       "key": "[YOUR_KEY_ID]",
>       "order_id": "order_1Aa00000000001",
>       "customer_id": "cust_1Aa00000000001",
>       "recurring": "1",
>       "handler": function (response) {
>         alert(response.razorpay_payment_id);
>         alert(response.razorpay_order_id);
>         alert(response.razorpay_signature);
>       },
>        "notes": {
>          "invoice_number": "IRS1245",
>          "goods_description": "Digital Lamp"
>       },
>       "theme": {
>         "color": "#F37254"
>       }
>     };
>     var rzp1 = new Razorpay(options);
>     document.getElementById('rzp-button1').onclick = function (e) {
>       rzp1.open();
>       e.preventDefault();
>     }
>   </script>
> ```
>
> ```html Manual checkout with Callback URL theme={null}
> <button id = "rzp-button1"> Pay </button>
>   <script src = "https://checkout.razorpay.com/v1/checkout.js"> </script>
>   <script>
>     var options = {
>       "key": "[YOUR_KEY_ID]",
>       "order_id": "order_1Aa00000000001",
>       "customer_id": "cust_1Aa00000000001",
>       "recurring": "1",
>       "callback_url": "https://eneqd3r9zrjok.x.pipedream.net/",
>       "notes": {
>         "invoice_number": "IRS1245",
>         "goods_description": "Digital Lamp"
>       },
>       "theme": {
>         "color": "#F37254"
>       }
>     };
>     var rzp1 = new Razorpay(options);
>     document.getElementById('rzp-button1').onclick = function (e) {
>       rzp1.open();
>       e.preventDefault();
>     }
>   </script>
> ```
>
> > [accordion] Additional Checkout Fields
> >
> > You should send the following additional parameters along with the existing checkout options as a part of the authorisation transaction.
> >
> > **customer\_id** `string` *required*
> >
> > Unique identifier of the customer created in the [first step](#1-1-create-a-customer).
> >
> > **order\_id** `string` *required*
> >
> > Unique identifier of the  order created in the [second step](#1-2-create-an-order).
> >
> > **recurring** `string` *required*
> >
> > Indicates whether the recurring should be enabled or not. Possible values:
> >
> > * `1`: Recurring is enabled.
> > * `0`: Recurring is not enabled.
> > * `preferred`: Use this when you want to support **recurring payments** and **one-time payment** in the same flow.
> >
> > **notes** `object` *required*
> >
> > Key-value pair that can be used to store additional information about the entity. Maximum 15 key-value pairs, 256 characters (maximum) each. For example, `"note_key": "Beam me up Scotty”`.
> >
> > **invoice\_number** `string` *required*
> >
> > Invoice number of the generated invoice. Ensure that each payment has a unique invoice number, with a length of fewer than 40 characters.
> >
> > **goods\_description** `string`
> >
> > Description of the goods. For example, `Digital Lamp`.

> [!NOTE]
>
> **Handy Tips**
>
> For the Authorisation Payment to be successful in a day (for example, 5th June), you should create an Order and the Authorisation Transaction on the same day (5th June) before 11:59 pm.
