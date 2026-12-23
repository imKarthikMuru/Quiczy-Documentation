---
id: takeaway-token-printing
title: Takeaway Token Printing (Turn On or Off)
sidebar_label: Takeaway Token Printing
sidebar_position: 3
---

# Takeaway Token Printing

When a takeaway order goes to the kitchen, Quiczy POS can print a **token slip** for the customer, with a number such as `T-058`. The slip is most useful when the shop has an **Order Display (ODS)** that shows which tokens are ready.

If your shop has no Order Display and does not call customers by token, you can stop the slip and save paper. Bills and kitchen tickets keep printing.

To print or share these steps, use the [PDF version](../../static/guides/takeaway-token-printing-guide.pdf) (8 pages).

:::info Set on each terminal
This setting is saved **on the device**, not for the whole store. Change it on every terminal that takes takeaway orders. It is **on** by default.
:::

---

## 🔕 Turn off the token slip

1. Open **Settings** → **Printer Settings** (the page is titled **Printers & Hardwares**).
2. Scroll to **Receipt Configuration**.
3. Turn off **Auto-print takeaway token**, just above **Takeaway token style**. It is saved at once.

**On (default): the slip prints by itself**

![Auto-print takeaway token turned on](/screenshots/printers/takeaway-token-toggle-on.png)

**Off: the slip does not print by itself**

![Auto-print takeaway token turned off](/screenshots/printers/takeaway-token-toggle-off.png)

---

## 📋 What changes when it is off

| Item | With the setting off |
|---|---|
| **Customer token slip** | Does not print by itself |
| **Token number** | Still given to every takeaway order |
| **Take-away Console and Order Display** | Work as before |
| **Kitchen ticket (KOT)** | Prints as before, with the token number |
| **Customer bill** | Prints as before |
| **Printing a slip by hand** | Still available |

:::caution The bill does not show the token number
With the slip off, the customer has no token number on paper. Call customers by **order number** or **name** instead.
:::

---

## 🧾 How it works with Auto-Print Receipt

The token slip also needs **Auto-Print Receipt**, on the same page.

![Auto-Print Receipt setting](/screenshots/printers/auto-print-receipt.png)

| Auto-Print Receipt | Auto-print takeaway token | Token slip | Bill after payment |
|---|---|---|---|
| On | On | Prints | Prints |
| On | **Off** | **Does not print by itself** | Prints |
| Off | On or off | Does not print by itself | Does not print by itself |

To stop only the token slip, leave **Auto-Print Receipt** on.

---

## 🖨️ Print one slip by hand

Open the **Take-away Console** and tap the **printer icon** on the order's card. This works whether the setting is on or off.

![Printer icon on the Take-away Console cards](/screenshots/printers/takeaway-console-print-token.png)

---

## 🛠️ Troubleshooting

| Problem | What to check |
|---|---|
| The slip still prints on one counter | The setting is per device. Turn it off on that terminal too. |
| The slip does not print, but the setting is on | Check that **Auto-Print Receipt** is on and the default receipt printer is connected. |
| A second slip prints for the same order | With the setting on, adding items and sending them to the kitchen prints the slip again with the same token number. |
| The setting is missing | Update the app to a version that includes it. |

---

## ✅ Check it after changing

1. Turn the setting off and send one takeaway order to the kitchen.
2. No token slip should print. If your kitchen printer is set up, the kitchen ticket should.
3. Open the **Take-away Console** and check that the order has a token number.
4. Take payment and check that the bill prints.

See also [Receipt Printing](receipt-printing) and [Takeaway Workflow](../billing/takeaway).
