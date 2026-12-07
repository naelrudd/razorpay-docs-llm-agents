> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# 3. Create Subsequent Payments

> Create and charge subsequent payments using Razorpay APIs after the customer's selected payment method is successfully authorised.

Available in
🇮🇳 India

Given below are the steps to create and charge your customer subsequent payments:

## 3.1 Create an Order to Charge the Customer

You have to create a new order every time you want to charge your customers. This order is different from the one created during the authorisation transaction.

The following endpoint creates an order.

`POST /orders` \


```bash Request theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X POST https://api.razorpay.com/v1/orders \
-H "Content-Type: application/json" \
-d '{
    "amount": 1000,
    "currency": "INR",
    "merchant_id": "D2eavTHExqy97j",
    "customer_id": "cust_N8fv8Nftx5hato",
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

```json Success theme={null}
{
    "amount": 100,
    "amount_due": 100,
    "amount_paid": 0,
    "attempts": 0,
    "created_at": 1707812194,
    "currency": "INR",
    "entity": "order",
    "id": "order_NZvymM9zR5RErQ",
    "notes": {
        "notes_key_1": "Tea, Earl Grey, Hot",
        "notes_key_2": "Tea, Earl Grey... decaf."
    },
    "offer_id": null,
    "receipt": null,
    "status": "created"
}
```

```json Failure theme={null}
{
   "error":{
      "code":"BAD_REQUEST_ERROR",
      "description":"The id provided does not exist",
      "source":"business",
      "step":"payment_initiation",
      "reason":"input_validation_failed",
      "metadata":{
         
      }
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
> * Avoid using repetitive patterns (e.g., aaa, xyz, kkk kk).
> * Names like litri litri, Hfg Gh, or husi husi are not permitted.
> * Curse words or offensive names are prohibited.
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

You can create a payment against the `order_id` after you create an order.

## 3.2 Create a Recurring Payment

Once you have generated an `order_id`, use it to create a payment and charge the customer. The following endpoint creates a payment to charge the customer.

`POST /payments/create/recurring` \


```bash Request theme={null}
curl -u [YOUR_KEY_ID]:[YOUR_KEY_SECRET] \
-X POST https://api.razorpay.com/v1/payments/create/recurring \
-H "Content-Type: application/json" \
-d '{
    "email": "gaurav.kumar@example.com",
    "contact": "9000090000",
    "amount": 100,
    "currency": "INR",
    "order_id": "order_NZvymM9zR5RErQ",
    "customer_id": "cust_N8fv8Nftx5hato",
    "token": "token_NZveVUfP5fn0fq",
    "recurring": true,
    "description": "Creating recurring payment for Gaurav Kumar",
    "notes": {
        "invoice_number": "IRS91246",
        "goods_description": "Digital Lamp"
    }
}'
```

```json Success theme={null}
{
    "razorpay_payment_id": "pay_NaIzQ7tWUbI2J2",
    "razorpay_order_id": "order_NZvymM9zR5RErQ",
    "razorpay_signature": "0f74fc1b988d522e7b1f18d6e59300349166644bf527a9fff10d9428fc6fdcd0"
}
```

```json Failure theme={null}
{
   "error":{
      "code":"BAD_REQUEST_ERROR",
      "description":"Amount exceeds maximum amount allowed",
      "source":"business",
      "step":"payment_initiation",
      "reason":"input_validation_failed",
      "metadata":{
         
      }
   }
}
```

* You will get a `razorpay_payment_id`, `razorpay_order_id` and `razorpay_signature` as a response after the payment request is successfully processed.
* In the case of some banks, such as HDFC Bank and Axis Bank, the payment entity is in the `created` state since the charging system of these banks is file-based and can take some time.

> [accordion] Request Parameters
>
> **email** `string` *required*
>
> The customer's email address. For example, `gaurav.kumar@example.com`.
>
> **contact** `string` *required*
>
> The customer's contact number. For example, `9000090000`.
>
> **amount** `integer` *required*
>
> Amount in currency subunits. For cards, the minimum value is `100` (₹1).
>
> **currency** `string` *required*
>
> The 3-letter ISO currency code for the payment. Currently, we only support INR.
>
> **order\_id** `string` *required*
>
> The unique identifier of the order created in [Create an order to charge the customer](#3-1-create-an-order-to-charge-the-customer).
>
> **customer\_id** `string` *required*
>
> The unique identifier of the customer you want to charge. For example, `cust_1Aa00000000002`.
>
> **token** `string` *required*
>
> The `token_id` generated when the customer successfully completes the authorisation payment. Different payment instruments for the same customer have different `token_id`.
>
> **recurring** `boolean` *required*
>
> Possible values:
>
> * `true`: Recurring payment is enabled.
>
> * `false`: Recurring payment is not enabled.
>
> > [!NOTE]
> >
> > **Handy Tips**
> >
> > You can also pass the value as 'preferred' when you want to support recurring payments and one-time payment in the same flow.
>
> **description** `string`
>
> A user-entered description for the payment. For example, `Creating recurring payment for Gaurav Kumar`.
>
> **notes** `object` *required*
>
> Key-value pair that can be used to store additional information about the entity. Maximum 15 key-value pairs, 256 characters (maximum) each. For example, `"note_key": "Beam me up Scotty”`.
>
> **invoice\_number** `string` *required*
>
> Invoice number of the generated invoice. Ensure that each payment has a unique invoice number, with a length of fewer than 40 characters.
>
> **goods\_description** `string`
>
> Description of the goods. For example, `Digital Lamp`.

> [accordion] Response Parameters
>
> **razorpay\_payment\_id** `string`
>
> The unique identifier of the payment that is created. For example, `pay_1Aa00000000001`.
>
> **razorpay\_order\_id** `string`
>
> The unique identifier of the order that is created. For example, `order_1Aa00000000001`.
>
> **razorpay\_signature** `string`
>
> The signature generated by the Razorpay. For example, `9ef4dffbfd84f1318f6739a3ce19f9d85851857ae648f114332d8401e0949a3d`.
