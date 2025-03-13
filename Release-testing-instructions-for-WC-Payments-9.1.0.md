### fix: Manual capture fails in the transaction detail screen with a customized order number

PR https://github.com/Automattic/woocommerce-payments/pull/10435

1. Install and activate a sequential order number plugin (like [Sequential Order Numbers for WooCommerce](https://wordpress.org/plugins/sequential-order-numbers-for-woocommerce/) or [Sequential Order Numbers Pro for WooCommerce](https://woocommerce.com/products/sequential-order-numbers-pro/), which can be downloaded from [here](https://woocommerce.com/my-account/downloads/) by any Automattic staff)
2. Create a new order with a payment that requires manual capture
3. Try to capture the payment from the transaction detail screen
4. Verify that the capture succeeds and no errors occur
5. Verify that order and subscription numbers are displayed correctly in the transactions list

### Fix: Update Safe Mode notice to be consistent with new changes from Jetpack #10511

PR https://github.com/Automattic/woocommerce-payments/pull/10511

- Install this plugin https://jetpack.com/download-jetpack-beta/, then activate `jetpack-debug-helper`, then `Identity Crisis Simulation Utility`. 
- Trigger between two types of notices, use this constant in wp-config.php, and change its value to either `development` or `production`:  `define( 'WP_ENVIRONMENT_TYPE', 'development' );` 
- Expect: see two different notices.
- Expect: in the two notices, all text contents and links are WooPayments-relevant.

### New: Transaction fee breakdown on the transaction details page

 - PR: [#10283](https://github.com/Automattic/woocommerce-payments/pull/10283)

 - Create payments for the orders in various scenarios. I.e. using domestic card, using an international card, using currency different from the store currency, etc.
 - Proceed to the `Payments > Transactions` page and open details of those transactions.
 - Look for the new "Transaction breakdown" block below the timeline:

![image](https://github.com/user-attachments/assets/7e50c3a9-7275-4cd3-9605-8a3bb3dc5a75)

 - Verify that transactions displayed in the "Transaction breakdown" block make sense and are aligned with the data in the timeline and order details.