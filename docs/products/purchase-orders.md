---
id: purchase-orders
title: Purchase Orders & Supplier Procurement
sidebar_label: Purchase Orders
sidebar_position: 6
---

# Purchase Orders & Supplier Procurement

Quiczy POS simplifies vendor procurement by enabling managers to create, track, and receive **Purchase Orders (PO)** directly on the terminal.

---

## 📝 Creating a Purchase Order

1. Navigate to **Inventory** → **Purchase Orders** and tap **+ Create PO**.
2. **Vendor Information**: Select an existing supplier profile or type vendor details.
3. **Add Items**: Select products and specify ordered unit quantities and agreed purchase unit cost.
4. Tap **Submit PO** to generate the digital PO document.

---

## 📥 Receiving Shipments & Goods Inward

When the physical shipment arrives at the store:
1. Open the pending Purchase Order.
2. Tap **Receive Goods**.
3. Enter the actual delivered quantities (partial shipments supported).
4. Tap **Confirm Receipt**:
   - The app automatically updates on-hand stock quantities.
   - Updates the weighted-average cost price of the products.
   - Archives the completed purchase order.

---

## 🧾 GST details on a purchase (for input credit)

When you receive goods, also record the supplier's invoice so the purchase can be claimed in the **Purchases & ITC** report:

- **Supplier GSTIN**: 15 characters, checked as you type.
- **Supplier invoice number** and **invoice date**.
- **HSN Code** per item.
- **GSTIN (for input credit)**, an **eligible / not eligible** flag with a reason, and a **reverse charge** flag when the supplier did not charge tax.

The tax type (CGST + SGST or IGST) follows your location's state and the supplier's state. A composition location cannot claim input credit. See [GST Reports](../reports/gst-reports).

