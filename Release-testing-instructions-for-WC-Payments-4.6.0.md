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

# Remove Charge request from Transaction Details page

1. Perform an order on your test shop
2. Open **Payments > Transactions**
3. Click on the transaction that you have just made
4. It should load the page correctly with all the payment details
5. In **Network tab** on your browser's inspector (You may need to refresh the page after opening the inspector)
![image](https://user-images.githubusercontent.com/16882226/184372417-ffdbd3fb-787f-4db5-bcee-5a6308253bd6.png)
	* You can filter the requests by "Fetch/XHR" – it will be easier to identify the requests
	* A `/charges/ch_***` request should **not** exist
	* A `/payment_intents/pi_***` request should exist and its response object should have the following structure:

<details>
<summary>Payment intent structure</summary>

```json
{
   "id":"pi_mock",
   "amount":5400,
   "currency":"USD",
   "charge":{
      "id":"ch_mock",
      "amount":5400,
      "created":1660064443,
      "payment_method_details":{},
      "payment_method":"pm_mock",
      "amount_captured":5400,
      "amount_refunded":0,
      "application_fee_amount":187,
      "balance_transaction":{},
      "billing_details":{},
      "currency":"usd",
      "dispute":null,
      "disputed":false,
      "order":{},
      "outcome":{},
      "paid":true,
      "paydown":null,
      "payment_intent":"pi_mock",
      "refunded":false,
      "refunds":{},
      "status":"succeeded"
   },
   "created":1660064443,
   "customer":"cus_mock",
   "metadata":{
      "customer_email":"admin@example.com",
      "customer_name":"First Name",
      "fraud_prevention_data_available":"1",
      "fraud_prevention_data_shopper_ip_hash":"hash",
      "fraud_prevention_data_shopper_ua_hash":"hash",
      "order_id":"order_id",
      "order_key":"order_key",
      "order_number":"order_number",
      "payment_type":"single",
      "site_url":"http:\/\/wcpay.test"
   },
   "payment_method":"pm_mock",
   "status":"succeeded"
}
```
</details>