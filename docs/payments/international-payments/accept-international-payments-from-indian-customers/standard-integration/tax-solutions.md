---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://razorpay.com/docs/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Tax Solutions for Standard Checkout

> Integrate Razorpay Tax Solutions with Web Standard Checkout to collect IGST on digital services sold to Indian customers and support GST invoicing.

Available in
🇮🇳 India

Use Razorpay Tax Solutions with Web Standard Checkout to collect Integrated Goods and Services Tax (IGST) on digital services, including Online Information and Database Access or Retrieval (OIDAR) services, sold to Indian customers.

## Prerequisites

* Contact your Razorpay account manager to enable Tax Solutions. Share your Goods and Services Tax Identification Number (GSTIN). If you need a GSTIN, ask your account manager to connect you with the Razorpay Tax team for registration support.
* Tell your account manager whether your prices include tax or whether Checkout should add tax to the order amount.
* Provide the default Services Accounting Code (SAC) for your primary service category. For example, use `998314` for SaaS. If you use invoicing, pass the applicable SAC for each line item even if you have a default SAC.
* [Generate your API keys](https://razorpay.com/docs/api/authentication.md#generate-api-keys).

> [accordion] Supported Services Accounting Codes
>
> Contact your Razorpay account manager to request support for a SAC outside this list.
>
> | Business category | SAC | Service description |
> | - | - | - |
> | Computer Software Stores | `997331` | Licensing for the right to use computer software and databases |
> | Digital Goods: Applications | `998314`, `998315` | IT design & development / Hosting & IT infra provisioning |
> | Digital Goods: Applications | `998315` | Hosting and IT infrastructure provisioning |
> | Digital Goods: Large Digital Goods Merchant | `998434` | Software downloads |
> | Computer Programming, Integrated Systems Design & Data Processing | `998314` | IT design and development services |
> | Computer Programming, Integrated Systems Design & Data Processing | `998314`, `998319` | IT design & development / Other IT services n.e.c. |
> | Computer Programming, Integrated Systems Design & Data Processing | `998313`, `998316` | IT consulting & support / IT infra & network management |
> | Management, Consulting & Public Relations | `998313` | IT consulting and support services |
> | Management, Consulting & Public Relations | `998311`, `998312` | Management consulting / Business consulting services |
> | Professional Services (n.e.c.) | `998319`, `998399` | Other IT services / Other professional & technical services n.e.c. |
> | Business Services (n.e.c.) | `998312`, `998319` | Business consulting / Other IT services n.e.c. |
> | Stenographic & Secretarial Support Services | `998319` | Other IT services n.e.c. |
> | Computer Network Services | `998422` | Internet access services (wired & wireless) |
> | Fax / Telecommunication Services | `998411`–`998419` | Telephony & other telecommunications services |
> | Telecommunication Service | `998411`–`998419` | Telephony & other telecommunications services |
> | Digital Goods: Media, Books, Movies, Music | `998432` | On-line audio content |
> | Digital Goods: Media, Books, Movies, Music | `998433` | On-line video content |
> | Cable & Other Pay Television | `998466`, `998465` | Home programme distribution / Broadcasting services |
> | Cable & Other Pay Television | `998422` | Internet access services |
> | Books, Periodicals & Newspapers | `998431` | On-line text-based information (online books/periodicals) |
> | Books | `998431`, `998911` | On-line text / Publishing on fee basis / Printed books |
> | News | `998431`, `998441` | On-line text-based info / News agency services |
> | Video Tape Production & Distribution | `999614` | Motion picture/video/TV programme distribution |
> | Correspondence Schools | `999293`, `999294` | Commercial training & coaching / Other education n.e.c. |
> | Vocational Schools & Trade Schools | `999293`, `999232` | Commercial training & coaching / Secondary technical & vocational |
> | Child Care Services | `999351` | Child day-care services |
> | Dance Halls, Studios & Schools | `999291`, `999293` | Cultural education / Commercial training & coaching |
> | Advertising Services | `998361`, `998365` | Advertising services / Sale of internet advertising space |
> | Advertising Services | `998365`, `998362` | Internet ad space / Sale of ad space on commission |
> | Advertising Services | `998361`, `998397` | Advertising services / Sponsorship & brand promotion |
> | Commercial Photography & Graphic Design | `998382`, `998391` | Advertising photography / Specialty design services |
> | Photography Labs | `998386` | Photographic & videographic processing services |
> | Photographic Studio | `998381`, `998383` | Portrait / event photography services |
> | Video Game Arcades / Establishments | `999699` | Other recreation & amusement services n.e.c. |
> | Recreation Services | `999699` | Other recreation & amusement services n.e.c. |
> | Digital Goods: Games | `998434`, `999699` | Software downloads / Other recreation |
> | Digital Goods: Games | `999699` | Other recreation & amusement services n.e.c. |
> | Digital Goods: Games | `999692`, `999699` | Betting (money-based) / Other recreation (free-to-play) |
> | Amusement Parks, Circuses | `999691` | Amusement park & similar attraction services |
> | Golf Courses | `999652` | Sports & recreational sports facility operation |
> | Country & Athletic Clubs | `999659` | Other sports & recreational sports services n.e.c. |
> | Billiard / Bowling Establishments | `999699` | Other recreation & amusement services n.e.c. |
> | Accounting Services | `998221`–`998229` | Accounting & financial advisory services |
> | Legal Services | `998211`–`998219` | Legal services |
> | Tax Preparation Services | `9982` | Accounting services |
> | Architectural Services | `998321`–`998328` | Architectural & landscape services |
> | Interior Design & Architect | `998391` | Specialty design services (incl. interior design) |
> | Employment Agencies | `9985` | Support services (employment/HR) |
> | Security Agencies | `9985` | Security services |
> | Facility Management / Cleaning | `9985` | Support services |
> | Dietician, Health Coaching, Spa | `999723`, `999722` | Physical well-being / cosmetic treatment services |
> | Fitness, Sporting Clubs | `999723`, `999652` | Physical well-being / sports facility operation |
> | Barber & Beauty Shops | `999721`, `999722` | Hairdressing & barbers / cosmetic treatment |
> | Massage Parlors | `999723` | Physical well-being services |
> | Religious Organizations | `999591` | Religious services |
> | RWA / Associations & Membership | `9995` | Services of membership organisations |
> | Neighbourhood Network | `9995` | Services of membership organisations |
> | Typesetting & Engraving | `9989` | Publishing, printing & reproduction services |
> | Warehousing | `9967`, `9985` | Storage & warehousing services |
> | Rental (Equipment/Goods) | `9973` | Leasing or rental services |
> | Auto Repair / Service Shops | `9987` | Maintenance, repair & installation services |
> | Lending / Securities / Forex | `9971` | Financial & related services |
> | Insurance | `9971` | Financial & related services |
> | Coworking / Space Rental / Real Estate Agents | `9972` | Real estate services |
> | Matchmaking | `9997` | Other miscellaneous services |
> | Laboratories | `999316`, `998346` | Medical lab & diagnostic imaging / Technical testing |

## 1. Create an Order on Your Server

Tax Solutions on Web Standard Checkout supports one-time payments.

Use the [Create an Order API](https://razorpay.com/docs/api/orders/create.md) to create an order with the customer's details and Indian address. Include line items to support GST invoicing. If you only need to collect tax, see [Integrate Without Invoicing](#integrate-without-invoicing).

`POST /v1/orders`

```bash cURL theme={null}
curl -u '[YOUR_KEY_ID]:[YOUR_KEY_SECRET]' \
  -X POST https://api.razorpay.com/v1/orders \
  -H 'Content-Type: application/json' \
  -d '{
    "amount": 5500000,
    "currency": "INR",
    "receipt": "receipt#1",
    "line_items_total": 5500000,
    "line_items": [
      {
        "type": "digital_products",
        "sku": "plan_pro_annual",
        "name": "Pro Plan - Annual",
        "price": 5500000,
        "quantity": 1,
        "digital_products": {
          "other_product_codes": {
            "in_sac": "998314"
          }
        }
      }
    ],
    "customer_details": {
      "name": "Gaurav Kumar",
      "email": "gaurav.kumar@example.com",
      "contact": "+919000090000",
      "shipping_address": {
        "city": "Bengaluru",
        "state": "Karnataka",
        "country": "IND",
        "zipcode": "560095"
      }
    }
  }'
```

```json Response theme={null}
{
  "id": "order_NGrgEcmYJsfUyl",
  "entity": "order",
  "amount": 5500000,
  "amount_paid": 0,
  "amount_due": 5500000,
  "currency": "INR",
  "receipt": "receipt#1",
  "status": "created",
  "attempts": 0,
  "created_at": 1796256000
}
```

> [accordion] Request Parameters
>
> **amount** `integer` *required*
>
> Order amount in the smallest currency subunit. For example, pass `5500000` for ₹55,000.
>
> **currency** `string` *required*
>
> Three-letter ISO currency code. For example, `INR`.
>
> **receipt** `string`
>
> Your internal receipt reference for the order. Use a unique value of up to 40 characters.
>
> **line\_items\_total** `integer`
>
> Sum of the line item amounts in the smallest currency subunit. Required for invoicing.
>
> **line\_items** `array`
>
> List of items in the order. Required for invoicing.
>
> **properties**
>
> **type** `string` *required*
>
> Set this to `digital_products` for digital products and OIDAR services.
>
> **sku** `string`
>
> Your product SKU or plan identifier.
>
> **name** `string` *required*
>
> Display name of the item.
>
> **price** `integer` *required*
>
> Item price in the smallest currency subunit.
>
> **quantity** `integer` *required*
>
> Number of units of the item.
>
> **digital\_products.other\_product\_codes.in\_sac** `string` *required*
>
> SAC for the item. Pass this even if your account has a default SAC.
>
> **customer\_details** `object` *required*
>
> Customer and address details.
>
> **properties**
>
> **name** `string` *required*
>
> Customer name, 5–50 characters. Use English letters and spaces only.
>
> **email** `string`
>
> Customer's email address.
>
> **contact** `string`
>
> Customer's phone number. Use up to 15 characters including the country code.
>
> **shipping\_address.line1** `string`
>
> First address line, 3–100 characters.
>
> **shipping\_address.line2** `string`
>
> Second address line, 3–100 characters.
>
> **shipping\_address.city** `string` *required*
>
> City name, 3–50 characters.
>
> **shipping\_address.state** `string` *required*
>
> Full state name. For example, `Karnataka`.
>
> **shipping\_address.country** `string` *required*
>
> Three-letter ISO country code. Pass `IND` for India, the supported country for the address.
>
> **shipping\_address.zipcode** `string` *required*
>
> Six-digit Indian postal code.
>
> **customer\_id** `string`
>
> Identifier of a customer you previously created using the [Customers API](https://razorpay.com/docs/api/customers/create.md).

> [accordion] Response Parameters
>
> **id** `string`
>
> Unique Razorpay order ID. Pass this value as `order_id` when you open Checkout.
>
> **entity** `string`
>
> Type of entity returned. The value is `order`.
>
> **amount** `integer`
>
> Amount for which Razorpay created the order, in the smallest currency subunit.
>
> **amount\_paid** `integer`
>
> Amount already paid against the order, in the smallest currency subunit.
>
> **amount\_due** `integer`
>
> Amount pending against the order, in the smallest currency subunit.
>
> **currency** `string`
>
> Three-letter ISO currency code for the order. For example, `INR`.
>
> **receipt** `string`
>
> Your internal receipt reference sent in the request.
>
> **status** `string`
>
> Current status of the order.
>
> * `created` Razorpay has created the order and there have been no payment attempts.
> * `attempted` A customer has attempted payment and Razorpay has yet to capture a payment for the order.
> * `paid` Razorpay has captured a payment for the order. The order keeps this status even if you refund the payment.
>
> **attempts** `integer`
>
> Number of successful and failed payment attempts against the order.
>
> **created\_at** `integer`
>
> Unix timestamp in seconds when Razorpay created the order.

## 2. Integrate with Checkout

Follow the [client-side integration steps](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/integration-steps.md#2-integrate-with-checkout-on-client-side) to load `checkout.js` and open Checkout. Pass the following values from the order your server created.

> [accordion] Checkout Options
>
> **order\_id** `string` *required*
>
> The `id` returned by the Orders API.
>
> **amount** `integer` *required*
>
> The order amount in the smallest currency subunit. For example, `5500000` for ₹55,000.
>
> **currency** `string` *required*
>
> The currency code returned by the Orders API. For example, `INR`.

Use your API Key ID for the Checkout `key` option. Keep the Key Secret on your server. Tax Solutions uses the order details and your account configuration to show the IGST breakdown in Checkout.

On successful payment, the Checkout `handler` receives the following fields. Send them to your server for signature verification.

> [accordion] Response Parameters
>
> **razorpay\_payment\_id** `string`
>
> Unique identifier of the successful payment.
>
> **razorpay\_order\_id** `string`
>
> Identifier of the Razorpay order associated with the payment.
>
> **razorpay\_signature** `string`
>
> Signature generated by Razorpay. Use it to verify the authenticity of the payment response on your server.

### How Checkout Applies Tax

Checkout supports two pricing models, inclusive and exclusive.

* **Inclusive pricing**. Checkout shows the base amount and IGST separately. The order amount already includes the tax.
* **Exclusive pricing**. Checkout adds IGST to the order amount and shows the tax as a separate line item.

This exclusive pricing example shows how Checkout adds IGST to the subtotal in the **Price summary**.

![Checkout Price summary for exclusive pricing with a ₹1.00 subtotal, ₹0.18 IGST and a ₹1.18 grand total](https://mintcdn.com/razorpay-881012b3/GxXQHUoFjO-i7huO/static/docs-home/assets/tax-solutions-checkout-price-summary.png?fit=max\&auto=format\&n=GxXQHUoFjO-i7huO\&q=85\&s=8c097c9f990eecbc888b31d56714eb4b)

For business purchases, the buyer selects **Add GSTIN**, enters their GSTIN and selects **Verify**. If the GSTIN is valid, reverse charge applies and Checkout adds no GST.

![Add GSTIN option next to Buying as a business in Checkout](https://mintcdn.com/razorpay-881012b3/GxXQHUoFjO-i7huO/static/docs-home/assets/tax-solutions-checkout-add-gstin.png?fit=max\&auto=format\&n=GxXQHUoFjO-i7huO\&q=85\&s=33776334f561f29dc80ca13ae7b35dcf)

![Checkout GST Number dialog with a GSTIN field, a Verify button and a message that reverse charge applies](https://mintcdn.com/razorpay-881012b3/GxXQHUoFjO-i7huO/static/docs-home/assets/tax-solutions-checkout-gstin-dialog.png?fit=max\&auto=format\&n=GxXQHUoFjO-i7huO\&q=85\&s=e487f4976614b7434e53770287c86fde)

For partial and full refunds, Razorpay automatically reverses the applicable tax and creates a corresponding tax reversal entry.

## 3. Verify the Payment Signature

On your server, join the order ID you stored when you created the order and the `razorpay_payment_id` returned by Checkout, with a pipe (`|`) between them. Generate an HMAC-SHA256 digest using your API Key Secret and compare it with `razorpay_signature`. Use the order ID from your server for the digest.

Follow the [signature verification steps](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/integration-steps.md#5-verify-payment-signature) and [verify the payment status](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/integration-steps.md#6-verify-payment-status) before fulfilling the order.

## Integrate Without Invoicing

If you only need tax collection, omit `line_items` and `line_items_total` when creating the order. Continue to send `customer_details` with the Indian address. Checkout calculates tax using the default SAC and pricing model configured for your account.

```bash cURL theme={null}
curl -u '[YOUR_KEY_ID]:[YOUR_KEY_SECRET]' \
  -X POST https://api.razorpay.com/v1/orders \
  -H 'Content-Type: application/json' \
  -d '{
    "amount": 5500000,
    "currency": "INR",
    "receipt": "receipt#2",
    "customer_details": {
      "name": "Gaurav Kumar",
      "email": "gaurav.kumar@example.com",
      "contact": "+919000090000",
      "shipping_address": {
        "city": "Bengaluru",
        "state": "Karnataka",
        "country": "IND",
        "zipcode": "560095"
      }
    }
  }'
```

The Orders API returns the response parameters described in [Create an Order on Your Server](#1-create-an-order-on-your-server). Use the returned order ID in Checkout and verify the payment signature on your server.

## Related Information

* [Web Standard Checkout Integration Steps](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/integration-steps.md)
* [Troubleshooting & FAQs](https://razorpay.com/docs/payments/payment-gateway/web-integration/standard/troubleshooting-faqs.md)
