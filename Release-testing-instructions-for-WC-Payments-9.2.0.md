### Subscription renewal should fail in live mode if subscription was placed when WooPayments was in the test and vice versa.

 - Pull Request: https://github.com/Automattic/woocommerce-payments/pull/10606

Testing instructions (taken from the pull request):

#### Test that renewal is successful when the mode is the same

* Install WooCommerce Subscriptions and create a subscription product
* Create a subscription order in the test mode
* As a merchant, open the subscription order and choose "Create a pending renewal order". This command should complete successfully.

#### Test that renewal order is not created when mode mismatch and renewal is done by the merchant

* Edit the value for the `_wcpay_mode` meta for the created order in the database table `wp_wc_orders_meta`. E.g. to "foo".
* As a merchant, open the subscription order and choose "Create a pending renewal order". You will see a failure message: `Creation of the pending renewal order failed. The subscription was made in the mode "foo" that does not match the current WooPayments mode "test".`

<img width="1737" alt="image" src="https://github.com/user-attachments/assets/280a04aa-5b88-4784-b52c-b060cbbd6f13" />

#### Test that renewal order is not created when mode mismatch and renewal is done automatically

 - Go to `WooCommerce -> Status -> Scheduled actions`
 - Find a pending action `woocommerce_scheduled_subscription_payment` with the subscription order.
 - Run the action.
 - A failure note will appear:

<img width="1738" alt="image" src="https://github.com/user-attachments/assets/c5cb8a1a-abce-4823-9ee2-53479fdcb84f" />

 - Failed actions will contain a record with an error:
 
<img width="1741" alt="image" src="https://github.com/user-attachments/assets/0122f487-be30-4376-8214-49e0480714df" />
 
 - Check that there is no new order has been created for the renewal.


>[!NOTE]
> When Shopper tries to renew a subscription themselves it appears to go into the different flow and creates a new order in the correct WooPayments mode and is unaffected by this change.

---

### Add pending refund notes 

PR https://github.com/Automattic/woocommerce-payments/pull/10600

* Use cards here to pay for a few orders https://docs.stripe.com/testing?testing-method=card-numbers#refunds 
* Go to the WP Admin order page, try to do refund for an order. 
* Similarly, go to the recent transactions with the mentioned cards under Payments > Transaction, and try to do refund: 
![Markup on 2025-03-28 at 11:14:05](https://github.com/user-attachments/assets/4948b2c0-6e62-4c12-9dc8-c4aace0852dd)
* Expect: all respective pending, succeeded, failed notes are added into the order. After a pending note, there may be a wait from a few to 10 minutes so that either succeeded or failed notes are added. 

---

### Remove fraud protection discoverability and update tour

PRs https://github.com/Automattic/woocommerce-payments/pull/10558 and https://github.com/Automattic/woocommerce-payments/pull/10636

- Go to **Payments → Settings** and scroll down until you see the fraud settings
- The tour should be displayed
- Expect for PR 10558: Confirm that all the steps point to their appropriate reference in desktop and mobile modes.
- Expect for PR 10636: after finishing the tour, refresh the page and revisit this section again, the tour does not display. 

---

### Notices about Stripe Billing and Manual capture incompatibilites

 - Pull request: https://github.com/Automattic/woocommerce-payments/pull/10655

* Ensure that WooPayments and WooCommerce Subscriptions are installed and active, and shop country is US.
* "Enable Stripe Billing for future subscriptions should be visible in the WooPayments settings. Scroll down to the "Advanced settings" block.
* Verify that "Enable manual capture" setting can be enabled and disabled when the Stripe Billing option is not active.
* Verify that "Enable Stripe Billing for future subscriptions" can be enabled and disabled when "Enable manual capture" setting is not active.
* Activate "Enable manual capture" setting.
* Try to activate "Enable Stripe Billing for future subscriptions". The modal should appear, and the setting won't be activated.

<img width="613" alt="image" src="https://github.com/user-attachments/assets/20862693-0507-4a81-afde-a058823e51f4" />

* Deactivate "Enable manual capture" setting.
* Activate "Enable Stripe Billing for future subscriptions".
* Try to activate "Enable manual capture" setting. It should be disabled and the warning notice saying "Manual capture is not available when Stripe Billing is active." should appear under it.

<img width="667" alt="image" src="https://github.com/user-attachments/assets/b5e02584-850c-495f-baa3-254a93e7db14" />

### Add back link for tertiary+ level pages in WooPayments settings

* Navigate to WooPayments settings.
* Navigate to WooPay settings. Click back button and check that you have been navigated to the WooPayments settings.
![image](https://github.com/user-attachments/assets/989422e5-7fdc-4c0e-81d6-fa8dc3448ada)
* Navigate to ApplePay / GooglePay settings. Click back button and check that you have been navigated to the WooPayments settings.
![image](https://github.com/user-attachments/assets/8edcb6cf-194e-4d1c-9052-fe8c56f8c1c8)
* Click back button and check that you have been navigated to the Settings -> Payments.
![image](https://github.com/user-attachments/assets/a67c21ba-4c82-4a77-8f8b-cfcc85b0f980)