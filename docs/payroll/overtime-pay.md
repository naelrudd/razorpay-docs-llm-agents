> ## Documentation Index
> Fetch the complete documentation index at: https://razorpay.com/docs/llms.txt
> Use this file to discover all available pages before exploring further.

# Overtime Pay

> Set up overtime pay rules in RazorpayX Payroll, add overtime hours each month, and download the statutory overtime register.

Available in
🇮🇳 India

RazorpayX Payroll calculates overtime (OT) pay for you. You define your overtime pay rules once, provide the overtime hours each month, and Payroll computes the overtime amount, adds it to the employee's salary and shows it on the payslip. You can also download a day-wise overtime register for your statutory records.

> [!NOTE]
>
> **Before you start**
>
> Overtime auto-calculation requires **Payroll 2.0**. If your organisation is on Payroll 1.0, [contact support](https://razorpay.com/docs/payroll/plans.md#contact-support) to migrate.

## How Overtime Pay Works

There are two ways to provide overtime hours to Payroll. Choose the one that matches how you track attendance:

| Method | Best for | How hours reach Payroll |
| - | - | - |
| [Manual overtime](#manual-overtime) | Organisations that enter overtime themselves. | You enter overtime hours each month, per employee or via bulk upload. |
| [UbiAttendance-integrated overtime](#ubiattendance-integrated-overtime) | Organisations on Payroll 2.0 that have set up overtime sync with UbiAttendance. | UbiAttendance sends approved overtime hours to Payroll. |

Regardless of the method, the overall flow is the same:

1. **Set up your overtime pay rules.** A one-time setup where you define how overtime is paid — for example, 1.5× the hourly rate on weekdays or a flat amount per hour on holidays.
2. **Provide overtime hours each month.** Enter hours manually or use UbiAttendance to sync approved hours.
3. **Run payroll.** Payroll calculates the overtime amount from your rules and the hours, and includes it in the payroll run automatically.
4. **Download the overtime register.** Export a day-wise overtime report for your compliance records whenever you need it.

## Manual Overtime

Use this method if you track overtime yourself or if your attendance integration does not sync overtime.

### Create Formula Cards for Manual Overtime

You define overtime pay rules as reusable **formula cards**. Each formula card describes one way of paying overtime, and you can apply any card to any employee. You can create as many formula cards as your overtime policy needs.

Each formula card uses one of the following rate types:

| Rate type | Description | Example |
| - | - | - |
| Multiplier | Pays a multiple of the employee's hourly or daily rate. Choose a preset (1×, 1.5×, 2×, 3×) or enter a custom value. | Weekday overtime at 1.5× per hour. |
| Flat | Pays a fixed amount for each overtime hour or day. | Holiday overtime at a flat ₹200 per hour. |

You can also:

* Apply the rate **per hour** or **per day**.
* Add an optional daily allowance on top of the formula.
* Edit a formula card's name and description after you create it.

#### How the Hourly Rate Is Derived

When you configure a **Multiplier** formula card, select the [salary component](https://razorpay.com/docs/payroll/compensation.md) to use for the calculation. Set your organisation's base days and working hours per day under **Settings** → **Time & Attendance** → **Pay Rules**.

* **Per-day rate** = monthly amount for the selected salary component ÷ base days.
* **Per-hour rate** = per-day rate ÷ working hours per day.

Payroll applies the multiplier to the per-hour or per-day rate, depending on the unit you select. A **Flat** formula pays the fixed amount you set for each overtime hour or day.

> [!WARNING]
>
> **Watch Out!**
>
> * The **rate and rate type cannot be changed** after you create a formula card. Only the name and description remain editable.
> * **Disabling a formula card is permanent.** You cannot re-enable a disabled card.

To change the rate on a formula card, use this workaround:

1. **Disable the old card.** Go to the formula card, open the gear menu and select **Disable**. The card can no longer be applied to new overtime entries.
2. **Create a new card** with the correct rate and rate type.
3. **Re-map the affected employees** to the new card the next time you add their overtime hours.

Overtime already computed in a locked payroll run is not affected — only overtime you add after re-mapping uses the new card.

### Add Overtime Hours

Each month, add overtime hours before you run payroll. You can do this for one employee at a time or in bulk.

> [tab] For a single employee
>
> 1. Go to **Pay Employees** → **Edit Salary** → **Overtime**.
> 2. Select the formula card that applies.
> 3. Enter the number of overtime hours.
>
> Payroll computes the overtime amount from the formula card and the hours you enter.

> [tab] In bulk
>
> 1. Go to **Pay Employees** → **Edit Salary** → **Overtime**.
> 2. Download the pre-filled Excel template for the payroll month.
> 3. Starting at row 4, select the overtime formula type and unit for each entry, then enter the overtime in the date columns. Add rows for employees with multiple overtime entries and delete rows for employees with no overtime.
> 4. Save and upload the file in `.xlsx` format.
>
> Payroll computes the overtime amount for every employee in the upload.
>
> Use the following columns in the downloaded template.
>
> | Column | Header | Data type | What to enter |
> | - | - | - | - |
> | A | Employee ID | Text | Use the pre-filled Payroll ID. |
> | B | Email ID of Employee | Text | Use the pre-filled email address. |
> | C | Name of Employee | Text | Use the pre-filled name. |
> | D | overtime formula type | Dropdown | Select the formula to apply. |
> | E | unit | Dropdown | Select `hours` or `days`. |
> | F onwards | Payroll month dates (`m/d/yyyy`) | Number | Enter the number of overtime hours or days for each date, according to the selected unit. |
>
> > [!NOTE]
> >
> > Keep the columns as downloaded. For day-wise reporting, enter overtime on the dates it was worked. To enter a monthly total, put it in the first date column and leave the other date columns blank.

## UbiAttendance-integrated Overtime

To sync approved overtime hours, complete the [UbiAttendance integration](https://razorpay.com/docs/payroll/integrations/ubitech.md) and configure your overtime policy in Payroll 2.0. If your organisation uses UbiAttendance only for attendance and loss of pay (LoP), use [manual overtime](#manual-overtime) to enter hours for Payroll to calculate.

UbiAttendance classifies overtime into four fixed types. You set one formula (Multiplier or Flat) for each type, and that formula applies to all employees in your organisation.

| Overtime type | Applies to |
| - | - |
| Weekday overtime | Extra hours worked on a regular working day. |
| Weekend overtime | Hours worked on a weekly off. |
| Holiday overtime | Hours worked on a declared holiday. |
| Night overtime | Hours worked during night shifts. |

### Configure the UbiAttendance Overtime Policy

1. Go to **Settings** → **Time & Attendance** → **Pay Rules** → **Overtime Policy**.
2. For each of the four overtime types, set a formula:
   * Choose **Multiplier** (for example, 2× the hourly rate) or **Flat** (a fixed amount).
3. Save the policy.

When UbiAttendance syncs approved overtime hours, Payroll calculates the pay using the formula you set for each overtime type.

> [!WARNING]
>
> **Watch Out!**
>
> With the UbiAttendance method:
>
> * One overtime policy applies to the entire organisation. You set one formula per overtime type, and it applies to all employees.
> * The four overtime types are fixed and come from UbiAttendance's classification. You cannot add a new type or rename the existing ones.

> [!NOTE]
>
> **Need different rates for different employee categories?**
>
> With the UbiAttendance method, each overtime type has a single formula that applies to every employee. If different employee categories need different overtime rates for the **same** overtime type — for example, field staff and office staff on different weekday-overtime rates — use the [manual method](#manual-overtime) instead, where you apply a different formula card per employee.

## Override an Employee's Overtime Pay

For either method, go to **Edit Salary** and override the calculated overtime amount for the employee before you lock payroll. Payroll keeps the recorded hours and continues to apply the configured formulas to other employees.

## Worked Example

A manufacturing company pays overtime to an employee, Imran, who worked 15 overtime hours in a month, split across weekdays, a weekly off and a public holiday.

The company uses Imran's monthly Basic salary of ₹20,000 for its Multiplier formula cards and has configured 25 base days and 8 working hours per day. His daily rate is ₹20,000 ÷ 25 = ₹800, and his hourly rate is ₹800 ÷ 8 = ₹100. The company uses three formula cards.

| Formula card | Rate type | Rate | Applied per |
| - | - | - | - |
| Weekday OT | Multiplier | 1.5× | Hour |
| Weekend OT | Multiplier | 2× | Hour |
| Holiday OT | Flat | ₹300 | Hour |

Imran's overtime for the month:

| Overtime worked | Hours | Formula card | Calculation | Overtime pay |
| - | - | - | - | - |
| Weekday | 8 | Weekday OT (1.5×) | 8 × ₹100 × 1.5 | ₹1,200 |
| Weekly off | 5 | Weekend OT (2×) | 5 × ₹100 × 2 | ₹1,000 |
| Public holiday | 2 | Holiday OT (flat ₹300) | 2 × ₹300 | ₹600 |
| **Total** | **15** | | | **₹2,800** |

When payroll is processed, ₹2,800 is added to Imran's salary and his payslip shows one line per formula card used that month:

| Earnings | Amount |
| - | - |
| Basic, allowances and other earnings | *(as per salary structure)* |
| Overtime — Weekday OT | ₹1,200 |
| Overtime — Weekend OT | ₹1,000 |
| Overtime — Holiday OT | ₹600 |

The day-wise overtime register for the month lists each of these entries by date, formula, hours and amount for your statutory records.

## Overtime on the Payslip

Once payroll is processed, the overtime amount is included automatically and appears on the employee's payslip. The payslip shows one overtime line for each formula (manual method) or each overtime type (UbiAttendance method) used in that month.

## Download the Overtime Register

RazorpayX Payroll generates your overtime records so you do not have to maintain them manually.

* **Day-wise overtime report:** A CSV with each employee's name, date, formula, overtime hours and computed amount. Use this as your overtime register for statutory record-keeping under the Shops and Establishment Act.
* **Monthly overtime report:** A CSV summarising the total overtime per employee for the month.

## Overtime Approvals

RazorpayX Payroll calculates and pays overtime — it does not manage overtime approvals. How approval works depends on your method:

* **UbiAttendance-integrated method:** Approvals happen on the UbiAttendance side. Payroll only receives hours that UbiAttendance has already approved, and computes pay on those hours.
* **Manual method:** There is no approval step inside Payroll. Whatever hours an admin enters — per employee or by bulk upload — are taken as final and used to compute pay. Approve overtime in your own process before you enter the hours.

## Things to Know

* Overtime pay is calculated for payroll employees.
* Overtime hours are added by an admin or synced from your attendance system. Employees cannot raise overtime requests from the Payroll portal.

## Related Information

* [Attendance Setup](https://razorpay.com/docs/payroll/attendance.md)
* [Integrate with UbiAttendance](https://razorpay.com/docs/payroll/integrations/ubitech.md)
* [Edit Salary](https://razorpay.com/docs/payroll/edit-salary)
* [Run Payroll](https://razorpay.com/docs/payroll/run-payroll.md)
