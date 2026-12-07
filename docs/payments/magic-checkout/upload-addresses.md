> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload Addresses

> Load many customer addresses into Magic Checkout at once with a spreadsheet.

Available in
🇮🇳 India

Upload Addresses lets you load many customer addresses into Magic Checkout at once, from one spreadsheet. To upload addresses from your own systems, use the [Customer Address API](https://razorpay.com/docs/payments/magic-checkout/apis/customer-address.md) instead.

> [!NOTE]
>
> This page covers Magic Checkout Pro, the Shopify custom app. It does not cover Shopify One-page Checkout (the public app) or other platforms.

Every Magic Checkout account can use Upload Addresses. No plan, role or feature gate applies.

## Before You Start

* You have a Razorpay Magic Checkout account.
* You have a spreadsheet in **.xlsx** format, built from the sample template on the **Upload Addresses** page.

## Upload a Batch

1. Log in to the [Razorpay Dashboard](https://dashboard.razorpay.com/) and go to **Magic Checkout** → **Setup & Settings** → **Upload Addresses**.

   ![Upload Addresses page with the Upload Address File button and an empty batch table showing No Batch Files Found](https://mintcdn.com/razorpay-881012b3/Mdi-3-TsTmXHNXGd/static/docs-home/assets/magic-upload-addresses-list.jpg?fit=max\&auto=format\&n=Mdi-3-TsTmXHNXGd\&q=85\&s=0d2d068b967e142daf33b6d1cf965686)

2. Click **Upload Address File**.

   ![Upload Addresses modal with the drop area for a .xlsx file (50 MB maximum) and the Keep in mind list](https://mintcdn.com/razorpay-881012b3/Mdi-3-TsTmXHNXGd/static/docs-home/assets/magic-upload-addresses-modal.jpg?fit=max\&auto=format\&n=Mdi-3-TsTmXHNXGd\&q=85\&s=567a09127c03bb14d0245cabef04dd97)

3. Check your file against these rules. They are listed under **KEEP IN MIND** in the window.

   * Follow the sample template. Click the **sample file** link in the window to download it.
   * Fill in **Name, Contact, Address Line1, City, State, Country and Zipcode** on every row. These cannot be blank.
   * The `address_type` column is optional. If you have labels, use home, office or other.
   * Keep the file to 50 MB or smaller, and to 1,000,000 rows or fewer (the window shows this as **1M**).

4. Select your .xlsx file and click **Create Batch**. The button shows **Creating & Sending...** while the batch is sent. Wait for the success message before you close the window.

## Check the Result

When the batch is sent, the window tells you the upload was successful. It also tells you to upload a new batch for any address that could not be processed. The page stays where it is. Close the window to go back to **Upload Addresses**. The **Batch Uploads** table now has a row for your batch.

![Batch table with two rows at Processed status, each with a Rejected Addresses link and download icon in the Actions column](https://mintcdn.com/razorpay-881012b3/Mdi-3-TsTmXHNXGd/static/docs-home/assets/magic-upload-addresses-table.jpg?fit=max\&auto=format\&n=Mdi-3-TsTmXHNXGd\&q=85\&s=b318c64bf50cf782e51f55eb6fa19b8c)

The **Status** column tells you where the batch stands:

| Status | Meaning |
| - | - |
| Processing | The batch has not finished. A partly processed batch also shows Processing. |
| Processed | The batch has finished. Rows that could not be saved are listed in the downloadable output file. |
| Failed | The batch could not be processed. Correct the file and upload a new batch. |
| Cancelled | The batch was cancelled and did not finish. |

### Fix Rejected Addresses

When a batch is **Processed**, the **Actions** column shows a **Rejected Addresses** link. Click it to download the rows that could not be saved. Correct them and upload them again as a new batch.

The link stops working one month after the upload date. Download the file within that month.

## Why Is This Not Working?

> [accordion] The batch status shows Failed.
>
> Check that the file is in .xlsx format, is 50 MB or smaller and has no more than 1,000,000 rows. Confirm that every row has a value in each of the mandatory columns: Name, Contact, Address Line1, City, State, Country and Zipcode. Then upload a new batch.

> [accordion] The Rejected Addresses link is greyed out.
>
> The link is disabled one month after the batch was uploaded. Download the rejected-addresses file within one month of each upload.

> [accordion] The Rejected Addresses download fails.
>
> The page shows **Something went wrong. Please try again later.** If it keeps happening, write to [magic-checkout-support@razorpay.com](mailto:magic-checkout-support@razorpay.com) with the batch details.

> [accordion] Upload Addresses does not appear in my Dashboard.
>
> Go to **Setup & Settings** → **Upload Addresses**. Upload Addresses is available on all Magic Checkout accounts with no access gate. If it does not appear, write to [magic-checkout-support@razorpay.com](mailto:magic-checkout-support@razorpay.com).

## What This Cannot Do

* Accept files in any format other than **.xlsx**.
* Accept a file larger than 50 MB or with more than 1,000,000 rows in a single batch.
* Retry individual rejected rows. Download the **Rejected Addresses** file, correct the rows and upload a new batch.
* Show the **Rejected Addresses** download after the one-month expiry from the upload date.
