## Reports area — Balance & Fees tabs (feature-flagged)

**Feature flag:** `_wcpay_feature_reports_area` (off by default).
Adds a new **Payments → Reports** admin area with two tabs: **Balance** (reconciliation) and **Fees** (ledger).

### Prerequisites
- A store connected to a **WooPayments test/sandbox account**.
- The account should have **transaction + fee history** and at least one **payout / balance activity** in a recent month, so both reports have data. (A brand-new account with no activity is fine for empty-state checks but won't exercise the happy path.)
- Admin user with the `manage_woocommerce` capability.

### Enable the feature flag
Use either method:

**WP-CLI**
```
wp option update _wcpay_feature_reports_area 1
```

**Code snippet** (e.g. via a mu-plugin or Code Snippets)
```php
add_filter( 'pre_option__wcpay_feature_reports_area', fn() => '1' );
```

To return to the default (disabled) state: `wp option delete _wcpay_feature_reports_area` (or set it back to `0`).

---

### 1. Flag gating
1. With the flag **off** (default), go to **Payments** in the admin menu.
   - ✅ There is **no “Reports”** submenu item.
   - ✅ Visiting `admin.php?page=wc-admin&path=/payments/reports` directly does **not** render the Reports page.
2. Enable the flag and reload wp-admin.
   - ✅ A **“Reports”** item now appears under **Payments**.

### 2. Navigation & tabs
1. Open **Payments → Reports**.
   - ✅ The page loads with two tabs: **Balance** and **Fees**.
   - ✅ **Balance** is selected by default.
2. Click the **Fees** tab.
   - ✅ The URL updates to include `&tab=fees`.
3. Reload the page on the Fees tab, then use the browser **Back** button.
   - ✅ Deep-linking to `&tab=fees` opens directly on the Fees tab.
   - ✅ Back/forward navigation switches tabs correctly (no blank panel).

### 3. Balance tab
1. On the **Balance** tab, observe the date control.
   - ✅ The **date range filter is open/expanded by default** (it's the report's only control — this is intentional and differs from the Fees tab).
2. Pick a date range with known activity using a preset (**Previous month**, **Month to date**, **Previous year**, **Year to date**) or **Custom**.
   - ✅ Summary rows render for the selected period (e.g. charges/fees, refunds, disputes, payouts).
   - ✅ Subcategory rows like **Reader fees** / **Network costs** appear **only when their value is non-zero** for the period (expected to be absent for standard merchants).
3. Select a range with **no balance activity** (e.g. a far-past empty month).
   - ✅ An empty/no-activity state is shown, and **Print** and **Export** are **disabled**.
4. Verify the action buttons in the header.
   - ✅ **Export** (primary) and **Print** (secondary) are **disabled** until a range with data is selected and finished loading.
   - ✅ Hovering/focusing a disabled button surfaces helper text explaining why (e.g. “Select a date range…”).

### 4. Fees tab
1. On the **Fees** tab, observe the toolbar.
   - ✅ **No filters are open by default** (the date filter stays collapsed behind the funnel/filter icon — intentional, differs from Balance).
2. Confirm the ledger columns: **Date & time, Method, Type, Order ID, Transaction ID, Currency, Gross amount, Fees total, Settlement date, Payout ID**.
3. Open the funnel/filter and apply a **Date** filter.
   - ✅ Operators available: **on / before / after / between**.
   - ✅ Presets resolve correctly (see §5).
4. Sort by **Date & time**, **Gross amount**, and **Fees total**.
   - ✅ Sorting works for each.
5. Toggle column visibility, then reload the page.
   - ✅ Column visibility **persists** (stored per user).
6. Click links in **Transaction ID**, **Order ID**, and **Payout ID** cells.
   - ✅ Each navigates to the correct destination (transaction details / order edit / payout details).
7. Apply filters/sort, then copy the URL into a new tab.
   - ✅ The view is reproduced from the URL (filter + sort state is URL-synced).

### 5. Date presets (shared by both tabs)
1. Open the date filter and try each preset; verify the resolved range:
   - **Range presets (between):** Previous month, Month to date, Previous year, Year to date, Custom.
   - **Single-date presets (on/before/after):** Today, Yesterday, Past week, Past month, Custom.
   - ✅ **Previous month** = the full previous calendar month (1st → last day).
   - ✅ **Previous year** = Jan 1 → Dec 31 of last year.
   - ✅ **Month to date** = 1st of this month → today; **Year to date** = Jan 1 → today.
2. Re-open the popover after applying a preset.
   - ✅ The active preset chip is highlighted; a hand-entered range shows as **Custom**.

### 6. Feedback survey (Balance tab)
1. On the **Balance** tab, locate the inline feedback prompt: *“Did this report give you the information you needed?”* with thumbs up/down.
2. Click **thumbs up** → optional comment (*“What did you use this report for?”*); click **thumbs down** → optional comment (*“What's missing?”*).
3. Add a comment and click **Send**.
   - ✅ A success notice (*“Thanks for your feedback!”*) appears.
   - ✅ The privacy disclaimer link points to the Automattic privacy policy.
4. Dismiss the survey with the close (✕) control.
   - ✅ It dismisses cleanly.

### 7. CSV export & Print
**Fees export**
1. On the Fees tab, click **Export** (primary button in the page header).
   - ✅ A CSV downloads containing the currently filtered rows.

**Balance export & print**
1. On the Balance tab with a range that has activity, click **Export**.
   - ✅ A CSV downloads.
   - ✅ The first columns are **Business name** and **WooPayments account ID**, followed by the balance rows.
2. Click **Print**.
   - ✅ The browser print dialog opens with a **print-styled** layout (not the raw admin chrome).

### 8. Tracks / analytics events (optional — needs a Tracks inspector)
> Requires a way to observe Tracks events (e.g. Tracks Vigilante 2). Each event should fire **once** per action.

| Action | Event(s) expected |
| --- | --- |
| Open the Reports page | `page_view` (path `payments_reports`) + a load event for the active tab |
| Switch between tabs | `wcpay_reports_tab_change` |
| Balance loads / fails | `wcpay_reports_balance_load_success` / `wcpay_reports_balance_load_error` |
| Change Balance date filter | `wcpay_reports_balance_date_filter_change` |
| Balance reload | `wcpay_reports_balance_reload_click` |
| Balance Export | `wcpay_reports_balance_export_click` → `wcpay_reports_balance_export_success` (or `…_export_error`) |
| Balance Print | `wcpay_reports_balance_print_click` |
| Fees loads / fails | `wcpay_reports_fees_load_success` / `wcpay_reports_fees_load_error` |
| Change Fees date filter | `wcpay_reports_fees_date_filter_change` |
| Change other Fees filter / search | `wcpay_reports_fees_filter_change` / `wcpay_reports_fees_search` |
| Fees reload | `wcpay_reports_fees_reload_click` |
| Fees Export | `wcpay_csv_export_click` → `wcpay_reports_fees_export_success` (or `…_export_error`) |
| Feedback survey shown | `wcpay_reports_feedback_view` |
| Click thumbs up / down | `wcpay_reports_feedback_thumbs_up` / `wcpay_reports_feedback_thumbs_down` |
| Submit / cancel / dismiss feedback | `wcpay_reports_feedback_submit` (or `…_submit_error`) / `…_feedback_cancel` / `…_feedback_dismiss` |

---

### Notes / troubleshooting
- **Balance data comes from the server.** If the Balance tab shows an error or stays empty for a range that clearly has activity, the Transact Platform balance-summary endpoint may not yet be available for that account — confirm with the server team rather than treating it as a client bug.
- The **Balance-open / Fees-collapsed** default filter difference is **intentional by design** — not an inconsistency to report.
- The flag must be **disabled before release sign-off** (it ships off by default).
