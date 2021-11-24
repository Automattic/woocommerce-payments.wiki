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