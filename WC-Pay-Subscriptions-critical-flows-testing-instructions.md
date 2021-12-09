# Contents

### Base / setup
- [Enable WC Pay Subscriptions](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#enable-wc-pay-subscriptions)

### Merchant
- [Create a subscription product](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#create-a-subscription-product)
- [Suspend (pause) and resume a subscription](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#suspend-pause-and-resume-a-subscription)
- [Promote subscriptions with a discount coupon (signup, one-off, or recurring)](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#promote-subscriptions-with-a-discount-coupon-signup-one-off-or-recurring)

### Shopper
- [Purchase a subscription product](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#purchase-a-subscription-product)
- [Cancel an active subscription and re-subscribe](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#cancel-an-active-subscription-and-re-subscribe)
- [Change payment method (card) for an active subscription](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#change-payment-method-card-for-an-active-subscription)
- [Use a coupon when purchasing a subscription product](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#use-a-coupon-when-purchasing-a-subscription-product)

## Flows

### Base

#### Enable WC Pay Subscriptions

Please ensure the WooCommerce Subscriptions extension is **not activated** as this will supersede the WCPay Subscriptions functionality.

WC Pay Subscriptions should be enabled by default for stores with a USA address (woo store location).

Alternatively, you can force enable using `WCPay Dev` plugin:

* Navigate to `WCPay Dev`**` in the WordPress admin.
* Check the following checkboxes:
    * Enable grouped settings
    * Enable UPE checkout
    * Add UPE additional payment methods
    * Enable WCPay subscriptions
* Ensure the `Enable API request redirection` checkbox is **not** checked.
* Click the `Submit` button.
![](subscriptions-testing-images/image78.png)

✅ If WC Pay Subscriptions is enabled, you should see a `WooCommerce > Subscriptions` menu item in the admin dashboard. 

### Merchant

#### Create a subscription product

* Navigate to `Products → Add new`.
* Change the product type to `Simple subscription`.
* Add a product name and description.
* Add a subscription price.
* Publish the product.
![](subscriptions-testing-images/image21.png)

✅ Your subscription product should be available to purchase in store (front end).

#### Suspend (pause) and resume a subscription

##### Suspend a subscription

* Navigate to `WooCommerce → Subscriptions`.
* Hover an active subscription and click the `Suspend` button.![](subscriptions-testing-images/image47.png)

✅ Ensure the subscription status has transitioned to `On hold`.

##### Resume a paused subscription

* Navigate to WooCommerce → Subscriptions.
* Hover over a suspended subscription and click the `Reactivate` button.

![](subscriptions-testing-images/image73.png)

✅ Ensure the subscription status has transitioned to `Active`.

#### Promote subscriptions with a discount coupon (signup, one-off, or recurring)

* Navigate to **Marketing → Coupons → Add coupon**.
* Add the coupon code and description.
* Select the desired discount type:
  * `Recurring Product [%] Discount` to discount every renewal.
  * `Sign Up Fee [%] Discount` to discount the sign-up fee only.
  * `Fixed cart discount` or `Percentage discount` to discount the initial subscription order.
* Add the coupon amount (or percentage value).
* Publish the coupon.![](subscriptions-testing-images/image28.png)

✅ As a shopper, confirm the coupon code works and shows the correct discount. (See shopper flow below.)

### Shopper

#### Purchase a subscription product

* Navigate to a subscription product on the store front end.
* Click the `Sign up now` button.![](subscriptions-testing-images/image8.png)
* Navigate to the cart.
* Ensure the cart totals are correct.![](subscriptions-testing-images/image31.png)
* Proceed to checkout.
* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to `My account → Subscriptions`.

✅ Ensure the newly purchased subscription appears on this page and the details are correct.![](subscriptions-testing-images/image12.png).

Now switch to merchant and confirm the purchase is correct in the back end.

* Return to the WordPress admin and navigate to `WooCommerce → Subscriptions`.
* Ensure a subscription appears for the recent order.
* Click the subscription ID to navigate to the `Edit Subscription` page, ensure the subscription details here are correct.
* Navigate to `Payments → Transactions`.
* Ensure a transaction exists for the most recent purchase.
![](subscriptions-testing-images/image80.png)
* Click the transaction row to navigate to the transaction details page.

✅ Ensure there is 1% recurring transaction fee.

✅ Ensure the transaction details look correct and the fees add up. e.g. a 3.9% + $0.30 fee on a $20 should equal $1.08.
![](subscriptions-testing-images/image81.png)

#### Cancel an active subscription and re-subscribe

* Navigate to `My account → Subscriptions`
* Click a subscription ID to navigate to subscription detail page.![](subscriptions-testing-images/image55.png)
* Click the `Cancel` button to cancel the subscription.![](subscriptions-testing-images/image7.png)

✅ Confirm the subscription `Status` now reads `Pending Cancellation` and the end date is correct. ![](subscriptions-testing-images/image33.png)

* Navigate to `My account → Subscriptions`
* Click a subscription ID to navigate to its details pages.![](subscriptions-testing-images/image24.png)
* Click the `Resubscribe` button to resume the subscription.![](subscriptions-testing-images/image64.png)
* Confirm you are redirected to the checkout.
* Complete checkout with any testing card (e.g. 4242424242424242)
* Navigate to **My account → Subscriptions**

✅ Confirm the prior subscription was cancelled and a new subscription was created and is active.![](subscriptions-testing-images/image14.png)


#### Change payment method (card) for an active subscription

This flow requires an active subscription. If you don't have an active subscription, follow steps from `Shopper – Purchase a subscription product` flow above.

* As a shopper, navigate to `My account → Subscriptions` and open the newly created subscription entry.
* Observe 3 buttons for `Actions`. 
* Click `Change payment` button.![](subscriptions-testing-images/image45.png)
* In the second block, select `Use a new payment method` option.
* Provide 4242424242424242 as the test card number, future expiration date, and a CVC code.
* Click `Change payment method` button.
* Observe the `Payment method updated.` success message.

✅ Ensure the `Payment` line in the very first block shows the correct card data you have provided.


#### Use a coupon when purchasing a subscription product

This flow requires that the store has a coupon set up. Follow the steps in `Promote subscriptions with a discount coupon (signup, one-off, or recurring)` flow to set up a coupon; or use an existing coupon.

* Navigate to a subscription product on the front end.
* Click the `Sign up now` button.![](subscriptions-testing-images/image29.png)
* Navigate to the cart.
* Add a recurring coupon code to the coupon code field and click the `Apply coupon` button.
* Ensure the cart totals are correct. 

✅ Confirm that the coupon discounts are correct.![](subscriptions-testing-images/image22.png)

* Proceed to checkout.
* Complete checkout with any testing card (e.g. 4242424242424242).
* Navigate to `My account → Subscriptions`

✅ Ensure the newly purchased subscription appears on this page and the details are correct.