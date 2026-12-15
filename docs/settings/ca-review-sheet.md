---
id: ca-review-sheet
title: CA Review Sheet (GST module)
sidebar_label: CA Review Sheet
sidebar_position: 3.5
---

# CA Review Sheet: GST module

For the chartered accountant reviewing Quiczy POS before a pilot. Share this page, or give the CA the printable [PDF version](../../static/guides/ca-review-sheet.pdf) (4 pages, sign-off on the last page).

:::caution Working papers, not returns
Quiczy does not file returns, create challans or talk to the GST portal. Every rate, limit and date below is entered or confirmed by you. Nothing is hard-coded.
:::

---

## 1. What the system does

| Area | Behaviour | Where to check |
|---|---|---|
| Regular seller with a valid GSTIN | Tax Invoice. CGST + SGST, or IGST for another state. Buyer GSTIN, place of supply and B2B / B2CS / B2CL type stored on the bill. | Reports → GSTR-1 |
| Composition seller | Bill of Supply, no tax collected, line "Composition taxable person, not eligible to collect tax on supplies". No sale to a buyer in another state. | Receipt, bill screen |
| Unregistered seller | Order receipt, no tax invoice. | Receipt |
| GSTR-1 working paper | B2B, B2CL, B2CS, credit/debit notes, HSN summary, document series. Month, quarter, FY or custom range. | Reports → GSTR-1 |
| Purchases and ITC | Supplier invoice no and date, supplier GSTIN, eligible flag with reason, reverse-charge flag. Not shown for composition stores. | Reports → Purchases & ITC |
| CMP-08 working paper | Per quarter and location: net turnover (Bills of Supply less refunds, tips left out), tax at the entered rate split central/state, reverse-charge purchases, nil statement, due date. | Reports → CMP-08 |
| Annual summary (GSTR-4 working paper) | Four quarters side by side, year turnover and tax, purchases from registered, unregistered and reverse-charge suppliers. | Reports → CMP-08 → Financial year |
| Period lock | A month can be marked filed; a later edit shows "figures changed" with before and after. | Lock bar under each report |

---

## 2. Points for the CA to confirm

Tick each one and note the decision.

| # | Point | Our default | CA decision |
|---|---|---|---|
| 1 | **Composition rate** per location. Blank until entered. Rates we are aware of: 1% trader or manufacturer, 5% restaurant, 6% other services. Confirm current rates and any state or turnover tier. | Blank | ☐ |
| 2 | **Turnover base for CMP-08**: bills less refunds in the quarter, tips left out. A refund is netted in the quarter it is made. Exempt or non-GST supplies are not separated. | As stated | ☐ |
| 3 | **Reverse-charge purchases** shown separately with tax, not added to composition tax. | As stated | ☐ |
| 4 | **CMP-08 due date**. Default 18th after the quarter, editable per location (1 to 28). | 18th | ☐ |
| 5 | **Annual return due date and table numbers.** Not stated by the tool because sources differ. | Not shown | ☐ |
| 6 | **Quarter boundaries** in Indian time (23:59 on 31 Dec is Q3, 00:00 on 1 Jan is Q4). | IST | ☐ |
| 7 | **Store changing type mid-quarter.** Tax invoices already issued are left out of CMP-08 with a warning; the CA splits the quarter. | Warning only | ☐ |
| 8 | **Rounding.** Tax rounded per line, invoice total rounded to the store's setting. | Per store | ☐ |
| 9 | **Blocked ITC** (for example food and beverages for a restaurant). The purchaser sets eligibility and a reason; the tool does not decide. | Manual flag | ☐ |
| 10 | **E-invoice (IRN, QR).** Not generated. Is any client above the threshold? | Not generated | ☐ |
| 11 | **HSN digits.** Entered per product, 4, 6 or 8 digits accepted. Required length for the client's turnover. | Not enforced beyond format | ☐ |

---

## 3. Figures to re-check by hand

Composition store, rate 1%, Q3 (1 October to 31 December, IST):

| Case | Expected |
|---|---|
| Bills at 00:00 on 1 Oct, 23:59 on 31 Dec, mid-Nov | Counted |
| Bills at 23:59 on 30 Sep and 00:00 on 1 Jan | Not counted |
| Sales 3,270 including a 30 tip, refund 100 | Turnover 3,170, tax 31.70 (15.85 central + 15.85 state) |
| Store with no rate | "Set the rate" warning, tax not worked out |
| Refund only, no sales | Turnover 0 with a warning |
| Tax-invoice bill inside a composition store | Left out, with a warning |
| Month marked filed, then a bill edited | "Figures changed" with before and after |

Annual view, FY 2026-27, one store at 1%: quarters 1,000, 2,000, 3,000 and nil give a year turnover of 6,000 and tax of 60. A reverse-charge purchase of 1,000 taxable with 180 tax and a registered-supplier purchase of 500 are listed separately.

A regular item at 18% GST bills 1,180 for a regular store. The same item bills 1,000 with tax 0 for a composition store, and the receipt reads Bill of Supply.

---

## 4. Known limits

- Working papers only. Filing, payment and challans stay on the GST portal.
- Cess, e-invoice and direct portal upload are not included.
- The terminal's CMP-08 reminder always counts from the 18th; the due-day setting applies to the web console only.
- One GSTIN per location. There is no group consolidation across state-wise registrations.
- Not yet tried: a GSTR-1 JSON uploaded to the GSTN sandbox, and a Bill of Supply printed on each printer model.

---

## 5. Pilot checklist

- ☐ CA has completed section 2.
- ☐ Each composition location has its category and rate entered by the CA.
- ☐ One real bill printed per printer model (regular: Tax Invoice; composition: Bill of Supply and declaration).
- ☐ One month marked filed, then an edit tried, to see the warning.
- ☐ A test month's GSTR-1 JSON uploaded to the GSTN sandbox by the CA.
- ☐ Pilot users told the reports are working papers.

## 6. Sign-off

| | |
|---|---|
| Reviewed by (CA) | |
| Membership no. | |
| Business / locations reviewed | |
| Date | |
| Open points | |

See also: [GST Setup](gst-setup), [GST Reports](../reports/gst-reports), [Composition (CMP-08)](../reports/composition-cmp08-gstr4).
