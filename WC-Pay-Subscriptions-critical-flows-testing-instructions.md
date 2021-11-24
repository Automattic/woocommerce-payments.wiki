# Contents

### Base / setup
- Enable WC Pay Subscriptions

### Merchant
- Create a subscription product
- Suspend (pause) and resume a subscription
- Promote subscriptions with a discount coupon (signup, one-off, or recurring)

### Shopper
- Purchase a subscription product
- Cancel an active subscription and re-subscribe
- Change payment method (card) for an active subscription
- Use a coupon when purchasing a subscription product

## Flows

### Base

#### Enable WC Pay Subscriptions

Please ensure the WooCommerce Subscriptions extension is **not activated** as this will supersede the WCPay Subscriptions functionality.

WC Pay Subscriptions should be enabled by default for stores with a USA address (woo store location).

Alternatively, you can force enable using `WCPay Dev` plugin:

* Navigate to **WCPay Dev** in the WordPress admin.
* Check the following checkboxes:
    * Enable grouped settings
    * Enable UPE checkout
    * Add UPE additional payment methods
    * Enable WCPay subscriptions
* Ensure the "Enable API request redirection" checkbox is **not** checked.
* Click the "Submit" button.
![](subscriptions-testing-images/image78.png)

If WC Pay Subscriptions is enabled, you should see a `WooCommerce > Subscriptions` menu item in the admin dashboard. 

### Merchant

#### Create a subscription product

#### Suspend (pause) and resume a subscription

#### Promote subscriptions with a discount coupon (signup, one-off, or recurring)

### Shopper

#### Purchase a subscription product

#### Cancel an active subscription and re-subscribe

#### Change payment method (card) for an active subscription

#### Use a coupon when purchasing a subscription product