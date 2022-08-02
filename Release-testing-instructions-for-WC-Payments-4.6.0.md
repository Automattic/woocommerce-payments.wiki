# Ensure no errors occur when changing subscription payment method via UPE checkout more than once in a session.

1. Ensure UPE is enabled ([using the WCPay dev tools plugin](https://github.com/Automattic/woocommerce-payments-dev-tools) or by enabling [Additional Payment Methods](https://woocommerce.com/document/payments/additional-payment-methods/)).
1. Ensure [WooCommerce Payments Subscriptions](https://woocommerce.com/document/payments/subscriptions/) is enabled. 
1. Create a simple monthly subscription product.
1. Purchase the subscription using a standard CC: `4242424242424242` (⚠️ don't use a saved card).
1. Navigate to **My Account -> Subscriptions -> Change Payment**.
1. Change the subscription payment method to a new card (you can use the same number with a different expiry date) or use a card number below (⚠️ don't use a saved card):
	* [SCA card](https://stripe.com/docs/development/quickstart#manual-tests) `4000002760003184`
	* [3DS2 card](https://stripe.com/docs/payments/3d-secure#three-ds-cards)  `4000000000003220`
1. Change the payment again to a new card as per step 5 & 6.
1. Confirm that the second payment method change has been successful.

# Make updating existing customer details during checkout async

1. Follow the normal checkout flow(both UPE and non UPE) for an existing customer.
2. Ensure there is a scheduled action created as `wcpay_update_customer_with_order_data` in Scheduled Actions (Tools > Scheduled Actions)
3. Run the action and ensure there are no errors, additionally check logs to ensure a POST `wcpay/customers/{{customer_id}}` call was made (check WP-Admin > WooCommerce > Status > Logs and there should be a log for WooCommerce Payments with today's date)