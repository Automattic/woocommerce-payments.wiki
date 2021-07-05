## Test double conversion issues on manual subscription renewals.

* Create a subscription product and sign up, if not already done.
* Go to WooCommerce > Subscriptions, and click into a subscription.
* Use _Subscription actions_ at the top right to _Create pending renewal order_ and click the arrow button.
* Navigate to the new order through the link in the _Order notes_.
* The order will have a _Customer payment page_ link above the Status, click that link.
* Ensure that the checkout page will have the correct price listed.
* Ensure that the shipping costs and taxes should still convert correctly.
* Ensure that all other products in the shop should still convert correctly.
* Ensure that one should be able to add a simple product to the cart with the proper conversion.

## Test scrollable content in currencies modal.

* Navigate to WooCommerce > Settings
* Select the Multi-Currency tab
* Below the "Enabled Currencies" table, click the "Add currencies" button
* Desktop tests
	* Ensure that the styling if the list height is bigger than 350px with more than 10-15 currencies visible (should be no)
	* Ensure that the styling if the list height is smaller than 350px with less than 10-15 currencies visible (should be no, too)

* Mobile tests
	* Ensure if the buttons are on bottom, the header and search input is intact while the currency list is scrollable. 

#### Desktop Screenshot

![Screen Capture on 2021-06-22 at 00-41-35](https://user-images.githubusercontent.com/3295/122831662-e45ab300-d2f2-11eb-9435-f8702ef67bad.gif)


#### Mobile Screenshot

<img src='https://user-images.githubusercontent.com/3295/122831865-2b48a880-d2f3-11eb-827c-61c39a34a474.gif' width=300>

## Test redirect to the onboarding page when the WooCommerce Payments account is disconnected.

1. Start with a new site, or disconnect your site from WCPay/Stripe using the WCPay dev plugin.
2. Open this page: `http://<YOUR_SITE>/wp-admin/admin.php?page=wc-admin&path=/payments/deposits`
3. Observe you are redirected to `/wp-admin/admin.php?page=wc-admin&path=%2Fpayments%2Fconnect`