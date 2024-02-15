### Update blocked payment status component - PR 8151

**Prep - Create a blocked order**

* Navigate to Payments > Settings
* Scroll down to Fraud Protection, select Advanced, then click configure.
* Configure the Order Items Threshold rule to set a max of 2 items.
* Save settings.
* Place an order with 3 items using test card 4242424242424242. The order should be blocked.

**Test**

* Navigate to Payments > Transactions
* Click the Blocked tab.
* Observe the Status column and ensure the component displaying 'Payment blocked' matches the second screenshot below.

**Screenshots**

The red 'Payment Blocked' status ***should not*** look like this:

![old-status-chip-component](https://github.com/Automattic/woocommerce-payments/assets/60988591/22e0b636-7018-43c6-9bce-3e1edc02cd74)

The red 'Payment Blocked' status ***SHOULD*** look like this:

![new-status-pill-component](https://github.com/Automattic/woocommerce-payments/assets/60988591/ff2886a3-6d42-476f-a0f2-815816a4fd3f)
