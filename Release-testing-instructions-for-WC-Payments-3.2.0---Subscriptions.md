### Context

WooCommerce Payments version 3.2.0 will ship with a new subscriptions feature. In short, this allows merchants to create products that will charge customers on a recurring basis (i.e. subscription products).

This is powered by Stripe Billing on the backend and differs from our existing subscription offering in the paid [WooCommerce Subscriptions extension](https://woocommerce.com/products/woocommerce-subscriptions/).

### Setup

Please ensure the WooCommerce Subscriptions extension is **not activated** as this will supersede the WCPay Subscriptions functionality.

**Enable subscriptions**

* Navigate to **WCPay Dev** in the WordPress admin.
* Check the following checkboxes:
    * Enable grouped settings
    * Enable UPE checkout
    * Add UPE additional payment methods
    * Enable WCPay subscriptions
* Ensure the "Enable API request redirection" checkbox is **not** checked.
* Click the "Submit" button.
![](subscriptions-testing-images/image78.png)

Subscription Products
---------------------

### Create a subscription product - Simple/Variable

* Navigate to **Products → Add new**.
* Change the product type to “Simple subscription”.
* Add a product name and description.
* Add a subscription price.
* Publish the product.
![](subscriptions-testing-images/image21.png)

### Update a subscription product - Name/Description/Price/Period/Interval

* Navigate to **Products → All Products**.
* Click **Edit** on a subscription product.
* Update the subscription product name, description and price.
* Click **Update.**![](subscriptions-testing-images/image21.png)

### Create a free subscription product

* Navigate to **Products → Add new**.
* Change the product type to “Simple subscription”.
* Add a product name and description.
* Add a subscription price of $0.
* Publish the product.![](subscriptions-testing-images/image59.png)

### Create a subscription product with a free trial

* Navigate to **Products → Add new**.
* Change the product type to “Simple subscription”.
* Add a product name, description and price.
* Add a free trial period of 7 days.
* Publish the product.![](subscriptions-testing-images/image30.png)

### Create a subscription product with a sign-up fee

* Navigate to **Products → Add new**.
* Change the product type to “Simple subscription”.
* Add a product name, description and price.
* Add a sign-up fee of $10
* Publish the product.![](subscriptions-testing-images/image56.png)

### Create a subscription product with one-time shipping

* Navigate to **Products → Add new**.
* Change the product type to “Simple subscription”.
* Add a product name, description and price.![](subscriptions-testing-images/image26.png)
* Click “Shipping” and check the “One time shipping” checkbox.![](subscriptions-testing-images/image60.png)
* Publish the product.


### Create a synchronized subscription product

* Navigate to **WooCommerce → Settings → Subscriptions**
* Check the "Synchronise renewals" checkbox and save the changes.
* Navigate to **Products → Add new**.
* Change the product type to “Simple subscription”.
* Add a product name, description and price.
* Set “Synchronize renewals” to “1st day of the month” (Or any day that is not the current one).![](subscriptions-testing-images/image77.png)
* Publish the product.

### Create a subscription product with multiple settings

* Navigate to **Products → Add new**.
* Change the product type to “Simple subscription”.
* Add a product name, description and price.
* Add a free trial period of 7 days.
* Add a sign-up fee of $20.![](subscriptions-testing-images/image27.png)
* Publish the product.

### Create subscription products with varying tax classes

* [Create a Standard, Reduced, and Zero tax rate](https://docs.woocommerce.com/document/setting-up-taxes-in-woocommerce/#setting-up-tax-rates)
* Navigate to **Products → Add new**.
* Change the product type to “Simple subscription”.
* Add a product name, description and price.
* Select a tax class that corresponds to one of the rates created above.![](subscriptions-testing-images/image68.png)
* Publish the product.

### Purchase a subscription product

* As a shopper, navigate to the subscription product on the front end.
* Click the “Sign up now” button.![](subscriptions-testing-images/image8.png)
* Navigate to the cart.
* Ensure the cart totals are correct.![](subscriptions-testing-images/image31.png)
* Proceed to checkout.
* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to My account → Subscriptions
* Ensure the newly purchased subscription appears on this page and the details are correct.![](subscriptions-testing-images/image12.png)
* Return to the WordPress admin and navigate to **WooCommerce → Subscriptions**.
* Ensure a subscription appears for the recent order.
* Click the subscription ID to navigate to the “Edit Subscription” page, ensure the subscription details here are correct.
* Navigate to **Payments → Transactions**.
* Ensure a transaction exists for the most recent purchase.
![](subscriptions-testing-images/image80.png)
* Click the transaction row to navigate to the transaction details page.
* Ensure there is 1% recurring transaction fee.
* Ensure the transaction details look correct and the fees add up. e.g. a 3.9% + $0.30 fee on a $20 should equal $1.08.
![](subscriptions-testing-images/image81.png)

### Purchase a free subscription product

* As a shopper, navigate to the subscription product on the front end.
* Click the “Sign up now” button.![](subscriptions-testing-images/image16.png)
* Navigate to the cart.

* Ensure the cart totals are correct.![](subscriptions-testing-images/image58.png)
* Proceed to checkout.

* Ensure you are not prompted to enter payment details.
* Complete checkout.
* Navigate to My account → Subscriptions
* Ensure the newly purchased subscription appears on this page and the details are correct.

### Purchase a subscription product with a free trial

* As a shopper, navigate to the subscription product on the front end.
* Click the “Sign up now” button.![](subscriptions-testing-images/image2.png)
* Navigate to the cart.

* Ensure the cart totals are correct and the first renewal is +7 days from the current date
    (if purchasing a 7-day free trial subscription product)![](subscriptions-testing-images/image15.png)
* Proceed to checkout.

* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to My account → Subscriptions
* Ensure the newly purchased subscription appears on this page and the details are correct.
* Ensure the “Next payment” column takes the free trial period into account.

### Purchase a subscription product with a sign-up fee

* As a shopper, navigate to a subscription product with a sign-up fee on the front end.
* Click the “Sign up now” button.![](subscriptions-testing-images/image13.png)
* Navigate to the cart.

* Ensure the cart totals are correct and include the sign-up fee.![](subscriptions-testing-images/image75.png)
* Proceed to checkout.

* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to My account → Subscriptions
* Ensure the newly purchased subscription appears on this page and the details are correct.

### Purchase a subscription product with one-time shipping

* As a shopper, navigate to a subscription product with one-time shipping on the front end.
* Click the “Sign up now” button.![](subscriptions-testing-images/image44.png)
* Navigate to the cart.

* Ensure the cart totals are correct and include the one-time shipping fee.![](subscriptions-testing-images/image25.png)
* Proceed to checkout.

* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to My account → Subscriptions
* Ensure the newly purchased subscription appears on this page and the details are correct.

### Purchase a subscription product with multiple settings

* As a shopper, navigate to the subscription product with multiple settings created above on the front end.![](subscriptions-testing-images/image70.png)
* Click the “Sign up now” button.
* Navigate to the cart.

* Ensure the cart totals are correct and include the sign-up fee, but not the first payment.![](subscriptions-testing-images/image74.png)
* Proceed to checkout.

* Complete checkout with any testing card (e.g. 4242424242424242)
* In WP-Admin, navigate to My account → Subscriptions
* Ensure the newly purchased subscription appears on this page and the details are correct.

### Purchase a synchronized subscription product

* As a shopper, navigate to the synchronized subscription product created above on the front end.![](subscriptions-testing-images/image10.png)
* Click the “Sign up now” button.
* Navigate to the cart.

* Ensure the cart totals are correct, and there is no upfront cost.![](subscriptions-testing-images/image54.png)
* Proceed to checkout.

* Complete checkout with any testing card (e.g. 4242424242424242)
* In WP-Admin, navigate to My account → Subscriptions
* Ensure the newly purchased subscription appears on this page and the details are correct.
* From WP-Admin navigate to **WooCommerce > Subscriptions** and select the synchronized product.
* Change the “Synchronize renewals” setting to be the same as the current day.
* Repeat the steps above to purchase the subscription
* This time cart totals should reflect an upfront cost.![](subscriptions-testing-images/image35.png)

### Purchase a subscription product with a non-subscription product (Mixed Checkout)

* As a shopper, navigate to the subscription product on the front end.
* Click the “Sign up now” button.![](subscriptions-testing-images/image8.png)
* Navigate to the shop and add a non-subscription product to the cart.
* Navigate to the cart.
* Ensure the cart totals are correct.![](subscriptions-testing-images/image43.png)
* Proceed to checkout.

* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to My account → Subscriptions
* Ensure the newly purchased subscription appears on this page and the details are correct.

### Purchase multiple subscriptions with differing intervals/periods

* As a shopper, navigate to a subscription product on the front end.
* Click the “Sign up now” button.![](subscriptions-testing-images/image11.png)
* Navigate to the shop and add another subscription product to the cart. This subscription product should use a different billing interval to the last one![](subscriptions-testing-images/image29.png)
* Navigate to the cart.
* Ensure the cart totals are correct.![](subscriptions-testing-images/image51.png)
* Proceed to checkout.

* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to My account → Subscriptions
* Ensure two new subscriptions appear on this page and their details are correct.

### Purchase subscription products with varying tax classes

* As a shopper, navigate to the subscription with a standard tax rate on the front end.![](subscriptions-testing-images/image9.png)
* Click the “Sign up now” button.
* Navigate to the cart.
* Ensure the cart totals are correct.![](subscriptions-testing-images/image37.png)
* Proceed to checkout.

* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to My account → Subscriptions
* Ensure the newly purchased subscription appears on this page and the details are correct.
* Repeat the above steps for each of the other tax rate subscription products created above.

Subscriptions
-------------

### Suspend a subscription

* Navigate to WooCommerce → Subscriptions.
* Hover an active subscription and click the “Suspend” button.![](subscriptions-testing-images/image47.png)
* Ensure the subscription status has transitioned to “On hold”.

### Resume a paused subscription

* Navigate to WooCommerce → Subscriptions.
* Hover over a suspended subscription and click the “Reactivate” button.

![](subscriptions-testing-images/image73.png)

* Ensure the subscription status has transitioned to “Active”.

### Cancel a subscription via My Account

* Navigate to My account → Subscriptions
* Click a subscription ID to navigate to its details pages.![](subscriptions-testing-images/image55.png)
* Click the “Cancel” button to cancel the subscription.![](subscriptions-testing-images/image7.png)
* Confirm the subscription “Status” now reads “Pending Cancellation” and the end date is correct. ![](subscriptions-testing-images/image33.png)

### Resubscribe to a subscription via My Account

* Navigate to My account → Subscriptions
* Click a subscription ID to navigate to its details pages.![](subscriptions-testing-images/image24.png)
* Click the “Resubscribe” button to resume the subscription.![](subscriptions-testing-images/image64.png)
* Confirm you are redirected to the checkout.
* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to **My account → Subscriptions**
* Confirm the prior subscription was cancelled and a new subscription was created and is active.![](subscriptions-testing-images/image14.png)

### Trash a subscription product

* Navigate to Products
* Hover over the desired subscription product and click the “Trash” button.![](subscriptions-testing-images/image17.png)
* Confirm the subscription was successfully trashed.

### Untrash a subscription product

* Navigate to Products
* Click the “Trash” button to display trashed subscription products.
* Hover over the desired trashed subscription product and click the “Restore” button.![](subscriptions-testing-images/image36.png)
* Confirm the subscription was successfully restored.

### Renew a subscription - Success

\*Testing this requires WCPay Dev Tool Plugin. See [To test renewals](https://www.google.com/url?q=https://github.com/Automattic/woocommerce-payments-dev-tools%23to-test-renewals&sa=D&source=editors&ust=1633482254313000&usg=AOvVaw30fwBxnPY9R5eHsTeKZtK9). Otherwise the following instructions require you to wait for a subscription to renew naturally.

* In WP-Admin navigate to WooCommerce > Subscriptions and choose any existing subscription.
* Take note of the subscriptions' Next Payment date.![](subscriptions-testing-images/image63.png)
* After the Next Payment date has passed, check the subscription again. Confirm the subscription has renewed and a renewal order exists and has been paid for.![](subscriptions-testing-images/image42.png)

### Change payment method to new card

* Follow steps from “Purchase a subscription product”.
* As a Shopper, navigate to My account → Subscriptions and open the newly created subscription entry.
* Observe 3 buttons for “Actions”. Click “Change payment” button.![](subscriptions-testing-images/image45.png)
* In the second block, select “Use a new payment method” option.
* Provide 4242424242424242 as the test card number, future expiration date, and a CVC code.
* Click “Change payment method” button.
* Observe the “Payment method updated.” success message.
* Ensure the “Payment” line in the very first block is reflecting the card data you have provided.

### Change payment method to saved card

* Follow steps from “Purchase a subscription product”.
* As a Shopper navigate to My account → Payment methods and click “Add payment method” button.
* Observe the following form:![](subscriptions-testing-images/image52.png)
* Fill the form in with card number 4242424242424242, expiration date in future, and any CVC code.
* Click “Add payment method” button.
* Observe “Payment method successfully added.” success message.
* Navigate to My account → Subscriptions and open the newly created subscription entry.
* Observe 3 buttons for “Actions”. Click “Change payment” button.![](subscriptions-testing-images/image45.png)
* In the second block, select the method created prior.
* Click “Change payment method” button.
* Observe the “Payment method updated.” success message.
* Ensure the “Payment” line in the very first block is reflecting the card data you have provided.

### Set default payment method

Follow steps from “Change payment method to saved card”, except:

* Make 2 purchases of subscription products, so you get 2 entries in the subscription listing.
* Make sure to mark “Update the payment method used for all of my current subscriptions (optional)” checkbox when changing the payment method.
* Ensure both subscription entries are using the selected payment method.

### Change default payment method

TBD

### Refund a subscription

* Navigate to **Payments → Transactions** and open an existing subscription transaction.
* Click the order ID to navigate to the order details page.
![](subscriptions-testing-images/image82.png)
* Scroll down the page and click the "Refund" button.
* Change the "Qty" field to "1" and click the "Refund $X via WooCommerce Payments" button.
![](subscriptions-testing-images/image83.png)
* Click "OK" in the prompt to confirm the refund.
* Confirm the refund was successful and the order status is "Refunded".
* Navigate to **Payments → Transactions** and confirm there is a new row for the refund, click it to view the details.
* Confirm the refund was successful and the details look correct.
![](subscriptions-testing-images/image84.png)

Coupons
-------

### Add a recurring coupon

* Navigate to **Marketing → Coupons → Add coupon**.
* Add the coupon code and description.
* Change the discount type “Recurring Product % Discount”.
* Add the coupon amount.
* Publish the coupon.![](subscriptions-testing-images/image28.png)

### Add a sign-up fee coupon

* Navigate to **Marketing → Coupons → Add coupon**.
* Add the coupon code and description.
* Change the discount type “Sign Up Fee % Discount”.
* Add the coupon amount.
* Publish the coupon.![](subscriptions-testing-images/image19.png)

### Add a fixed coupon

See [Adding a coupon](https://docs.woocommerce.com/document/coupon-management/#adding-a-coupon).

### Purchase a subscription product using the recurring coupon

* As a shopper, navigate to a subscription product on the front end.
* Click the “Sign up now” button.![](subscriptions-testing-images/image29.png)
* Navigate to the cart.
* Add a recurring coupon code to the coupon code field and click the “Apply coupon” button.
* Ensure the cart totals are correct and take the recurring coupon into account.![](subscriptions-testing-images/image22.png)
* Proceed to checkout.

* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to My account → Subscriptions
* Ensure the newly purchased subscription appears on this page and the details are correct.

### Purchase a subscription product with sign-up fee using the sign-up fee coupon

* As a shopper, navigate to a subscription product with a sign-up fee on the front end.
* Click the “Sign up now” button.![](subscriptions-testing-images/image13.png)
* Navigate to the cart.
* Add a sign-up fee coupon code to the coupon code field and click the “Apply coupon” button.

* Ensure the cart totals are correct and take the sign-up fee coupon into account.![](subscriptions-testing-images/image49.png)
* Proceed to checkout.

* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to My account → Subscriptions
* Ensure the newly purchased subscription appears on this page and the details are correct.

### Purchase a subscription product with sign-up fee using both the sign-up fee and recurring coupons

* As a shopper, navigate to a subscription product with a sign-up fee on the front end.
* Click the “Sign up now” button.![](subscriptions-testing-images/image13.png)
* Navigate to the cart.
* Add a sign-up fee coupon code to the coupon code field and click the “Apply coupon” button.
* Add a recurring coupon code to the coupon code field and click the “Apply coupon” button.

* Ensure the cart totals are correct and take the sign-up fee and recurring coupons into account.![](subscriptions-testing-images/image67.png)
* Proceed to checkout.

* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to My account → Subscriptions
* Ensure the newly purchased subscription appears on this page and the details are correct.

### Purchase a subscription with a combination of fixed and recurring coupons

* As a shopper, navigate to a subscription product on the front end.
* Click the “Sign up now” button.![](subscriptions-testing-images/image13.png)
* Navigate to the cart.
* Add a recurring coupon code to the coupon code field and click the “Apply coupon” button.
* Add a fixed coupon code to the coupon code field and click the “Apply coupon” button.

* Ensure the cart totals are correct and take the recurring and fixed coupons into account.
* Proceed to checkout.

* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to My account → Subscriptions
* Ensure the newly purchased subscription appears on this page and the details are correct.

Other
-----

### Enable/disable subscriptions from the settings

**Disable flow**
* Navigate to **Payments → Settings**.
* Scroll to the bottom of the page and expand the "Advanced settings" panel.
* Uncheck the "Enable Subscriptions with WooCommerce Payments" checkbox.
* Click the "Save changes" button.
* Manually refresh the page.
* Confirm that the "Subscriptions" item is not available under the "WooCommerce" menu.

**Enable flow**
* Navigate to **Payments → Settings**.
* Scroll to the bottom of the page and expand the "Advanced settings" panel.
* Check the "Enable Subscriptions with WooCommerce Payments" checkbox.
* Click the "Save changes" button.
* Manually refresh the page.
* Confirm that the "Subscriptions" item is available under the "WooCommerce" menu.
* Navigate to **WooCommerce → Subscriptions** and observe the page loads as expected.

### Admin notice to warn about deactivating WC Subscriptions

1. Install and activate the WooCommerce Subscriptions plugin.
2. Make sure the WCPay Subscriptions feature is switched on via **WCPay Dev tools**. https://d.pr/HjtrhT
3. Go to the **Plugins** admin screen.
4. Click the link to **Deactivate** WooCommerce Subscriptions.
5. You should be prompted with a popup notice.
6. Clicking **Yes, deactivate WooCommerce Subscriptions** will deactivate the plugin, cancel will close the modal and subscriptions will remain active.
![](subscriptions-testing-images/image79.png)

### Compatibility with Multi-Currency

* Navigate to WooCommerce > Settings > Multi-Currency.
* Click _Add currencies_, and then select **Canadian dollar** and **Japanese yen**.
* Click _Update selected_ to add the currencies as _Enabled currencies_.
* Navigate to the [product with "multiple settings" that was created in the previous steps](https://github.com/Automattic/woocommerce-payments/wiki/Release-testing-instructions-for-WC-Payments-3.2.0---Subscriptions/#create-a-subscription-product-with-multiple-settings).
* Confirm the prices are displayed correctly on the product page.
  * Prices are able to be verified in the _Preview_ section under WooCommerce > Settings > Multi-Currency > "Currency": https://d.pr/i/TrpjYj
* Add the product to your cart, and verify the prices are correct in the cart.
* Proceed to the checkout page, and verify the prices are correct on the checkout page.

### Store eligibility

Make sure to test this on a store where the 'Enable Subscriptions with WooCommerce Payments' (Payments > Settings > expand 'Advanced settings') checkbox has not been disabled.

If store's country (can be changed at WooCommerce > Settings) is US, Payments > Settings > expand 'Advanced settings' > 'Enable Subscriptions with WooCommerce Payments' checkbox should show up.
Otherwise, that option should not show up.
