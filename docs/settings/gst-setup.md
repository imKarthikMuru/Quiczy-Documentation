---
id: gst-setup
title: GST Setup (Regular, Composition, Unregistered)
sidebar_label: GST Setup
sidebar_position: 3
---

# GST Setup

Quiczy POS can bill as a regular GST seller, as a composition dealer, or as an unregistered business. This is set **per location**, so a business with one composition shop and one regular shop works without changes elsewhere.

:::caution Not tax advice
Rates, limits and due dates change by notification. Quiczy never fills in a tax rate for you. Confirm every setting below with your chartered accountant (CA) before you go live.
:::

---

## 🏬 Location tax details

In the **Business Console** open **Locations** → **Edit** on the location.

| Field | What to enter |
|---|---|
| **GSTIN** | The 15-character GSTIN of this location. A wrong pattern or check digit is rejected. |
| **GST state** | Taken from the first two digits of the GSTIN. Used to decide CGST + SGST (same state) or IGST (another state). |
| **Registration** | **Regular (collects GST)**, **Composition (Bill of Supply)** or **Not registered**. |

What each registration type does at the counter:

| Registration | Bill title | Tax on the bill |
|---|---|---|
| Regular, with a valid GSTIN | **Tax Invoice** | CGST + SGST, or IGST for another state's buyer |
| Composition | **Bill of Supply**, with the line "Composition taxable person, not eligible to collect tax on supplies" | **None**, whatever tax group a product carries |
| Not registered | Order receipt | None |

A composition location **cannot sell to a buyer in another state**. The bill is refused with a clear message; sales to walk-in customers and to same-state customers are not affected.

---

## 🧾 Composition settings (composition locations only)

When **Registration** is **Composition** and a GSTIN is set, three more fields appear:

- **Composition category**: Trader, Manufacturer, Restaurant or Other service.
- **Composition rate (%)**: the percent of turnover payable. **It starts blank.** Your CA gives you the rate; until it is entered, the CMP-08 report says "set the rate" instead of guessing.
- **CMP-08 due day**: day of the month the quarterly statement is due. Leave blank for the 18th. Valid 1 to 28.

---

## 👤 Buyer GSTIN on a bill (B2B)

On the terminal, when a customer is attached to the bill, their **GSTIN** (leave blank for a consumer) is stored on the bill. A bill to a customer with a valid GSTIN becomes **B2B**; the buyer's state sets the place of supply and switches the tax to IGST when it differs from your state.

## 🏷️ HSN / SAC on products

In **Inventory** → product form, fill **HSN / SAC code** (4, 6 or 8 digits). It is recorded per line on every bill and feeds the HSN summary in the GSTR-1 report. Ask your CA how many digits your turnover needs.

## 🔒 Locking a filed month

After you file, open the report and press **Mark as filed** for that month. The figures are saved. If a bill changes later (an offline terminal can still sync an old bill), the report shows **Filed, but figures changed** with the before and after. Only the **Owner** can lock or reopen a month; reopening needs a reason.

---

## ✅ Before the first real bill

Give your CA the [CA Review Sheet](ca-review-sheet) to sign off the points below.

1. CA confirms the registration type and, for composition, the category and rate.
2. Print one test bill on the real printer and check the title.
3. Check one product's tax group and HSN/SAC.
