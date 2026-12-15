---
id: gst-reports
title: GST Reports (GSTR-1, Purchases & ITC)
sidebar_label: GST Reports
sidebar_position: 4
---

# GST Reports

Open the **Business Console** → **Reports**. The GST tabs are working papers for you and your CA. **Quiczy does not file returns and does not make payments.** File on the GST portal.

Pick the period at the top: a month, a quarter, a financial year or custom dates. Pick **one location** before exporting a GSTN file, because a return is filed per GSTIN.

---

## 📄 GSTR-1 (sales)

Tabs inside the report: **B2B**, **B2CL** (large inter-state consumer bills), **B2CS** (small consumer bills), **Credit / debit notes**, **HSN summary** and **Documents** (invoice number ranges).

- A bill is **B2B** when the customer has a GSTIN on it.
- Filters: buyer type (B2B / B2C), tax rate, and search by GSTIN, name or invoice number.
- **Export CSV** saves the table you are looking at. **GSTN JSON** saves a draft for the GSTN offline tool (one location at a time).
- Older bills made before per-line GST was recorded cannot be placed in these tables. A note lists them with a **Download list (CSV)** so you can file them from your records.
- Refunds appear as credit notes linked to the original invoice.

Only **Owner** and **Manager** roles can export.

## 🛒 Purchases & ITC (input credit)

Credit can be claimed on the supplier's invoice, so a received purchase order counts only when it has the **supplier invoice number, invoice date and supplier GSTIN**. Fill these when you receive goods (see [Purchase Orders](../products/purchase-orders)).

- Shows output tax, eligible input credit and the net payable, with a list of purchases still **to fix before claiming**.
- A purchase can be marked **not eligible** with a reason (for example credit blocked by law for some goods). The tool does not decide eligibility for you.
- **Reverse-charge** purchases show their own tax. You pay that tax yourself; it is not inside the payable figure.
- **Match with GSTR-2B**: download the B2B sheet of your GSTR-2B from the portal as CSV and drop it in. It is read in your browser and not uploaded. It lists tax differences, purchases in your books but not in 2B, and the other way round.
- For a **composition** location the tab shows **No input credit for composition stores**.

## 🔒 Period lock

Each month has a **Mark as filed** bar (Owner only). See [GST Setup](../settings/gst-setup).

---

## 📌 Limits to know

- Cess, e-invoice (IRN and QR) and direct upload to the GST portal are not included.
- Bills must carry a registered location GSTIN to appear as tax invoices.
- Always compare the first month with your CA's own workings before you rely on it.
