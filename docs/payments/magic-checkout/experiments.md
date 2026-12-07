> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Experiments

> Run A/B tests on your checkout and see which version performs better before you roll it out to all buyers.

Available in
🇮🇳 India

Experiments lets you A/B test surfaces such as the checkout flow and the Magic cart. Your current checkout is the control. You pick a configuration to test against it. Razorpay splits a share of your buyers between the two, and you read the results to decide which version to ship.

> [!NOTE]
>
> This page covers Magic Checkout Pro, the Shopify custom app. It does not cover Shopify One-page Checkout (the public app) or other platforms.

> [!WARNING]
>
> **Who can see Experiments**
>
> The **Experiments** tab appears only when all of these are true. Check each before you contact support.
>
> 1. Your account is enabled for experiments. Razorpay turns this on for each merchant. You cannot turn it on yourself.
> 2. Your store is on Shopify.
> 3. Your user role is Owner, Admin or Pseudo Owner. Manager, Finance and Operations sub-users do not see the tab, even if they can open every other Magic Checkout setting.

## Before You Start

* A Shopify store with Magic Checkout installed.
* Experiments enabled on your account by Razorpay.
* A logged-in user with the Owner, Admin or Pseudo Owner role.

## Create an Experiment

1. Log in to the [Razorpay Dashboard](https://dashboard.razorpay.com/) and go to **Magic Checkout** → **Experiments**.

   ![Experiments page empty state with the heading Create your first experiment and a + Create experiment button](https://mintcdn.com/razorpay-881012b3/LlkZ3CdoTGs9LnrL/static/docs-home/assets/magic-experiments-list.jpg?fit=max\&auto=format\&n=LlkZ3CdoTGs9LnrL\&q=85\&s=e1753f90cf2dc8e5aae75287d5afdfed)

2. Click **+ Create experiment**. The modal has three steps: **Select type**, **Pick variants** and **Allocate users**.

3. **Select type.** Enter an experiment name of at least 3 characters. Under **Surface type**, pick a surface marked **Available for experiment**. A surface marked **Already in experiment** is locked until that experiment ends. Click **Next**.

   ![Select type step with the Experiment name field and Surface type options](https://mintcdn.com/razorpay-881012b3/LlkZ3CdoTGs9LnrL/static/docs-home/assets/magic-experiments-select-type.jpg?fit=max\&auto=format\&n=LlkZ3CdoTGs9LnrL\&q=85\&s=4b24375fd3e732798261e8ccbf8c263a)

4. **Pick variants.** Under **Test variant**, click **Pick test variant** and choose the configuration to test. You cannot edit that variant while it is in the experiment. The **Control** arm is always your current live checkout, shown as **Live checkout (default)**. You cannot change it. Click **Next**.

   ![Pick variants step with the Test variant selector and the read-only Control section](https://mintcdn.com/razorpay-881012b3/LlkZ3CdoTGs9LnrL/static/docs-home/assets/magic-experiments-pick-variants.jpg?fit=max\&auto=format\&n=LlkZ3CdoTGs9LnrL\&q=85\&s=0763823348610cc8836c7db9bd971d7e)

5. **Allocate users.** Under **Traffic**, choose **5%**, **10%**, **20%** or **Custom**. It starts at **5%**. For **Custom**, enter a whole number from 1 to 100. Decimals and values outside that range are rejected. The **Traffic split** preview shows how buyers divide between Test, Control and outside the experiment.

   The percentage is the total share of your buyers who enter the experiment, not the share who see the test. For example, at **5%** the preview shows 2.5% in Test and 2.5% in Control, and the other 95% stay outside the experiment and see your live checkout.

6. To save without starting, click **Save as draft**. To start now, click **Start experiment**.

   ![Allocate users step showing traffic presets and the Traffic split preview](https://mintcdn.com/razorpay-881012b3/LlkZ3CdoTGs9LnrL/static/docs-home/assets/magic-experiments-allocate-users.jpg?fit=max\&auto=format\&n=LlkZ3CdoTGs9LnrL\&q=85\&s=2eef686351f0a6f41f99019def7d7c8e)

After the first save, **Save as draft** disappears from the modal and **Start experiment** becomes **Retry start**. To launch a saved draft, open it from the experiments list and click **Start experiment** on its detail screen.

## Follow an Experiment

The experiments list shows each experiment's surface, name, status, traffic share and a date. Click a row to open its detail screen. Before you create any experiment, the page shows **Create your first experiment**.

| Status | What the date shows | Primary button | Kebab menu (⋮) |
| - | - | - | - |
| **Draft** | Created date | **Start experiment** | **Edit traffic share** |
| **Running** | Start date and run time | **Publish test variant** | **Abandon experiment** |
| **Shipped** | Ship date | None | None |
| **Abandoned** | End date | None | None |

You cannot change traffic after an experiment starts. **Edit traffic share** works on drafts only.

The detail screen shows a card for the Control and for the Test variant, with its traffic share. Once the experiment runs, each card shows its exposure, the number of checkouts. A draft shows **Exposure: NA**. A metrics table compares Control and Test for each metric, with the difference and a significance figure. Confidence above 99% shows as **>99%**.

![Experiment detail screen for a running experiment with Test and Control variant cards, a metrics table with Checkout conversion and Average order value rows, and the Publish test variant button](https://mintcdn.com/razorpay-881012b3/LlkZ3CdoTGs9LnrL/static/docs-home/assets/magic-experiments-detail.jpg?fit=max\&auto=format\&n=LlkZ3CdoTGs9LnrL\&q=85\&s=b15a763f4e5d63c8e18b971612290477)

## Publish the Winning Variant

Click **Publish test variant** on a running experiment.

* If the experiment has met the evidence bar, it ships at once. By default the bar is at least 14 days of running, at least 1,000 exposures per arm and a statistically significant result on the primary metric.
* If any condition is not met, **Publish before significance?** opens. It lists the unmet conditions and warns that results below the bar are more likely to be noise than a real winner. Click **Keep testing** to carry on, or **Publish anyway** to override.

Once published, the experiment moves to **Shipped** and 100% of your buyers see the published variant.

## Stop an Experiment

On a running experiment, click the kebab menu (⋮) and then **Abandon experiment**. You return to the experiments list. You cannot undo this.

## Why Is This Not Working?

> [accordion] The Experiments tab is not visible on my dashboard.
>
> Check the conditions in the box at the top of this page.
>
> * Razorpay must have enabled experiments on your account. You cannot turn it on yourself.
> * Your store must be on Shopify.
> * Your role must be Owner, Admin or Pseudo Owner. Manager, Finance and Operations sub-users cannot see the tab.

> [accordion] The surface I want shows "Already in experiment".
>
> A surface can run only one experiment at a time. End or abandon the existing experiment on that surface, then create a new one.

> [accordion] The Next button on Select type stays disabled.
>
> The **Experiment name** must be at least 3 characters and a surface must be selected. Both must be true at the same time.

> [accordion] The Start experiment and Save as draft buttons on Allocate users are disabled.
>
> If you picked **Custom**, the **Custom traffic %** field must hold a whole number from 1 to 100. Decimals, zero and values above 100 are rejected. The presets (**5%**, **10%**, **20%**) turn both buttons on at once.

> [accordion] The "Traffic split looks wrong" alert appears on the detail screen.
>
> The variants did not receive the share of traffic they were set up for. The message shows the p-value. Treat all results as unreliable until the mismatch is fixed.

> [accordion] The Publish before significance? dialog appeared even though the experiment has run for more than 14 days.
>
> The dialog appears when any condition is unmet: fewer than 14 days have passed, one arm has fewer than 1,000 exposures or the primary metric is not yet statistically significant. The dialog lists which are unmet. Click **Keep testing** to continue or **Publish anyway** to override.

> [accordion] The experiment has run for 14 days but still shows Not significant.
>
> Significance depends on how many exposures you have and how big the difference between variants is. A small difference needs more exposures. Keep the experiment running, or publish the variant you prefer with **Publish anyway**.

> [accordion] I can no longer see the Save as draft button.
>
> After a draft is saved, **Save as draft** disappears and **Start experiment** becomes **Retry start** in the creation modal. Open the experiment from the list and click **Start experiment** on the detail screen.

## What This Cannot Do

* Run more than one experiment on the same surface at the same time.
* Let you choose or change the control. It is always the current live checkout.
* Change the traffic after an experiment has started.
* Undo or restart an abandoned experiment.
* Show the Experiments tab to Manager, Finance or Operations sub-users.
* Show the Experiments tab on the earlier Magic Checkout dashboard menu.
