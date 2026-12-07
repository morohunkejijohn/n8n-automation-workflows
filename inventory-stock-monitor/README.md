# 📦 Inventory Low-Stock Monitor, Alert & Auto-Restock System

An automated **n8n + Google Sheets + Gmail** inventory monitoring pipeline that tracks stock levels continuously, sends formatted HTML reorder alerts when products drop below their minimum threshold, prevents duplicate alerts, and automatically recalculates stock when restock deliveries are logged.

---

## 🔄 Two-Loop Automation Design

### 1. Low-Stock Monitoring & Alert Loop
1. **Schedule Trigger** checks the `Inventory` sheet periodically.
2. **Filter** identifies items where `Quantity <= Min Stock Level` AND `Alert Status != Alerted`.
3. **Gmail** sends a styled HTML low-stock alert table showing Product Name, Product ID, Current Stock, Minimum Level, and Category.
4. **Google Sheets Update** marks `Alert Status = Alerted` and records `Last Alert` timestamp to avoid repeated spam.

### 2. Automatic Restock Update Loop
1. **Google Sheets Trigger** watches the `Restock Log` sheet for newly added/updated restock entries.
2. **Lookup** matches the `Product ID` in the `Inventory` sheet.
3. **Calculate New Quantity** adds `Quantity Received` to current `Quantity`.
4. **Google Sheets Update** writes the new quantity, resets `Alert Status` to `OK`, and logs `Last Restocked` timestamp.

---

## ⚙️ Setup

1. Create a Google Sheet with two tabs: `Inventory` (`Product ID`, `Product Name`, `Category`, `Quantity`, `Min Stock Level`, `Alert Status`, `Last Alert`, `Last Restocked`) and `Restock Log` (`Product ID`, `Quantity Received`).
2. Import [`inventory-low-stock-monitor.json`](inventory-low-stock-monitor.json) into n8n.
3. Connect your Google Sheets OAuth2 and Gmail OAuth2 credentials and select your spreadsheet.
4. Activate the workflow.
