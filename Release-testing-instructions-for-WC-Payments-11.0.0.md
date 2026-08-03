## 1. Core payments smoke (block + classic checkout)

Covers the load-time refactors (#11920, #11922), checkout style extraction (#11877), failed-intent persistence (#11899), and the npm → pnpm build migration (#11394/#11966).

1. Place an order with `4242 4242 4242 4242` on the **block checkout**.
- [ ] Payment succeeds; order-received page loads.
2. Repeat on the **classic (shortcode) checkout**.
- [ ] Payment succeeds; the payment element renders with no console errors.
3. Refund the first order from wp-admin.
- [ ] Refund completes.
4. Check out with declining card `4000 0000 0000 0002`.
- [ ] Order is marked **Failed** and checkout shows the decline gracefully.
5. Open **Payments → Overview, Transactions, Payouts**.
- [ ] All three load data with no console errors.

## 2. Stripe.js origin assertion — reverted ([#12002](https://github.com/Automattic/woocommerce-payments/pull/12002))

The client-side origin assertion that shipped in test-1 and test-2 has been **removed** from this release. There is no new behavior to verify — the check is simply gone. This flow confirms the removal is clean and checkout is unaffected.

1. Place an order with `4242 4242 4242 4242` on the **block checkout**.
- [ ] Payment succeeds.
2. Repeat on the **classic (shortcode) checkout**.
- [ ] Payment succeeds.
3. Open a **Pay for Order** page (create an order in wp-admin, then open its "Customer payment page" link) and pay it.
- [ ] Payment succeeds.
4. Go to **My account → Payment methods → Add payment method** and save a card.
- [ ] The card saves.
- [ ] Across all four: card fields render normally and the browser console shows no errors from the checkout scripts — in particular no leftover origin or Stripe-related warnings.

> **If you tested test-1 or test-2:** the "attack simulation" step in the earlier version of this flow no longer applies. Repointing the Stripe.js script handle is now **expected** not to block checkout. Please don't report that as a bug.

## 3. Express checkout — product page gating ([#11881](https://github.com/Automattic/woocommerce-payments/pull/11881))

- [ ] Out-of-stock (or price-less) **simple** product: no WooPay / wallet buttons on its product page; an in-stock priced product still shows them.
- [ ] Backorder-enabled product keeps the buttons.
- [ ] **Variable** product: buttons visible; clicking with no selection prompts to choose options.
- [ ] Cart and checkout express buttons unaffected.

## 4. Express checkout — WooPay on classic variable products ([#11903](https://github.com/Automattic/woocommerce-payments/pull/11903))

- [ ] On a **classic** product page, select a variation and click **WooPay** → opens normally, no infinite spinner. Simple product still works.

## 5. Express checkout — Cart block spacing on WC ≥ 10.8 ([#11910](https://github.com/Automattic/woocommerce-payments/pull/11910))

- [ ] With ≥ 2 express buttons on the **Cart block** (WC ≥ 10.8): stacked buttons sit **12px** apart (was 24px), each button row exactly button height. Checkout block and product page unchanged.

## 6. Express checkout — pay-for-order without billing email ([#11892](https://github.com/Automattic/woocommerce-payments/pull/11892))

1. As merchant, create a pay-for-order order with **no billing email**; open its "Customer payment page" URL as a customer.
- [ ] Express button shows (was hidden) and wallet payment completes straight to order-received, no email verification.
- [ ] The order's billing email is the wallet email; address and tax unchanged.

## 7. "Create Account" after a non-card payment ([#11957](https://github.com/Automattic/woocommerce-payments/pull/11957))

Setup: US test store, Affirm enabled, guest checkout + delayed account creation on (**WooCommerce → Settings → Accounts & Privacy**).

1. As a guest, pay via block checkout with Affirm and complete its authorization.
2. Click **Create Account** on the order-received page.
- [ ] Account is created and you're logged in (before: "The link you followed has expired").
- [ ] Repeat with a card — still works.

## 8. Settings visual pass ([#11392](https://github.com/Automattic/woocommerce-payments/pull/11392), [#11970](https://github.com/Automattic/woocommerce-payments/pull/11970), [#11936](https://github.com/Automattic/woocommerce-payments/pull/11936))

Open **WooCommerce → Settings → Payments → WooPayments**:
- [ ] Header and tabs are **gray**, content area white.
- [ ] Refreshed payment-method icons: single subtle border on settings rows (no double borders); card sub-icons (Visa, MC, Amex, Discover, JCB, Diners, UnionPay, CB) look correct; mobile (< 660px) OK.
- [ ] giropay and sofort are absent from the payment-method list; no "incompatible with block-based checkout" warning in the block editor.
- [ ] Storefront checkout (block + classic) logos render plain, no frames.

## 9. Subscriptions — renewal payment token ([#11897](https://github.com/Automattic/woocommerce-payments/pull/11897), [#12001](https://github.com/Automattic/woocommerce-payments/pull/12001))

1. Guest-purchase a subscription product with 3DS card `4000 0000 0000 3220`, completing the challenge.
- [ ] The subscription's parent order has a WooCommerce payment token attached (order meta / Payment methods on the subscription), so future renewals can charge it.
- [ ] Full webhook-race repro and the token-recovery path are described in PR #11897 if this check fails.
2. Sibling-subscription isolation ([#12001](https://github.com/Automattic/woocommerce-payments/pull/12001)): as a customer, save two cards under **My account → Payment methods**. Buy two subscription products on **different billing schedules** (e.g. one monthly, one yearly) in a single checkout, paying with the first card — both subscriptions now share one parent order. Under **My account → Subscriptions**, point each subscription at a different saved card (untick "Use this payment method for all of my current subscriptions" on both first). Delete the card backing one subscription, then as the merchant open that subscription (**WooCommerce → Subscriptions**) and run **Process renewal** from the sidebar.
- [ ] Only the renewing subscription recovers the parent order's original card (and gets a note naming it); the other subscription keeps its own card and gets no note.

## 10. Transaction timeline — site timezone & locale ([#11895](https://github.com/Automattic/woocommerce-payments/pull/11895))

1. Set the WP site timezone to differ from your browser's; open a transaction details screen.
- [ ] Summary date/time and timeline item times use the **site** timezone.
- [ ] With a non-English site language, timeline date headings localize (e.g. `JUIN` not `JUNE`).

## 11. Dispute notification CTA redirect ([#11855](https://github.com/Automattic/woocommerce-payments/pull/11855))

Needs a store with at least one dispute (create one with test card `4000 0000 0000 0259` if needed).

1. Open the legacy dispute link directly: `wp-admin/admin.php?page=wc-admin&path=/payments/disputes/details&id=<dp_...>` with a real dispute id.
- [ ] A brief "Redirecting to payment details…" spinner, then the dispute's **transaction details** screen.
2. Repeat with an unknown/invalid `dp_...` id.
- [ ] Redirects to the **Payments → Disputes** list — not an error or broken page.
- [ ] The old "Error retrieving dispute" screen never appears.

## 12. Multi-Currency — page-caching auto-detection ([#11859](https://github.com/Automattic/woocommerce-payments/pull/11859))

New default-on behavior: when page caching is detected, WooPayments auto-enables the cache-optimized rendering mode (never-configured sites) or recommends it (configured sites). Affects every store behind page caching — including WP.com/Atomic — on update.

Setup: Multi-Currency enabled with at least one non-default currency. Simulate detected caching with `add_filter( 'wcpay_multi_currency_page_caching_active', '__return_true' );`

1. On a site where the rendering mode was never saved, load any wp-admin page, then open **Payments → Multi-Currency → Store Settings**.
- [ ] "Price rendering mode" now reads **Optimized for caching** (delete the `wcpay_multi_currency_cache_autodetect_done` option to re-test — auto-enable runs once).
2. On a site with the mode previously saved (save Store Settings once first):
- [ ] An info notice recommends caching mode; **Use caching mode** switches the radio and persists; dismissing the notice (X) sticks across reloads.
3. Remove the filter.
- [ ] No auto-switch, no notice.
4. Storefront sanity in both modes:
- [ ] Prices render in the selected currency and the currency switcher still works.

## 13. Multi-dispute order notes & consolidated warning ([#11991](https://github.com/Automattic/woocommerce-payments/pull/11991), [#11993](https://github.com/Automattic/woocommerce-payments/pull/11993))

Covers a charge that generates more than one dispute (e.g. AmEx/Klarna-style partial disputes) — order notes, the order-edit dispute warning, and the "Dispute N of M" label previously only reflected the first one.

Setup: WooPayments in test mode.

1. As a customer, place an order with test card `4000000404000079` — it auto-creates multiple disputes on the resulting charge.
2. As merchant, open the order.
- [ ] The dispute warning banner is a single consolidated message (not repeated per dispute), worded correctly for the dispute type (reads as inquiries only if every awaiting item is an inquiry).
3. Open **Payments → Transactions** for that charge.
- [ ] The "Dispute N of M" label lines up with the "Dispute details" heading below it.
4. Challenge each dispute in turn; replace the cover letter text with `losing_evidence` to force a quick loss.
- [ ] Once both disputes resolve, the order shows **two** separate "dispute lost" notes — one per dispute, not collapsed into one.

## 14. Test-mode payment note link ([#11989](https://github.com/Automattic/woocommerce-payments/pull/11989))

1. Enable test mode, place an order with `4242 4242 4242 4242`.
2. Open the order in wp-admin and find the note "A test payment of $X was processed using WooPayments in test mode…".
- [ ] Clicking the payment intent ID link opens the transaction details page correctly (not a broken URL).

## Explicitly out of scope

- **[#11992](https://github.com/Automattic/woocommerce-payments/pull/11992) — subscription renewal "Invalid IP address" under CLI cron.** The failure only reproduces in a genuine no-HTTP-request context (real system cron, or a standalone PHP script invoking `woocommerce_scheduled_subscription_payment` directly) — `wp eval`/WP-CLI sets a loopback `REMOTE_ADDR` that passes validation, and clicking "Process renewal" in wp-admin is itself an HTTP request, so neither reproduces the bug. That leaves no way to trigger it through the WP Admin or front end, and reproducing it needs server file-system access, which third-party testers don't have. Verified instead via automated unit tests covering the mandate payload's `ip_address` resolution (order-preferred, request-fallback, empty-under-cron) and the author's manual testing against a live off-session renewal.

