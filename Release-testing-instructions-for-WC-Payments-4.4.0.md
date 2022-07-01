# Test Stripe Link payment method in blocks

[Stripe Link](https://stripe.com/docs/payments/link/accept-a-payment) payment method was recently added in version [4.1.0](https://github.com/Automattic/woocommerce-payments/wiki/Release-testing-instructions-for-WC-Payments-4.1.0#test-stripe-link-payment-method)
The same functionality as on regular checkout is now implemented also for blocks.

**Testing instructions**
- Make sure that the classic checkout is not broken. This includes Stripe Link payment method.
- Install https://github.com/woocommerce/woocommerce-blocks plugin
- Create a new checkout page with it
- Retry all of the tests from the classic checkout within the checkout block (this includes also Stripe Link payment method) .

# Test Card Loader UI
Test that credit card loader element works as before and no changes observed in
 - Checkout
 - Blocks Checkout
 - Subscription Payment
 - Any other pages showing payment form.
 - On different [popular themes](https://storeleads.app/reports/woocommerce#themes)

# Test multicurrency subscription renewal, switch and re-subscribe ([related pull request](https://github.com/Automattic/woocommerce-payments/pull/4228))
This test requires WooCommerce Subscriptions installed and active, and Storefront theme.

##### Prerequisite - set up payments, subscription product, and multi-currency
1. Onboard WooCommerce Payments and install and activate WC Subscriptions. 
2. Publish a subscription product: 
  - Go to WooCommerce admin dashboard, click `Products > Add New` in sidebar.
  - Type a product name e.g. `Coffee Subscription`.
  - Scroll down to `Product data` box and select `Simple subscription` from `Product type` dropdown.
  - Enter a price e.g. `20` in `Subscription price ($)` field.
  - Select a renewal term, e.g. `every` `day`.
3. [Set up multi currency.](https://woocommerce.com/document/payments/currencies/multi-currency-setup/) Needs to be activated in Woo settings and WCPay, and a currency switcher displayed for customer on store front end.
  - In WooCommerce admin dashboard, go to `Payments > Settings`.
  - Click `Multi-currency` tab.
  - Click `Add currencies` and add one or more additional currencies, e.g. Yen, Euro etc.
  - Scroll down to `Store settings`.
  - Ensure `Add a currency switcher to the Storefront theme on breadcrumb section.`.
  - Click `Save changes`.

You should now have a subscription product in your store that shoppers can purchase in their chosen currency.

##### Test multicurrency subscription renewal
1. Complete prerequisite setup above.
1. Purchase a subscription in customer currency (not store default).
1. Go to subscription in admin dashboard.
1. Select action `Create pending renewal order`, click `Update`.
1. As customer, go to `My account`, click `Subscriptions`, scroll down to `Related orders`.
1. Click `Pay`. Confirm correct (customer) currency is displayed in checkout.

##### Test multicurrency subscription switch
1. Complete prerequisite setup above.
1. In `WooCommerce > Settings > Subscriptions`, enable both `Allow switching` options. (See below pic)
3. Set up subscription products that [subscriber can switch between (aka upgrade/downgrade)](https://woocommerce.com/document/subscriptions/switching-guide/). Easiest way is setting up a variable subscription product with 2 or more levels (e.g. `Basic | Pro` attribute). Can also switch between [grouped products](https://woocommerce.com/document/managing-products/#adding-a-grouped-product).
   - Click on `Products > Add new` in WooCommerce admin dashboard sidebar.
   - Type a product name e.g. `Coffee Subscription`.
   - Scroll down to `Product data` box and select `Variable subscription` from `Product type` dropdown.
   - Click `Attributes`.
   - Click `Add` next to `Custom product attribute` dropdown.
   - Type `Level` in `Name:` box.
   - Type `Basic | Regular | Pro` in `Value(s)` box. 
   - Check `Used for variations` checkbox.
   - Click `Save attributes`.
   - Click `Variations`.
   - Select `Create variations from all attributes` from dropdown and click `Go`. Click `OK` in `Are you sure…` modal to continue. Click `OK` in `3 variations added` modal.
   - Click disclosure triangle (on right) in first variation and add a price in `Subscription price ($)` field.
   - Repeat for all variations.
   - Click `Save changes`.
   - Scroll up to top of page and click `Publish` on right to publish the variable subscription product.
4. As shopper, subscribe to one of the variation products.
5. Go to `My account`, click `Subscriptions`.
7. Click switchable subscription to view details/options.
1. Click `Upgrade or Downgrade`. Select a variation to switch to and click `Switch subscription`. Confirm correct (customer) currency is displayed in checkout.

<img width="754" alt="Screen Shot 2022-06-14 at 11 15 26 AM" src="https://user-images.githubusercontent.com/4167300/173462568-b92c1669-c701-4a44-8f5b-f35df8be4c84.png">

##### Test multicurrency resubscribe
1. Complete prerequisite setup above.
1. Purchase a subscription in customer currency (not store default).
1. Go to subscription in admin dashboard.
1. Click `Cancel` for the subscription. Subscription should now be cancelled, so shopper can resubscribe.
1. As customer, go to `My account`, click `Subscriptions`
3. Click `Resubscribe`. Refer to [docs](https://woocommerce.com/document/subscriptions/resubscribe/) for details - resubscribing is a kind of renewal. 
4. Confirm correct (customer) currency is displayed in checkout.

# Dispute notification indicator and list table 

When a payment is disputed and needs a response, an notification indicator will now appear on the **Payments → Disputes** admin menu item and by default navigating to the disputes screen will list disputes which need a response. 

**Note:** There will be some data lagginess caused by server delays when testing the following flows, we'll attempt to improve this in a future release. 

**Testing instructions**

1. Purchase of any simple product through the frontend checkout flow using a disputed payment method. eg (card: `4000000000000259`)
1. Complete a second purchase using a different disputed payment method (card: `4000000000001976`)
1. Go to the WooCommerce admin dashboard.
1. Navigate to the **Payments** menu.

You should see a red bubble next to the **Payments → Disputes** submenu item indicating you have 2 disputed payments which need a response. 

<img width="188" alt="Screen Shot 2022-06-30 at 11 41 08 am" src="https://user-images.githubusercontent.com/8490476/176574427-74d223f1-6218-4b24-b4b4-7b0206f026d0.png">

1. Click on the **Disputes** menu item.

The the disputes list screen will be shown and only list disputes which need a response.

<img width="1868" alt="Screen Shot 2022-06-30 at 11 44 39 am" src="https://user-images.githubusercontent.com/8490476/176574904-8f68b3f8-a374-47c6-8ddf-d0f87ea838fd.png">

1. Click on one of the disputes.
2. Accept the dispute by clicking **Accept dispute**. When prompted click **Ok**.
3. Refresh the next page as it will still list the dispute you just accepted. 
   - _This is due to the server delays I mentioned._

The list table should now only list 1 dispute and the notification indicator in the menu navigation should now only reference **1** dispute.

<img width="1853" alt="Screen Shot 2022-06-30 at 11 52 53 am" src="https://user-images.githubusercontent.com/8490476/176575812-9e8cab91-04d6-4fd5-aa91-3e7fd6a3a054.png">

1. Follow the steps above to Accept the last remaining dispute.
   - _Remember to refresh the page after accepting the dispute._

The list table should now be empty and the notification indicator in the menu navigation should be gone.

<img width="1849" alt="Screen Shot 2022-06-30 at 11 56 48 am" src="https://user-images.githubusercontent.com/8490476/176576220-89c6e7b9-4271-4e3b-9f49-b1792301d747.png">

1. Now that there aren't any disputes which need a response, click on the **Payments → Disputes** menu item.

The user will will now be directed to a table that will all disputes (Won, lost, etc). 

<img width="1845" alt="Screen Shot 2022-06-30 at 12 02 29 pm" src="https://user-images.githubusercontent.com/8490476/176576867-27ed916b-67ff-4c6d-90f2-70a5727ea6f8.png">

# Authenticated server-controlled links handler

1. Navigate to `{your_site}/wp-admin/admin.php?wcpay-link-handler&type=invalid_type`
    - Make sure you're redirected to the overview page and an error notice is displayed
    ![image](https://user-images.githubusercontent.com/7714042/176971158-643c4d17-d0c8-4864-a7e8-f96e0072a66e.png)
2. Navigate to `{your_site}/wp-admin/admin.php?wcpay-link-handler&type=login_link`
    - Make sure you're redirected to Stripe's express dashboard
3. Open `{your_site}/wp-admin/admin.php?wcpay-link-handler&type=login_link` in an incognito tab
    - Check that you're prompted for the admin's credentials
    - Enter the credentials and make sure that you're redirected to the express dashboard
