# EPOS Admin — Delivery & Driver Assignment Manual

For restaurant managers and staff who assign delivery orders to drivers or riders using the EPOS admin panel.

---

## Overview

When a delivery order comes in and the kitchen marks it ready, you need to assign it to a driver so it gets delivered. You can do this from two places in the EPOS admin:

- **Orders screen** — your main order management view
- **Driver screen** — a dedicated view just for managing deliveries

Both work the same way. This guide covers both.

---

## Step 1 — A Delivery Order Arrives

When a customer places a delivery order online or through the app, it appears in your orders list with:

- Order status: **Cooking** (kitchen is preparing it)
- Delivery type: **Delivery**
- Driver: **Not assigned**

Once the kitchen is done, the status changes to **Complete** — this is when you assign a driver.

---

## Step 2 — Open the Driver Assignment Screen

### Option A: From the Orders screen

1. Go to **EPOS Admin → Orders**
2. Find the order with status **Complete** and delivery type **Delivery**
3. Change the order status to **Send** using the status buttons/radio on the order card
4. A list of available drivers/riders appears below the order

### Option B: From the Driver screen

1. Go to **EPOS Admin → Orders → Driver Screen**
2. You'll see all pending delivery orders in one view
3. Each order has a **Get Drivers** button or auto-loads available drivers

---

## Step 3 — Assign a Driver

Once the driver list loads, you'll see **green buttons**, one for each available driver or rider:

```
┌─────────────┐  ┌─────────────┐  ┌─────────────┐
│  John (07700│  │  Sarah (077 │  │  Ali (07811 │
│   123456)   │  │   999888)   │  │   222333)   │
└─────────────┘  └─────────────┘  └─────────────┘
```

**Tap the driver's name** to assign them to the order.

- The order is immediately updated with the driver's name
- The driver's status changes to **Assigned**
- If the driver uses the **Rider App**, the order will appear on their phone

> **Riders vs Drivers:** If your restaurant has riders registered in the Rider App, they appear first. If no riders are registered, the system shows drivers from the legacy drivers list instead.

---

## Step 4 — Driver Collects and Delivers

Once assigned, the driver:
1. Collects the order from the kitchen
2. Delivers it to the customer
3. If using the Rider App — marks it as delivered from their phone
4. If using the legacy driver system — you may need to mark it complete manually

---

## Monitoring Deliveries

### What the statuses mean

| Status | Meaning |
|---|---|
| Not assigned | Order is ready but no driver yet |
| Assigned | A driver has been given this order |
| Complete | Driver has marked it as delivered |

### Driver screen auto-refresh

The driver screen refreshes automatically. You can also reload the page manually to see the latest status.

---

## Adding or Removing Drivers

### Adding a new rider (Rider App)

Riders register themselves through the Rider App using the **Register** option, or you can register them manually. Once registered, they appear in your driver list automatically.

To add a rider manually, contact your system administrator with:
- Full name
- Phone number
- Email address
- Their city

### Adding a legacy driver (no app)

1. Go to **EPOS Admin → Drivers** (or **Client Drivers**)
2. Click **Add Driver**
3. Enter their name, mobile number, and email
4. Save — they'll appear in the driver list immediately

### Removing a driver

Go to **EPOS Admin → Drivers**, find the driver, and click **Delete**.

---

## Troubleshooting

### No drivers appear when I change the status to Send

- Check that you have drivers or riders set up for this restaurant
- Go to **EPOS Admin → Drivers** to verify drivers are listed
- If using the Rider App, confirm riders have registered with your restaurant's ID
- Try refreshing the page

### The driver was assigned but they say they can't see the order on their app

- Confirm the driver is logged in to the Rider App
- Ask them to pull down to refresh their deliveries list
- Check that the order's delivery source shows **Driver Screen** (meaning it was assigned from EPOS)
- If the issue persists, unassign and reassign the driver

### An order is stuck on "Assigned" but was already delivered

The driver may not have marked it complete on the app. You can update it manually:
1. Open the order
2. Change `driver_status` to **Complete** via the order edit view
3. Or contact your system administrator to update it in the database

### I assigned the wrong driver

Reassign by clicking the correct driver button again. The system will update the assignment to the new driver.

---

## Tips for Busy Periods

- Keep the **Driver Screen** open on a separate screen or tablet — it gives you a cleaner view of just delivery orders
- Assign drivers as soon as an order reaches **Complete** status to minimise wait time
- If a driver calls in sick, re-assign their orders immediately from the driver screen
- For cash orders, remind drivers to enter the collected amount when they mark the delivery complete on their app — this is required

---

## Quick Reference

| Task | Where to do it |
|---|---|
| Assign a driver to an order | Orders screen → change status to Send → click driver button |
| View all pending deliveries | Driver screen |
| Add a legacy driver | EPOS Admin → Drivers → Add Driver |
| Register a rider (app user) | Rider registers via the Rider App |
| Check if delivery was completed | Orders screen → look for driver_status = Complete |

---

*For technical issues or account management, contact your system administrator.*
