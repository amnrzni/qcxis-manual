# HRMS

> **Audience:** End users / operators
> **Module:** HRMS · **Status:** Draft · **Last updated:** 2026-06-19

## Overview

HRMS is the QCXIS human-resources module — your home for everything about the people you work with and your own employment. Open the **Dashboard** for a company-wide snapshot, or **My Record** for your personal profile, pay, and statements.

## Before you start

- Sign in to QCXIS.
- Confirm HRMS is enabled for your account. If you don't see **HRMS** in the left navigation, contact your administrator.

## The HRMS navigation

The left navigation is your map to every HRMS area. You'll find:

- **Dashboard**
- **My Record**
- **Apply** — **Leave**, **Timeoff**, **Overtime**, **Claims**
- **Announcements**
- **Calendar**
- **Organization Chart**
- **Back to app** — Returns to the main QCXIS app.

## Dashboard

The Dashboard is where HRMS opens. It gives you a quick read on your whole company — headcount, who's in today, what's pending — plus shortcuts to the things you do most.

1. In the left navigation, open **HRMS** > **Dashboard**.
2. Look at the top. You'll see a time-of-day greeting with your name, your company top-left (for example, **QC Group Sdn. Bhd.**), and today's date top-right.

![HRMS Dashboard](../assets/screenshots/HRMS/hrms_dashboard.png)

### Cards

The cards across the top give you the company at a glance.

- **Total Employee** — Your total headcount (for example, **71**) with a per-department breakdown: **Logistic 12**, **Operation 10**, **Sales & Marketing 9**, **Research & Development 8**. More departments appear in the chart below the count (for example, **Franchise Development**).
- **Today's Attendance** — Two numbers tell you who's working and who's actually in. **Total working** shows how many people are expected today (for example, **71/71**, with "Nobody on leave today."), and **Total clocked in** shows how many have clocked in so far (for example, **1/71**). A breakdown rounds it out: **On time 1**, **Absent / half-day 0**, **Not yet in 70**.
- **Setup Completion** — Your organization-setup progress as a percentage (for example, **80%**) with a checklist: **HRMS module activated**, **At least 1 employee enrolled**, **Leave policies configured**, **First payroll run** (still unchecked here), and **Tracked attendance today**. This card is mainly for administrators; as an operator you can read it but typically don't act on it.

### APPROVAL

Below the cards is the **APPROVAL** row with a count badge — the number of items waiting for a decision (for example, **0** when nothing is pending). It has tabs to filter by request type: **Leave**, **Timeoff**, **Overtime**, **Claims**, **Payroll**. Select a tab to see just that type.

> **TODO (owner):** Can an operator act on (approve/reject) items in the **APPROVAL** list, or is it view-only for operators? Document the available actions.

### Panels

The lower panels keep you in the loop day to day.

- **Announcements** — Company announcements. Select **View all** to see the full list.
- **Team Calendar** — A week strip (for example, **15/06–21/06**) with today highlighted.
- **Quick actions** — Shortcut buttons. The first one toggles your clock: it reads **Clock out (in at 11:47 AM)** when you're already clocked in, and switches to **Clock in** when you're out. The rest are **Request leave**, **Submit claim**, and **My payslips**.
- **Who's Off** — Who is away today.
- **Birthdays** — Upcoming birthdays.
- **Recent Activity** — A list of recent requests with a type tag (Leave/Claim) and a status, such as **approved** or **reimbursed**.

> **TODO (owner):** Confirm what each **Quick actions** button opens (which page or dialog) after you click it.

## My Record

My Record is your personal profile in QCXIS — your contact details, employment info, payslips, and yearly statements in one place.

Open **My Record** from the left navigation to view it. Everything here is read-only, so if something looks wrong, contact HR and they'll update it for you.

1. In the left navigation, open **HRMS** > **My Record**.
2. The page opens with the subtitle "Your employee profile. Contact HR to update."

![HRMS My Record](../assets/screenshots/HRMS/hrms_myrecord.png)

You'll find these sections:

