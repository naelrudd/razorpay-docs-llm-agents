> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Segments

> Create a named group of users, products, locations or traffic sources once, then reuse it in your Magic dashboard rules.

Available in
🇮🇳 India

A segment is a named group of buyers, products, delivery locations or traffic sources. Create it once, then pick it in any Magic dashboard rule that accepts a segment condition. You do not rebuild the same logic in each rule.

> [!NOTE]
>
> This page covers Magic Checkout Pro, the Shopify custom app. It does not cover Shopify One-page Checkout (the public app) or other platforms.

**Segments** appears in the dashboard menu only after Razorpay turns the feature on for your account. No role or platform restriction applies. If you cannot see it, write to [magic-checkout-support@razorpay.com](mailto:magic-checkout-support@razorpay.com).

## Before You Start

* You have a Razorpay account with Magic Checkout.
* **Segments** is in your dashboard menu.

## Create a Segment

1. Log in to the [Razorpay Dashboard](https://dashboard.razorpay.com/) and go to **Magic Checkout** → **Segments**.

   ![Segments list with User, Catalog, Geography and Traffic Source filter tick boxes, a refresh icon, the Add segment button and a table of three segments](https://mintcdn.com/razorpay-881012b3/MHhgr8MVbacg06V2/static/docs-home/assets/magic-segments-list.jpg?fit=max\&auto=format\&n=MHhgr8MVbacg06V2\&q=85\&s=1ace2bb8fe258ebe22bf155fc6e89ac0)

2. Click **Add segment**. On an empty list the button is **Create segment**. A three-step window opens.

3. **Select type.** Choose what the segment holds, then click **Next**.

   | Type | What it groups |
   | - | - |
   | **User** | Buyers, by their behaviour and history. |
   | **Catalog** | Products from your catalogue. |
   | **Geography** | Delivery locations. |
   | **Traffic Source** | Shoppers, by UTM and checkout attributes. |

   ![Select type step with the four segment type options](https://mintcdn.com/razorpay-881012b3/MHhgr8MVbacg06V2/static/docs-home/assets/magic-segments-select-type.jpg?fit=max\&auto=format\&n=MHhgr8MVbacg06V2\&q=85\&s=6912baff369cabbbf01e4511706194ac)

4. **Add conditions.** Set the rules that decide who or what is in the segment.

   * The first row reads **A segment where**. Extra conditions are joined by **AND**.
   * In each row, pick an attribute (for example **Phone Number**), then an operator (for example **IN**), then enter the value.
   * To add a condition, click **+ Add condition**. The link appears only when every condition in the list uses an order-history attribute and all fields are complete. The order-history attributes are Order Count, Last Order Date, Amount Spent, Products Purchased, Has Past RTO, COD Order Count and COD Percentage. They appear only when Razorpay has turned on order-history conditions for your account. If you pick any other attribute, such as **Phone Number**, the segment keeps a single condition.
   * To build the segment from a list instead, click **Upload CSV**.

   ![Add conditions step with one condition row reading Phone Number and Select operator, an operator list showing IN, and the Upload CSV link](https://mintcdn.com/razorpay-881012b3/MHhgr8MVbacg06V2/static/docs-home/assets/magic-segments-add-conditions.jpg?fit=max\&auto=format\&n=MHhgr8MVbacg06V2\&q=85\&s=c06ffe19694b92760408062f368d2595)

   Click **Next**.

5. **Pick name.** Enter a **Segment name**, up to 255 characters. It must be unique for your account. Click **Make segment**.

   ![Pick name step with the Segment name field and Make segment button](https://mintcdn.com/razorpay-881012b3/MHhgr8MVbacg06V2/static/docs-home/assets/magic-segments-name.jpg?fit=max\&auto=format\&n=MHhgr8MVbacg06V2\&q=85\&s=effdb574de07329f2b3790198a6829c2)

### Build a Segment From a CSV

1. In the condition row, click **Upload CSV**. If you already set conditions, a prompt asks you to confirm. **Proceed to upload** erases those conditions. **Back** keeps them.
2. Under **Select type**, choose the type of items in your file.
3. Drop or select a `.csv` file. Only `.csv` is accepted. Download the **Sample CSV** to see the format.
4. Keep the file to 1 million rows or fewer. If a row repeats, only the first entry counts.
5. Click **Next**. When the file is accepted, the window closes and the file shows in the condition row.

A CSV segment allows one condition row. A CSV is a one-time snapshot. It does not sync with an external CRM list or audience.

If you see **Unable to set up upload. Please close and retry.**, close the window and click **Upload CSV** again. The upload link is created when the window opens and lasts one hour.

## After You Save

The segment appears in the **Segments** list. Tick **User**, **Catalog**, **Geography** or **Traffic Source** above the list to filter by type. The refresh icon reloads the list.

* A segment built from user behaviour conditions, such as Order Count, Amount Spent or Has Past RTO, is ready to use in rules at once.
* A segment built from a CSV, or from any attribute that is not based on order history, waits in a queue. While it waits, its name shows a spinner. It becomes active when processing finishes.
* A failed segment shows an alert icon. Failed segments cannot be edited. Create the segment again.

## Use a Segment in a Rule

Example: block COD for a list of pin codes. Create a pin code segment first. Then go to **Magic Checkout** → **Setup & Settings** → **Cash On Delivery** → **Advanced COD** and create a **Block COD Orders** workflow. Under the **Location** condition, open the **Select segments** picker and tick your segment. The **Usage** column shows how many rules already use each segment. For the workflow steps, see [Advanced COD](https://razorpay.com/docs/payments/cod-magic-checkout/shopify/cod/advanced-cod.md).

## Edit a Segment

Click the edit icon in the row, or click the segment name. The window opens at **Add conditions** with your saved data. The **Select type** step is skipped. Click **Save changes** when you finish.

If you close the window with no conditions set, you can restore the saved version or keep editing. If you close with unsaved changes, you can exit and discard them, or stay.

The edit icon and the clickable name are hidden on segments built from order-history conditions, unless Razorpay has turned on order-history conditions for your account. To edit one, write to [magic-checkout-support@razorpay.com](mailto:magic-checkout-support@razorpay.com).

## Why Is This Not Working?

> [accordion] Segments is not in my dashboard menu.
>
> The feature is not yet enabled for your account. Write to [magic-checkout-support@razorpay.com](mailto:magic-checkout-support@razorpay.com) to request access. Once the feature is on, no role restriction hides it from a dashboard user.

> [accordion] The **+ Add condition** link is not appearing.
>
> Check that every condition already in the list uses an order-history attribute and that all fields (attribute, operator and value) are complete. If you pick any other attribute, the segment keeps a single condition. Order-history attributes appear only when Razorpay has turned on order-history conditions for your account. A CSV segment also allows only one condition row.

> [accordion] The segment has been processing for a long time.
>
> Hover over the segment name. If the tooltip says the segment is in queue, it is still processing. CSV uploads always go through this queue. If the tooltip says **Segment creation failed**, the upload failed. Upload the file again to create the segment.

> [accordion] The Upload CSV window shows **Unable to set up upload. Please close and retry.**
>
> The upload link is created when the window opens and is valid for one hour. Close the **Upload segment** window and click **Upload CSV** again to get a new link.

> [accordion] I cannot edit a segment because the edit icon is missing.
>
> The segment is built from order-history conditions, and Razorpay has not turned on order-history conditions for your account. Write to [magic-checkout-support@razorpay.com](mailto:magic-checkout-support@razorpay.com) to request this.

> [accordion] I cannot delete a segment.
>
> A segment cannot be deleted while any rule uses it. When you pick a segment inside a rule, the **Usage** column in the **Select segments** picker shows how many rules use each segment. Update those rules to use a different segment, then delete the segment.

> [accordion] The dashboard shows a naming conflict when I save.
>
> Segment names must be unique for your account. Choose a different name. The name is checked only when you click **Make segment** (or **Save changes** when editing).

> [accordion] The page shows **Failed to load segments.**
>
> Click **Try again**. If it keeps happening, write to [magic-checkout-support@razorpay.com](mailto:magic-checkout-support@razorpay.com).

## What This Cannot Do

* Show how many buyers, products or locations are in a segment. The list and the segment picker show no member count.
* Allow more than one condition when any condition uses an attribute that is not based on order history.
* Allow more than one condition on a CSV segment.
* Show a detail page for a segment. Clicking the name opens the edit window.
* Sync with an external CRM list or audience.
