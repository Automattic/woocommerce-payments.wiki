**Instructions**

* [Onboard via WooCommerce setup wizard](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#onboard-via-woocommerce-setup-wizard)
* [Onboard via WooCommerce Task List](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows/_edit#onboard-via-woocommerce-task-list)
* [Manual plugin installation and setup](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows/_edit#manual-plugin-installation-and-setup)


## Onboard via WooCommerce setup wizard

_Note: this flow downloads and installs the latest plugin version from WordPress.org._

1. Create a new site, complete setup wizard using United States address as a store address and selecting WC Payments on Business Details step.

![](https://cldup.com/5k5-qpHWVQ.png)

2. On the Home screen select Setup WooCommerce Payments task to trigger KYC flow.

3. After KYC flow completion you should be redirected to the setup payment methods task screen.

![](https://cldup.com/CQMqPFtxmZ.png)

4. Go to Payments > Settings page to confirm the account is created and its status displayed.

![](https://cldup.com/ZtRkIpO95d.png)

## Onboard via WooCommerce Task List

_Note: this flow downloads and installs the latest plugin version from WordPress.org._

1. Create a new site and finish setup wizard using United States address as a store address without selecting WooCommerce Payments on **Business Details** step.

2. On the Home screen select **Setup payments** task and install WooCommerce Payments from listed payment methods card. After plugin installation KYC flow should start automatically.

3. After KYC flow completion you should be redirected back to the setup payment methods task screen.

4. Go to **Payments > Settings** page to confirm the account is created and its status displayed.

![](https://cldup.com/68VvG7tIAP.png)

## Manual plugin installation and setup

1. Follow instructions in the docs (https://docs.woocommerce.com/document/payments/#section-2) to manually install and set up WooCommerce Payments.

2. After completing KYC flow you should be redirected to the settings page.

_Note: after creating a new account status widget may display disabled payments and deposits. It is acceptable for several minutes while the account is being reviewed on Stripe’s end._