- **Profile** — Your personal details. See [Field reference](#field-reference).
- **Employment** — Your role and employment details. See [Field reference](#field-reference).
- **Statutory & Bank** — **EPF No**, **SOCSO No**, **Income Tax No**, **Bank**, **Bank Account**. Blank fields show a dash (—).
- **My Payslips** — A table with columns **Date**, **Base**, **Gross**, **Net Pay**.
- **My Performance Reviews** — Published reviews. Shows "No published reviews." when none exist.
- **My Yearly Statements (EA)** — Your EA statements. Shows "No yearly statements yet." when none exist.

## Apply for Leave

Leave is your day-length time away from work — annual leave, medical leave, and the rest. Navigate via **HRMS** > **Apply** > **Leave** to send a request on the **Apply Leave** form, check what you have left for the year, and track decisions on requests you've already made. Leave is counted in days; for short, partial-day absences measured in minutes, use [Apply for Timeoff](#apply-for-timeoff) instead.

### Submit a Leave request

1. In the left navigation, open **HRMS** > **Apply** > **Leave**. The page opens with the title **My Leave Application** and the subtitle "Request time off and track your decisions."
2. On the right, find the **Apply Leave** form. **Applicant** is pre-filled with your name and can't be edited.
3. Choose a **Leave Type** from the dropdown (for example, **Annual Leave**).
4. Set the **Start** date.
5. Use the **Full / Morning / Evening** toggle below it to request a full day or a half-day (morning or evening).
6. Set the **End** date.
7. Use its **Full / Morning / Evening** toggle the same way.
8. Check **TOTAL DAY(S)** — it adds up your request automatically once both dates are set. Until then it reads **0 days** with a "— → —" date range.
9. Type your **Leave Reason** in the box ("Please specify your reason").
10. Click **Apply Now**.

![HRMS Apply Leave](../assets/screenshots/HRMS/hrms_apply_leave.png)

> **TODO (owner):** What happens after **Apply Now** — where does the request go for approval, and how is the applicant notified of the decision?

### Leave Balance card

On the left, the **Leave Balance** card (shown above) shows "Your entitlement vs days taken for 2026." Each leave type appears as its own tile, and tiles come in two kinds:

- **Capped** tiles show your days used out of your entitlement, plus how many remain — for example, **Annual Leave 0/8 days** with **8 remaining**, **Medical Leave 0/14 days** with **14 remaining**, or **Emergency Leave 0/5 days** with **5 remaining**. Hospitalization Leave (0/60) and several Compassionate and Special leaves (such as **Compassionate Leave - Death of Family Member 0/3** and **Special Leave - Marriage Leave 0/3**) are capped too.
- **Unlimited** tiles have no fixed limit and show **0 day(s) / unlimited** instead — for example, **Sick (Spouse, Child, Parent)**, **Compassionate Leave - Paternity Leave**, **Unpaid Leave**, **Carry Forward Leave**, **Leave In Lieu**, and **Exam Leave**.

Compassionate and Special leaves are a mix: some are capped and some are unlimited, so check each tile.

### Recent Leave Application table

Below the balance, the **Recent Leave Application** table tracks requests you've made, with a total count above it (for example, "2 total"). Columns are:

- **STATUS** — the request's state (for example, **approved**).
- **KIND** — the leave type (for example, **Annual**).
- **PERIOD** — the date range (for example, **2026-06-29 → 2026-06-30**).
- **REASON** — the reason you entered.
- **ACTIONS** — icon buttons to view (eye) and print the request.

## Apply for Timeoff

Timeoff is for short, partial-day absences — a couple of hours for a personal errand or appointment. Unlike leave, which is counted in days, Timeoff is measured in minutes. Navigate via **HRMS** > **Apply** > **Timeoff** to send a request on the **Apply Timeoff** form, see your Timeoff totals, and track recent requests.

### Submit a Timeoff request

1. In the left navigation, open **HRMS** > **Apply** > **Timeoff**. The page opens with the title **My Timeoff Application** and the subtitle "Short partial-day off (minutes-granularity)."
2. On the right, find the **Apply Timeoff** form. **Applicant** is pre-filled with your name and can't be edited.
3. Set the **Timeoff Date**.
4. Set the **Start Time** and **End Time** with the time pickers.
5. Check **DURATION** — it works out the length automatically once both times are set. Until then it reads **0 minutes**.
6. Type your **Timeoff Reason** in the box ("Please specify your reason").
7. Click **Apply Now**.

![HRMS Apply Timeoff](../assets/screenshots/HRMS/hrms_apply_timeoff.png)

> **TODO (owner):** What happens after **Apply Now** — where does the Timeoff request go for approval, and how is the applicant notified?

### Timeoff taken card

On the left, the **Timeoff taken** card (shown above) shows "Your records · all-time + this month (2026-06)" with three stats:

- **TOTAL APPLIED (ALL)** — how many Timeoff requests you've made in total (for example, **1**).
- **TOTAL HOURS (ALL)** — your all-time Timeoff total (for example, **0 minutes**).
- **TOTAL TAKEN (MONTH)** — your Timeoff this month (for example, **0 minutes**).

### Recent Application table

Below the stats, the **Recent Application** table tracks your Timeoff requests, with a total count above it (for example, "1 total"). Columns are:

- **STATUS** — the request's state (for example, **pending**).
- **DATE** — the Timeoff date (for example, **2026-06-22**).
- **TIME** — the time range with the worked-out duration (for example, **08:00 AM → 10:30 AM (2 hours 30 minutes)**).
- **REASON** — the reason you entered.
- **ACTIONS** — icon buttons to view (eye) and print. A **pending** request also shows a **Cancel** action, so you can withdraw it before it's decided.

## Apply for Overtime

Overtime is the extra hours you put in beyond your normal schedule, submitted so HR can approve and pay them. Navigate via **HRMS** > **Apply** > **Overtime** to send a request on the **Apply Overtime Claim** form, see your Overtime totals for the month, and track recent requests.

### Submit an Overtime request

1. In the left navigation, open **HRMS** > **Apply** > **Overtime**. The page opens with the title **Overtime Claim Application** and the subtitle "Submit overtime hours for approval."
2. On the right, find the **Apply Overtime Claim** form. **Applicant** is pre-filled with your name and can't be edited.
3. Set the **Overtime Date**.
4. Set the **Start Time** and **End Time** with the time pickers.
5. Check **DURATION** — it works out the length automatically once both times are set. Until then it reads **0 minutes**.
6. Type your **Overtime Reason** in the box ("Please specify your reason").
7. Click **Apply Now**.

![HRMS Apply Overtime](../assets/screenshots/HRMS/hrms_apply_overtime.png)

> **TODO (owner):** What happens after **Apply Now** — where does the Overtime request go for approval, and how is the applicant notified?

### Overtime taken card

On the left, the **Overtime taken** card (shown above) shows "This month (2026-06) — approved only," so it counts only Overtime that's already been approved. It has three stats:

- **DAYS TAKEN** — how many days of Overtime you've taken this month (for example, **0 days**).
- **HOURS TAKEN** — your Overtime hours this month (for example, **0.00 hrs**).
- **TOTAL AMOUNT** — the amount for that Overtime. It shows a dash (**—**) when there's none, with the note "Per-employee rate lands in F-HRMS-11" beneath it.

> **TODO (owner):** What is "F-HRMS-11" (referenced under **TOTAL AMOUNT**), and what does it mean for how the Overtime amount is calculated? Should this internal-looking reference be operator-facing at all?

### Recent Application table

Below the stats, the **Recent Application** table tracks your Overtime requests, with a total count above it (for example, "1 total"). A filter row sits above the table:

- **All statuses** — a status dropdown, set to **All statuses** by default. Change it to show only requests in a given state.
- **Search date / reason** — a box to filter the table by date or reason text.

Columns are:

- **STATUS** — the request's state (for example, **pending**).
- **DATE** — the Overtime date (for example, **2026-06-13**).
- **HOURS** — the hours claimed (for example, **2h**).
- **REASON** — the reason you entered (for example, "Server rack installation").
- **ACTIONS** — icon buttons to view (eye) and print.

## Apply for Claims

A claim is a work expense you've paid for and want reimbursed — transport, a meal, parking. Navigate via **HRMS** > **Apply** > **Claims** to send a claim on the **Apply Expenses Claim** form, see your claim totals for the month, and track recent claims. Amounts are in Malaysian ringgit (MYR); admins approve a claim and then mark it paid.

### Submit a claim

1. In the left navigation, open **HRMS** > **Apply** > **Claims**. The page opens with the title **My Expenses Application** and the subtitle "Submit reimbursements; admins approve and mark paid."
2. On the right, find the **Apply Expenses Claim** form. **Applicant** is pre-filled with your name and can't be edited.
3. Set the **Transaction Date** — the date you incurred the expense.
4. Choose a **Claim Type** from the dropdown. The seven options are **Flight Tix**, **Transport** (the default), **Parking**, **Meal**, **Hotel**, **Train Ticket**, and **Others/Misc** (the last one).

   ![HRMS Claim Type dropdown](../assets/screenshots/HRMS/hrms_apply_claim_type.png)
5. Enter the **Amount (MYR)** (for example, **0.00**).
6. Type your **Expenses Reason** in the box ("Please specify your reason").
7. Optionally add a **Supporting Document**: click **Choose File** to attach a receipt. It reads "No file chosen" until you pick one, and the helper text notes "Maximum upload file size is 5 MB."
8. Click **Apply Now**.

![HRMS Apply Claim](../assets/screenshots/HRMS/hrms_apply_claim.png)

> **TODO (owner):** What happens after **Apply Now** — where does the claim go for approval, and how is the applicant notified of approval and payment?

> **TODO (owner):** Which file formats does **Supporting Document** accept (PDF, JPG, PNG, etc.)?

### Expenses claim taken card

On the left, the **Expenses claim taken** card (shown above) shows "This month (2026-06) — your records." All three stats are in MYR:

- **PENDING** — the total awaiting approval (for example, **0.00 MYR**).
- **APPROVED** — the total approved (for example, **653.82 MYR**).
- **REIMBURSED** — the total already paid back to you (for example, **653.82 MYR**).

### Recent Application table

Below the stats, the **Recent Application** table tracks your claims, with a total count above it (for example, "2 total"). Columns are:

- **STATUS** — the claim's state (for example, **reimbursed**).
- **TYPE** — the claim type (for example, **other** or **equipment**).
- **AMOUNT** — the amount in MYR (for example, **600.00 MYR**).
- **DATE** — the transaction date (for example, **2026-06-08**).
- **DESCRIPTION** — the reason you entered. The two rows shown are "QCXIS Time Installation" (**600.00 MYR**) and "Whiteboard marker office" (**53.82 MYR**), which together make up the **653.82 MYR** in the APPROVED and REIMBURSED stats.
- **ACTIONS** — icon buttons to view (eye) and print.

> **TODO (owner):** The Recent Application TYPE column shows values (e.g. "other", "equipment") that aren't Claim Type options. How does the stored TYPE relate to the Claim Type chosen at submission?

## Field reference

The Profile and Employment fields shown on **My Record**. The record is read-only — contact HR to change any value.

| Field | What it shows |
|-------|---------------|
| **Full Name** | Your legal name. |
| **Employee No** | Your employee identifier. |
| **Email** | Your work email. |
| **Phone** | Your contact number. |
| **NRIC** | Your national identity card number. |
| **Date of Birth** | Your date of birth. |
| **Gender** | Your gender. |
| **Marital Status** | Your marital status. |
| **Nationality** | Your nationality (for example, Citizen). |
| **Address** | Your residential address. |
| **Department** | The department you belong to. |
| **Designation** | Your job title. |
| **Employee Type** | Your employment type (for example, Permanent). |
| **Date Joined** | The date you joined the company. |
| **Role** | Your system role (for example, employee). |
| **Status** | Your employment status (for example, active). |
