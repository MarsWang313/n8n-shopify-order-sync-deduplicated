# n8n Shopify Order to Google Sheets — Safe & Deduplicated (Free Lite)

A clean, production-minded **n8n workflow blueprint** that syncs Shopify orders into Google Sheets **without creating duplicate rows on webhook retries** and **without crashing on multi-SKU `line_items` arrays**.

---

## Why This Template Exists

Most basic `Shopify Trigger -> Google Sheets Append` templates work on 1 test order and then silently break in production:
- **Duplicate rows** whenever Shopify retries a slow webhook.
- **Mapping crashes** when an order contains multiple products (`line_items` array) or missing optional fields.
- **Webhook timeouts** causing Shopify to eventually auto-delete the webhook subscription after 8 consecutive delivery failures.

This **Free Lite** blueprint solves the core real-time ingestion layer cleanly:
1. **Immediate Webhook Response (`onReceived`)** so Shopify never times out waiting on Google Sheets.
2. **Safe Payload Normalization (Code Node)** that flattens `line_items` into a clean readable summary string and strips leading `#` from order numbers.
3. **Idempotent Order-ID Lookup (`Always Output Data = ON`)** that checks `Orders_Ledger` before appending so retried webhooks are safely skipped.

---

## Quick 3-Minute Setup

### 1. Create Your Google Sheet
Create a Google Sheet with a tab named **`Orders_Ledger`** and paste these exact headers into Row 1:

```text
order_id	order_number	created_at	customer_email	currency	subtotal_price	total_discounts	total_tax	total_price	financial_status	fulfillment_status	line_items_summary	items_count	invoice_drive_url	sync_source	synced_at
```

### 2. Import the Workflow into n8n
1. Download `00_free_lite_shopify_order_sync_safe.json` from this repository.
2. In your n8n dashboard (n8n Cloud or self-hosted v1.60+), click **Add Workflow → ⋯ Menu → Import from File**.
3. Open both Google Sheets nodes, connect your Google Sheets credential, and replace `REPLACE_WITH_YOUR_GOOGLE_SHEET_ID` with your actual Sheet ID.
4. Activate the workflow, copy the **Production Webhook URL** from the first node, and add it in Shopify under **Settings → Notifications → Webhooks → Order creation**.

---

## Need Full Production Hardening?

If you are migrating a higher-volume Shopify or Stripe store off Zapier/Make and also need:
- **Workflow 02 — Daily 07:00 Reconciliation Audit** (catches & backfills any orders silently dropped while n8n was restarting, using `X-Shopify-Access-Token` to avoid the n8n OAuth2 `refreshToken` pagination bug),
- **PDF Invoice Auto-Archiving to Google Drive** (downloads Stripe/Shopify PDF binaries cleanly and writes the Drive URL back to your ledger),
- **Google Sheets `429 Too Many Requests` Rate-Limit Protection** (`SplitInBatches` + `Wait` pacing + 3x retry), and
- **Workflow 03 — Global Error Trigger & Dead-Letter Alerting** (logs failures to `Error_Log` + pings Slack/Discord),

You can check out the complete 3-workflow **SyncGuard Pro Production Kit ($49 one-time)** here:
👉 https://endearing-pasca-f1a739.netlify.app/?utm_source=github&utm_medium=readme&utm_campaign=shopify_reconcile_v1

---

## License
MIT License — free to use, modify, and run on your own n8n instance.
