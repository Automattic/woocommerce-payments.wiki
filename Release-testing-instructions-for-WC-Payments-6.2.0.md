## Fraud & Risk Tools Discoverability Banner Updated Options

The 'Remind Me Later' option on the Fraud and Risk Tools discoverability banner has been removed, leaving only the 'Learn more' and 'Dismiss' buttons.

**Testing instructions:**

1. Navigate to the WCPay Overview page: `/wp-admin/admin.php?page=wc-admin&path=%2Fpayments%2Foverview`
2. You should see the discoverability banner displayed at the top of the page with a 'Learn more' button and a 'Dismiss' button. It should look like the screenshot below.

![Screenshot on 2023-07-04 at 11_20_31](https://github.com/Automattic/woocommerce-payments/assets/60988591/6c9fc18e-b8e3-4dc7-b141-7a7535b28d35)

3. Navigate to any other page in the wp-admin, after that page loads, navigate back to the WCPay Overview page. The banner should display as it did before.
4. Click the 'Dismiss' button. The banner should disappear.
5. Navigate to any other page in the admin, after that page loads, navigate back to the WCPay Overview page. The banner should **not** render.

## Branding rollout: WooCommerce Payments -> WooPayments

WooCommerce Payments becomes WooPayments across the plugin

**Testing instructions:**
1. Navigate to WooCommerce -> Payments -> All payment methods. Check that all WooCommerce Payments mentions are changed to WooPayments.
2. Navigate to WooCommerce -> Payments -> WooPayments. Check that all occurrences of WooCommerce Payments are modified to WooPayments including logo. Click Advanced settings in the bottom of the page and check it too.
![image](https://github.com/Automattic/woocommerce-payments/assets/79862886/acf6f413-191f-48d2-89b0-95df39d88ca4)

3. Check that text in notices are also modified
![image](https://github.com/Automattic/woocommerce-payments/assets/79862886/7651144e-82db-472f-9ec2-b7b77ea2bb55)

## Dispute notice on order edit page

We add this notice under order detail, on order edit page, when there is a dispute for that order.

<img width="963" alt="image" src="https://github.com/Automattic/woocommerce-payments/assets/3147296/ecd51feb-d085-4aa1-bb55-179673ec8141">

Testing instructions
- Make sure you have WooCommerce 7.9+ installed and activated.
- Purchase a product using [dispute test card](https://stripe.com/docs/testing#disputes).
- View the order edit page and confirm the alert shows correct info and button links to dispute detail.