{Replace with testing instructions}
# Add Payment Method to Transactions advanced filters 

[PR #10017](https://github.com/Automattic/woocommerce-payments/pull/10017#top)

Ideally, this test should be done after all critical tests so that there will be multiple types of payment methods. 

- Go to screen: WP Admin > WooPayments > Transactions, select `Advanced filters`.
- Click `Add a filter`.
- Confirm that the `Payment method` filter exists.
- Choose this filter, and try to an option, and click the `Filter` button.
- Confirm the transaction list respecting this filtered option, i.e. listing all transactions having or not having a specific payment method.