See also [Critical flows](https://github.com/Automattic/woocommerce-payments/wiki/Critical-flows).

> [!important]
> We have renamed "deposit" to "payout" yet the screen captures below may show "payout" or "deposit" interchangeably.

> [!important]
> We are currently rolling out a new Payment Settings experience, which will be fully released in Woo 9.9. In the meantime, please follow [this guide](https://github.com/Automattic/woocommerce-payments/wiki/How-to-toggle-experimental-features-in-WooCommerce) to disable the `reactify-classic-payments-settings` flag BEFORE testing the critical flows.

## Reference

### Shopper
* Ensure you went through the ["Merchant store setup" section](#merchant-store-setup)
* Test the ["Regular checkout"](#regular-checkout) experience with shortcode checkout
* Test the ["Regular checkout"](#regular-checkout) experience with blocks checkout
* Test the ["Checkout with SCA card"](#checkout-with-sca-card) experience with shortcode checkout
* Test the ["Checkout with SCA card"](#checkout-with-sca-card) experience with blocks checkout
* Test the ["Checkout failures (with various cards)"](#checkout-failures-with-various-cards) experience with shortcode checkout
* Test the ["Checkout failures (with various cards)"](#checkout-failures-with-various-cards) experience with blocks checkout
* Test the ["Checkout & save payment method"](#checkout--save-payment-method) experience with shortcode checkout
* Test the ["Checkout & save payment method"](#checkout--save-payment-method) experience with blocks checkout
* Test the ["WooPay checkout"](#woopay-checkout) experience with shortcode checkout
* Test the ["WooPay checkout"](#woopay-checkout) experience with blocks checkout
* Test the ["Pay for order"](#pay-for-order) experience with blocks checkout
* Test the ["P24 checkout"](#p24-checkout) experience with blocks checkout
* Test the ["Bancontact checkout"](#bancontact-checkout) experience with blocks checkout
* Test the ["iDeal checkout"](#ideal-checkout) experience with shortcode checkout
* Test the ["Klarna checkout"](#klarna-checkout) experience with shortcode checkout
* Test the ["Klarna checkout"](#klarna-checkout) experience with blocks checkout
* Test the ["Affirm checkout"](#affirm-checkout) experience with shortcode checkout
* Test the ["Affirm checkout"](#affirm-checkout) experience with blocks checkout
* Test the ["Afterpay checkout"](#afterpay-checkout) experience with shortcode checkout
* Test the ["Afterpay checkout"](#afterpay-checkout) experience with blocks checkout
* Test the ["Toggle terms when saving payment methods"](#toggle-terms-when-saving-payment-methods) experience with shortcode checkout
* Test the ["Toggle terms when saving payment methods"](#toggle-terms-when-saving-payment-methods) experience with shortcode checkout
* Test the ["Subscription checkout with Link & payment method change"](#subscription-checkout-with-link--payment-method-change) experience with shortcode checkout
* Test the ["Subscription checkout with Link & payment method change"](#subscription-checkout-with-link--payment-method-change) experience with blocks checkout
* Test the ["Manage payment method with regular card"](#manage-payment-method-with-regular-card) experience
* Test the ["Delete payment method"](#delete-payment-method) experience
* Test the ["Manage payment method with 3DSv2 card"](#manage-payment-method-with-3dsv2-card) experience
* Test the ["Manage payment method with declined 3DSv2 card"](#manage-payment-method-with-declined-3dsv2-card) experience
* Test the ["$1M cart limit"](#1m-cart-limit) experience with shortcode checkout
* Test the ["$1M cart limit"](#1m-cart-limit) experience with blocks checkout

### Merchant
* [Open admin area as non-admin](#open-admin-area-as-non-admin)
* [Onboard via Payments Connect](#onboard-via-payments-connect)
* [Onboard via Payments Connect as a builder](#onboard-via-payments-connect-as-a-builder)
* [Onboard via WooCommerce setup wizard](#onboard-via-woocommerce-setup-wizard)
* [Onboard via WooCommerce Home Task List](#onboard-via-woocommerce-home-task-list)
* [Onboard via WooCommerce Payments Settings](#onboard-via-woocommerce-payments-settings)
* [Manual plugin installation and setup](#manual-plugin-installation)
* [Plugin update (via plugins page)](#plugin-update-via-plugins-page)
* [Manual capture](#manual-capture)
* [Full refund](#full-refund)
* [Partial refund](#partial-refund)
* [Refund failure](#refund-failure)
* [View account balances](#view-account-balances)
* [View transactions](#view-transactions)
* [Filter transactions](#filter-transactions)
* [Search transactions](#search-transactions)
* [Download transactions as CSV file](#download-transactions-as-csv-file)
* [View transaction details](#view-transaction-details)
* [View payouts](#view-payouts)
* [Dispute created notifications](#dispute-created-notifications)
* [Add order notes and update order status when disputes are created or closed](#add-order-notes-and-update-order-status-when-disputes-are-created-or-closed)
* [Save evidence](#save-evidence)
* [Winning dispute](#winning-dispute)
* [Losing dispute](#losing-dispute)
* [Transaction / Dispute / Payout details for large dataset](#transaction--dispute--payout-details-for-large-dataset)
* [Manual capture from Uncaptured tab in Transactions page](#manual-capture-from-uncaptured-tab-in-transactions-page)
* [Manual capture from payment details page](#manual-capture-from-payment-details-page)
* [View Uncaptured transactions in Transactions page](#view-uncaptured-transactions-in-transactions-page)


### WC Subscriptions integration: Shopper

* [Purchase subscription product](#purchase-subscription-product)
* [Purchaser free trial subscription](#purchaser-free-trial-subscription)
* [Purchase multiple subscriptions](#purchase-multiple-subscriptions)
* [Renew subscription](#renew-subscription)
* [Change payment method to new card](#change-subscription-payment-method-to-a-new-card)
* [Change payment method to saved card](#change-subscription-payment-method-to-saved-card)
* [Set default payment method](#set-default-payment-method)
* [Change default payment method](#change-default-payment-method)

### WC Subscriptions integration: Merchant

* [Renew subscription automatically](#renew-subscription-automatically)
* [Renew subscription manually](#renew-subscription-manually)

### Multi-currency: Merchant

* [Multi-currency: Set up](#multi-currency-set-up)
* [Multi-currency: Edit](#multi-currency-edit)
* [Multi-currency: Add widget](#multi-currency-set-up)
* [Multi-currency: Onboarding](#multi-currency-onboarding)
* [Multi-currency: Block Widget for Currency Switcher](#multi-currency-block-widget-for-currency-switcher)

### Multi-currency: Shopper

* [Multi-currency: Checkout as a guest shopper](#multi-currency-onboarding)
* [Multi-currency: Checkout as a logged-in shopper](#multi-currency-onboarding)

### Multi site flows
#### Set up multisite and install plugins
1. Add a new site to your multisite network following this guide: PbPjnJ-1x-p2.
    1. Please request a multi site to be created for you if you don't have access to `specialops` on JN.
2. Install the required plugins like WooCommerce and WooPayments at a network level.
    1. Go to the network dashboard by selecting `My Sites` -> `Network Admin` -> `Dashboard`.
       ![Markup 2022-01-31 at 15 00 50](https://user-images.githubusercontent.com/68396823/151774051-90450f6d-c82f-4b12-b41d-f0d22c58849c.png)
    2. From here, select the `Plugins` sub menu and upload the plugin zip to install a plugin at a network level.
       ![Markup 2022-01-31 at 15 04 38](https://user-images.githubusercontent.com/68396823/151774069-b7a08ea2-acec-41dd-857b-53a750b0542c.png)
    3. In the plugin listing page, you'll be able to see `Network` at the bottom of the plugin.
       ![Markup 2022-01-31 at 15 13 45](https://user-images.githubusercontent.com/68396823/151774089-b9be2a29-646c-4708-a910-ff734ae7cf0d.png)

#### Manual plugin installation
- Follow the [manual plugin installation steps](#manual-plugin-installation-and-setup) listed for the single site flow.

#### Plugin update (via plugins page)
- Create a new site and finish setup wizard using United States address as a store address _without_ checking WooPayments on Business Details step (You can also use an existing site if available).
- Install the latest stable version of WooPayments via WP-ADMIN -> Plugins page.
- Complete the WooPayments onboarding and KYC flow.
- Go to WP-ADMIN -> Plugins & click on **Upload Plugin** to upload the testing package.
- Click on **Replace current with uploaded** to update the installed version with the new one ([screenshot](https://github.com/Automattic/woocommerce-payments/assets/1161872/22dbc7ad-2151-4476-8540-0a10229cbd1f)).
- Confirm that the the plugin update is successful without any errors.
- Go to WooPayments pages and confirm that they are loading as expected.

#### Checkout with a normal credit card
- Follow the ["Regular checkout"](#regular-checkout) listed for the single site flow.

## Test checkout versions
### Merchant store setup
* Ensure that "Credit card / Debit card" is the only checked payment method in "WooCommerce > Payments > WooPayments > Payments accepted on checkout"
* The tests below test both "shortcode checkout" and "blocks checkout". Set up two separate pages to test with on your store. Add the checkout block from [WooCommerce Blocks](https://woocommerce.com/products/woocommerce-gutenberg-products-block) plugin.
    1. As a merchant, navigate to **Pages > Add new**.
    2. Add the Checkout block to the page.
    3. Make sure the Checkout block is rendered without any errors.
    4. Save the page.
    5. Go to the store page and add a product to your cart.
    6. Go to the newly created Checkout page.
    7. Make sure the newly created Checkout page is loaded without any errors.

<img width="450" alt="image" src="https://user-images.githubusercontent.com/13835680/125326039-247ce680-e331-11eb-8c0f-bf03c1d598cf.png">

<img width="450" alt="image" src="https://user-images.githubusercontent.com/13835680/125326400-889faa80-e331-11eb-85b4-3f0e78268a4b.png">


## Individual checkout version test scenarios
The individual scenarios below are each referenced in the ["Shopper" tests](#shopper) section above, as well as the smoke tests.

### Add credit card using other payment gateways
Expected outcome: Customers should be able to add credit cards to their account using other payment gateways without errors poping out (in Stripe's context)

Testing Instructions

- Have WooPayments installed and configured
- Have some other Credit Card Payment method installed and configured (e.g.: WC Stripe)
- Enable additional payment method in the WooPayments settings (e.g.: Klarna, or Afterpay, or Affirm, or P24, or any of the above)
- Log in as a customer
- Go to My account > Payment Methods
- Click on Add Payment Method
- Observe that "Credit card / debit card" should be the only WooPayments payment method displayed
  - Payment methods from other plugins (e.g.: WC Stripe) should still be available
  - Klarna, or Afterpay, or Affirm, or P24, or any of the WooPayments payment methods should not be displayed 
- Fill the other gateway Credit Card details
- Try to submit
- The error "Your card number is incomplete" should not show up

### Regular Checkout
* Add regular product to cart and go to checkout as a guest.
* Confirm that card fields are displayed.
* Fill the form with missing credit card fields, submit form, confirm errors are displayed.
* Fill the form with card number `4242424242424242`, future expiration date, and any CVC code, submit the form.
* Confirm order complete page is shown.
* As a merchant, under _WooCommerce > Orders_, confirm that the latest order was created successfully.
* Under transactions, confirm that the transaction details are recorded successfully.

### Checkout with SCA card
Follow the steps for regular checkout (above) but use one of the SCA cards: https://stripe.com/docs/testing#regulatory-cards. When placing the order an additional modal should be displayed to confirm card authorisation.

### Checkout failures (with various cards)

**Note:** When testing card failures, make sure you keep the errors under 10 failures in a lapse of 5 minutes. Passing this threshold results in the Card Testing Prevention flag being enabled for your account, which will prevent you from using test cards when testing other flows. This flag can be lifted, but it's simpler to avoid it.

Follow the steps for checkout with a normal card but using the following test cards:

| Card number      | Expected error message                                                          |
|------------------|---------------------------------------------------------------------------------|
| 4000000000000002 | Error: Your card was declined.                                                  |
| 4000000000009995 | Error: Your card has insufficient funds.                                        |
| 4000000000009987 | Error: Your card was declined.                                                  |
| 4000000000000069 | Error: Your card has expired.                                                   |
| 4000000000000127 | Error: Your card's security code is incorrect.                                  |
| 4000000000000119 | Error: An error occurred while processing your card. Try again in a little bit. |
| 4242424242424241 | Your card number is invalid.                                                    |

All the cards from the previous table except the last one (4242424242424241) should generate a failed order when checkout is submitted. To validate it:

* As a merchant, under _WooCommerce > Orders_, confirm that the latest order was created successfully, but has a `Failed` status.
* Open the order, confirm that in the _Order Notes_ there is a message that indicates that the payment failed and the reason for the failure (which should be the same that was displayed to the shopper during checkout).

### Checkout & save payment method
* As a merchant, go to the _Payments > Settings_ page, and make sure the "Enable payments via saved cards" setting is enabled.
* Add regular product to cart and go to checkout as a logged in user.
* Confirm that card fields are displayed.
* Fill the form with card number `4242424242424242`, future expiration date, and any CVC code.
* Check the "save payment method" option and checkout.
* Confirm order complete page is shown.
* As a merchant, under _WooCommerce > Orders_, confirm that the latest order was created successfully.
* Under transactions, confirm that the transaction details are recorded successfully.
* Back as a customer, add another item to cart and go to checkout to confirm that the saved payment method is displayed.
* Confirm you can successfully checkout with that saved payment method.

Repeat the instructions, but use a 3DS test card instead (please ensure to use the 3DS card for the saved payment method as well): `4000002500003155`.

### Pay for Order
* Add a product and go to the checkout page
* Pay with a declined card `4000000000000002` - the error should occur which is expected
* Navigate to _My account -> Orders_ and click _Pay_ button in _Actions_ column for the latest order
* Select 'Use a new payment method', fill the form but do not fill some of the inputs.
* Click on 'Pay for Order', check that you see the errors displayed.
* Fill out the form, check the box 'Save payment information to my account for future purchases.', click on 'Pay for Order', verify the order is placed.
* Check that the payment method has been saved, for example from _My Account > Payment Methods_.
* Set the order again to "Pending Payment" and test with a card that requires confirmation (`4000002500003155`).
* Test without saving the payment method.
* Repeat steps 1-6 but this time, pay with any non-card payment method (e.g.P24, EPS)

### Toggle terms when saving payment methods
* As a customer, add a subscription product to the cart and proceed the checkout page.
* Ensure that the legal mandate is present underneath the payment fields inside on the card page.
* Ensure the "save payment information to my account for future purchases" checkbox is not shown.
* Remove any subscription products from the cart and add a regular product.
* Proceed to the checkout and note that when the save payment checkbox is checked, the legal mandate appears.
* Confirm that this mandate disappears if the checkbox is unchecked.

<img width="827" alt="Screen Shot 2021-11-11 at 4 08 55 PM" src="https://user-images.githubusercontent.com/6216000/141284690-8b9494a2-5d39-41c4-9c62-4240410c7cb3.png">

### Subscription checkout with Link & payment method change
* Install and enable the Subscriptions plugin.
* Create a subscription product.
* Enable "Stripe Link" as a payment method
* Add the subscription product to the cart and continue with checkout.
* Purchase a subscription (using a different customer account as the test before) with Stripe Link.
* Go to _My account -> Subscriptions_ and find the subscription you just purchased. Click _View_
* On the opened details page, click _Change payment_
* Use a new card payment method and fill the form in with card number `4242424242424242`, future expiration date, and any CVC code.
* Click Change payment method and confirm that you are successfully redirected back to the subscription's details page
* Confirm that on the details page, in the _Payment_ row, you see the details of the card you just added
* Check ability to renew now on subscription.
* Change renewal date to be sooner if desired (min of 1 hour ahead) and confirm subscription automatically renews.


### Bancontact checkout
* Change store billing country to Belgium
* If EUR is your default currency, navigate to WooCommerce > Settings > General and change the currency to USD.
* If EUR is an enabled currency in your store, navigate to WooCommerce > Settings > Multi-Currency and remove EUR as a currency.
* Navigate to _Payments > Settings_.
* Click _Add payment method_, verify Bancontact is in the modal, along with its icon.
* Select Bancontact, a notice should appear stating that Euros are being added to your store. Click _Add selected_, then scroll to the bottom and click _Save changes_.
* Verify Bancontact and its logo are now in the _Payment methods_ area.
* Navigate to WooCommerce > Settings > Multi-Currency and verify EUR is now an enabled currency in your store.
* On the frontend, add an item to your cart, and go to checkout.
* Verify your currency *is not* EUR, payment method should show as _Credit card / debit card_ and when selecting _Use a new payment method_, Bancontact should not appear.
* Switch your currency to EUR, payment method should show as _Popular payment methods_ and when selecting _Use a new payment method_, Bancontact should appear.
* Select Bancontact.
* Complete checkout/place order.
* You will be taken to a Stripe test confirmation page, choose _Authorize test payment_.
* Once order is received, navigate to WooCommerce > Orders in the admin.
* Find your order and select it.
* Click _Refund_, and then increase a line item in your order to 1.
* Click _Refund via WooPayments_, verify your refund completed.
* Navigate to Payments > Transactions, you should see your _Payment_ and _Payment refund_ listed for your order, verify both have the Bancontact logo.
* Click on the Payment, then verify the _Payment method_ both at the top and bottom are correctly formatting (they will have default test info).
* Do the same for the Payment refund.
* Navigate to _Payments > Settings_, then click the trash can icon to delete Bancontact. Verify the name and the logo in the modal are correct, then click _Remove_, scroll to the bottom and _Save changes_.
* Verify Bancontact is no longer in the list of _Payment methods_.

### P24 checkout
* Change store billing country to Poland
* If Polish zloty is an enabled currency in your store, navigate to WooCommerce > Settings > Multi-Currency and remove PLN as a currency.
* Navigate to _Payments > Settings_.
* Click _Add payment method_, verify P24 is in the modal, along with its icon.
* Select P24, a notice should appear stating that PLN are being added to your store. Click _Add selected_, then scroll to the bottom and click _Save changes_.
* Verify PLN and its logo are now in the _Payment methods_ area.
* Navigate to WooCommerce > Settings > Multi-Currency and verify PLN is now an enabled currency in your store.
* On the frontend, add an item to your cart, and go to checkout.
* Verify your currency *is not* EUR or PLN, payment method should show as _Credit card / debit card_ and when selecting _Use a new payment method_, P24 should not appear.
* Switch your currency to EUR, payment method should show as _Popular payment methods_ and when selecting _Use a new payment method_, P24 should appear.
* Switch your currency to PLN, payment method should show as _Popular payment methods_ and when selecting _Use a new payment method_, P24 should appear.
* Select P24.
* Complete checkout/place order.
* You will be taken to a Stripe test confirmation page, choose _Authorize test payment_.
* Once order is received, navigate to WooCommerce > Orders in the admin.
* Find your order and select it.
* Click _Refund_, and then increase a line item in your order to 1.
* Click _Refund via WooPayments_, verify your refund completed.
* Navigate to Payments > Transactions, you should see your _Payment_ and _Payment refund_ listed for your order, verify both have the P24 logo.
* Click on the Payment, then verify the _Payment method_ both at the top and bottom are correctly formatting (they will have default test info).
* Do the same for the Payment refund.
* Navigate to _Payments > Settings_, then click the trash can icon to delete P24. Verify the name and the logo in the modal are correct, then click _Remove_, scroll to the bottom and _Save changes_.
* Verify P24 is no longer in the list of _Payment methods_.

### iDeal checkout
* Change store billing country to the Netherlands
* If EUR is an enabled currency in your store, navigate to _WooCommerce > Settings > Multi-Currency_ and remove EUR as a currency.
* Navigate to _Payments > Settings_.
* Click _Add payment method_, verify iDEAL is in the modal, along with its icon.
* Select iDEAL, a notice should appear stating that EUR are being added to your store. Click _Add selected_, then scroll to the bottom and click _Save changes_.
* Verify iDEAL and its logo are now in the _Payment methods_ area.
* Navigate to WooCommerce > Settings > Multi-Currency and verify EUR is now an enabled currency in your store.
* On the frontend, add an item to your cart, and go to checkout.
* Verify your currency *is not* EUR, payment method should show as _Credit card / debit card_ and when selecting _Use a new payment method_, iDEAL should not appear.
* Switch your currency to EUR, payment method should show as _Popular payment methods_ and when selecting _Use a new payment method_, iDEAL should appear.
* Select iDEAL.
* Complete checkout/place order.
* You will be taken to a Stripe test confirmation page, choose _Authorize test payment_.
* Once order is received, navigate to _WooCommerce > Orders_ in the admin.
* Find your order and select it.
* Click _Refund_, and then increase a line item in your order to 1.
* Click _Refund via WooPayments_, verify your refund completed.
* Navigate to Payments > Transactions, you should see your _Payment_ and _Payment refund_ listed for your order, verify both have the iDEAL logo.
* Click on the Payment, then verify the _Payment method_ both at the top and bottom are correctly formatting (they will have default test info).
* Do the same for the Payment refund.
* Navigate to _Payments > Settings_, then de-select the checkbox to delete iDEAL. Verify the name and the logo in the modal are correct, then click _Remove_, scroll to the bottom and _Save changes_.
* Verify iDEAL is no longer in the list of _Payment methods_.

### Klarna checkout
As a merchant, ensure "Klarna" is enabled in the WooPayments settings, at _Payments > Settings_ in the "Buy now, pay later" section.
If you onboarded on Stripe with a US-based account, you can follow the instructions below. If the account you onboarded with is not US-based, you'll need to change billing country/currency accordingly.
* On the frontend, add an item to your cart, and go to checkout.
  * Ensure that the presentment currency is "USD" via the currency widget (in case of multi-currency sites) or via _WooCommerce > Settings > General_, "Currency" section (in case of single currency site)
* Enter a US-based billing address
* Verify "Klarna" and its logo are now in the _Payment methods_ area
* Select "Klarna" from the list of available payment methods
* Click "Place order"
* You'll be redirected to the Klarna testing page
* Select "Pay now in full with card"
* Pay with Klarna. You'll be redirected back to the merchant's site.
* As a merchant, navigate to _WooCommerce > Orders_.
* Find your order and select it.
* On the order page, ensure the order details states "Payment via Klarna" under the order number.
* On the order page, click the "Refund" button.
* Increase the item quantity to 1 for the item to be refunded
* Click the "Refund _{amount}_ via WooPayments (Klarna)", verify the refund completed.
* Navigate to _Payments > Transactions_, you should see your payment and payment refund listed for the order. Verify both have the Klarna logo.
* Navigate to _Payments > Settings_, then de-select the checkbox to delete Klarna. Verify the name and the logo in the modal are correct, then click _Remove_, scroll to the bottom and _Save changes_.
* Verify Klarna is no longer in the list of Payment methods at checkout.

### Affirm checkout
As a merchant, ensure "Affirm" is enabled in the WooPayments settings, at _Payments > Settings_ in the "Buy now, pay later" section.
If you onboarded on Stripe with a US-based account, you can follow the instructions below. If the account you onboarded with is not US-based, you'll need to change billing country/currency accordingly.
* On the frontend, add at least $50 worth of items to your cart, and go to checkout.
    * Ensure that the presentment currency is "USD" via the currency widget (in case of multi-currency sites) or via _WooCommerce > Settings > General_, "Currency" section (in case of single currency site)
* Enter a US-based billing address
* Verify "Affirm" and its logo are now in the _Payment methods_ area
* Select "Affirm" from the list of available payment methods
* Click "Place order"
* You'll be redirected to the Affirm testing page
* Click "Authorize test payment". You'll be redirected back to the merchant's site.
* As a merchant, navigate to _WooCommerce > Orders_.
* Find your order and select it.
* On the order page, ensure the order details states "Payment via Affirm" under the order number.
* On the order page, click the "Refund" button.
* Increase the item quantity to 1 for the item to be refunded
* Click the "Refund _{amount}_ via WooPayments (Affirm)", verify the refund completed.
* Navigate to _Payments > Transactions_, you should see your payment and payment refund listed for the order. Verify both have the Affirm logo.
* Navigate to _Payments > Settings_, then de-select the checkbox to delete Affirm. Verify the name and the logo in the modal are correct, then click _Remove_, scroll to the bottom and _Save changes_.
* Verify Affirm is no longer in the list of Payment methods at checkout.

### Afterpay checkout
As a merchant, ensure "Afterpay" is enabled in the WooPayments settings, at _Payments > Settings_ in the "Buy now, pay later" section.
If you onboarded on Stripe with a US-based account, you can follow the instructions below. If the account you onboarded with is not US-based, you'll need to change billing country/currency accordingly.
* On the frontend, add an item to your cart, and go to checkout.
    * Ensure that the presentment currency is "USD" via the currency widget (in case of multi-currency sites) or via _WooCommerce > Settings > General_, "Currency" section (in case of single currency site)
* Enter a US-based billing address
* Verify "Afterpay" and its logo are now in the _Payment methods_ area
* Select "Afterpay" from the list of available payment methods
* Click "Place order"
* You'll be redirected to the Afterpay testing page
* Click "Authorize test payment". You'll be redirected back to the merchant's site.
* As a merchant, navigate to _WooCommerce > Orders_.
* Find your order and select it.
* On the order page, ensure the order details states "Payment via Afterpay" under the order number.
* On the order page, click the "Refund" button.
* Increase the item quantity to 1 for the item to be refunded
* Click the "Refund _{amount}_ via WooPayments (Afterpay)", verify the refund completed.
* Navigate to _Payments > Transactions_, you should see your payment and payment refund listed for the order. Verify both have the Afterpay logo.
* Navigate to _Payments > Settings_, then click the trash can icon to delete Afterpay. Verify the name and the logo in the modal are correct, then click _Remove_, scroll to the bottom and _Save changes_.
* Verify Afterpay is no longer in the list of Payment methods at checkout.

### $1M cart limit
* As a customer, add sufficient products to the cart to go beyond the $1,000,000.00 USD (or 1.000.000,00 EUR) cart amount
* Go to the checkout page
* An error message should appear below the selected WooPayments payment method that tells the customer to lower the cart amount

<img width="1350" alt="Screenshot 2024-06-25 at 5 56 25 PM" src="https://github.com/Automattic/woocommerce-payments/assets/273592/9f8a367f-36f6-4bb1-9123-8019e8793968">
<img width="523" alt="Screenshot 2024-06-25 at 5 57 09 PM" src="https://github.com/Automattic/woocommerce-payments/assets/273592/9a47e6b2-c033-4090-a9a6-9c1890d5a882">

### WooPay checkout
#### Requirements
- Merchant account must be US-based
- WooPay must be enabled at checkout (Via _WooCommerce > WooPayments Settings > Express checkouts_)
  ![2023-08-18 14 10 31](https://github.com/Automattic/woocommerce-payments/assets/273592/c071d9b1-cace-473c-8483-110c0523a361)
- WooPay must be enabled on the product page (Via _WooCommerce > WooPayments Settings > Express checkouts > WooPay > "Customize"_)
  ![Screenshot 2023-08-18 at 2 13 48 PM](https://github.com/Automattic/woocommerce-payments/assets/273592/3e33f25f-dfcc-472a-8127-925b0842691a)

#### Create an account via WooPay login form
- As a customer, navigate to a product page for a product (any kind of product should work: simple, variable, virtual, subscription)
- Click "Buy with WooPay" next to the "Add to cart" CTA
- Customer should be redirected to the WooPay checkout page and presented with a login form. Note: If you click the button very quickly after page load you will get the OTP modal to complete the email and OTP steps and then get redirected.
- Enter a new email address into the "sign up" email field, click "Continue"
  ![Screenshot 2023-10-05 at 9 13 50 PM](https://github.com/Automattic/woocommerce-payments/assets/68524302/39afa798-b91b-4fae-966e-be50f605e4a1)
- Enter a valid phone number, click "verify your account"
- Enter the OTP code you received on the phone number previously entered
- The full checkout form should now load
- Fill in the details for the shipping address, card details
- Click "Place order"
- You should be redirected to the "Order success" page on the merchant's site
  ![Screenshot 2023-08-18 at 2 26 46 PM](https://github.com/Automattic/woocommerce-payments/assets/273592/884927f0-e7cf-4967-bf62-1c49ff0106a1)
- Add a new product to the cart
- Go to the checkout page
- Enter the email address you previously entered on the "Email" field on checkout
- You should be prompted to log into WooPay (or be redirected directly to checkout, based on your browser's settings)
- Once landed on WooPay you should have the payment method/shipping address you used previously
- Click "Place order"
- You should be redirected to the "Order success" page on the merchant's site

#### Create WooPay account via the `Save my info` opt-in
- As a shopper go to the merchant site
- Add a non-subscription product to your cart
- Go to the blocks checkout page
- Use an email that is not associated with a WooPay account (this can be done by adding +<date and time> before @ e.g. emails sent to both john@example.com and john+25oct2022@example.com will be delivered to the same inbox)
- Use a US address
- Use a real phone to receive the OTP via sms or a site that allows you to receive sms via a phone number
- Check the `Save my information for a faster and secure checkout` option
![image](https://github.com/user-attachments/assets/db61b3b2-f048-40a3-a6ec-d92ce4f80c77)
- Complete the merchant's site checkout by clicking the "Place Order" button.
- Go to https://pay.woo.com/account
- Fill the email address with the email you used to create the account
- Click continue
- Make sure you can see the OTP field

![image](https://github.com/user-attachments/assets/bbe8cefa-bba3-4baa-8e2d-4d7a79803b44)
- Repeat the test from the beginning but this time use to the shortcode/classic checkout page instead
- Repeat the test with a subscription product


### Manage payment method with regular card
* As a Shopper navigate to _My account -> Payment methods_ and click _Add payment method_ button.
* Fill the form in with card number `4242424242424242`, future expiration date, and any CVC code.
* Click _Add payment method_ button.
* Observe _Payment method successfully added._ success message.
* Observe the payment method listed on the payment methods page: ![](![SuZZsx2JMH.png](https://user-images.githubusercontent.com/1527164/188526572-baeffaec-0a9b-45c6-86c8-428f75c97ac2.png))
* Use the newly saved payment method to purchase a simple product

### Delete payment method
* After a payment method being added in 'Add new payment method', note the 'Delete' button located on the right side of the payment method entry.
* Click the 'Delete' button.
* Observe 'Payment method deleted.' success message.
* Observe the payment method is not listed anymore: ![](![1ZfoqvNcFF.png](https://user-images.githubusercontent.com/1527164/188526574-88210f9e-7fcb-4fab-a710-de94bcd5b904.png))

### Manage payment method with 3DSv2 card
* As a Shopper navigate to _My account -> Payment methods_ and click _Add payment method_ button.
* Fill the form in with card number `4000000000003220`, future expiration date, and any CVC code
* Click _Add payment method_ button
* Observe the 3DS authentication pop-up modal appears correctly
* Fail the authentication and confirm that the user sees the error notice `We are unable to authenticate your payment method. Please choose a different payment method and try again.`
* Click _Add payment method_ button once more and confirm that the authentication pop-up modal appears as expected
* Complete the authentication
* Observe _Payment method successfully added._ success message.
* Observe the payment method listed on the payment methods page.
* Use the newly saved payment method to purchase a simple product

### Manage payment method with declined 3DSv2 card
* Click _Add payment method_ button on the payment methods page
* Fill the form in with card number `4000000000000002 `, future expiration date, and any CVC code
* Confirm the error notice `Error: Your card was declined.` is displayed.



## Checkout with Payment Request

> Payment Request without the live account can only be tested with Chrome browser and its **Payment Request Button** feature.

1. Enable **Payment Request** under **Payment > Settings** page and save settings.
   ![Payment Request settings](![_zRYyA57dE.png](https://user-images.githubusercontent.com/1527164/188526577-66f7ac85-0218-40cb-8103-c0a4722023f3.png))
2. Ensure that the store is accessible via public HTTPS URL (e.g. with Jurassic Ninja).
3. Add a real valid credit card to [Chrome Payment settings](chrome://settings/payments). Test card used to work but no longer. See https://github.com/Automattic/woocommerce-payments/issues/4092.

> **Note:** "Payment Request" option ( Apple Pay, Google Pay, etc. ) will be disabled for subscriptions with free trial if the product isn't virtual or downloadable. This is a limitation of checkout flow and not an issue.

## Test add a new payment method to an existing subscription

**Expected outcome:**
I am able to successfully change a subscription's payment method via My Account.

Testing instructions

Make sure that Manual Renewal Payments is disabled

* As a Merchant, ensure the WooCommerce Subscriptions plugin is installed.
* As a Shopper, purchase any subscription product.
* Navigate to **My account → Subscriptions** and open the newly created subscription entry.
* Observe 3 buttons for “Actions”. Click “Change payment” button.
* In the second block, select “Use a new payment method” option.
* Provide `5555555555554444` as the test card number, future expiration date, and a CVC code.
* Click the “Change payment method” button.
* Ensure the payment method is updated successfully.

## Shipping cost changes when switching shipping methods

Testing instructions

First of all you'll need at least two shipping methods for at least one shipping zone.

* Go to WooCommerce > Settings > Shipping.
* Click "Locations not covered by your other zones".
* Click "Add shipping method" -> Select "Flat rate" in dropdown then click "Add shipping method".
* Click "Add shipping method" -> Select "Free shipping" in dropdown then click "Add shipping method".
* Mouse over "Flat rate" then click "Edit". set "Cost" to 20. Click "Save changes".
* Create a simple product. Set price to 20.
* Go to the product's page.
* Click "Buy now" button
* "Shipping" should cost $0 so far. Total should be $20.
* Enter/chose a shipping address.
* Notice "Shipping" costs $20 now. Total should be $40.
* In Shipping Method, chose "Free shipping"
* Shipping now should costs $0. Total should be $20.

## Stripe Link
#### Expected outcome
Ability to save payment information to Stripe Link and use it for the checkout.

#### Testing instructions
* Navigate to _Payments > Settings_
* Check the _Link by Stripe_ checkbox in the _Express checkouts_ section
* If the previous step is not possible and there's a message on the checkbox stating _To enable Link by Stripe, you must first disable WooPay_, then uncheck the WooPay payment method and try to check _Link by Stripe_ again
* Save changes
* Set store currency to USD (_Merchant site -> My account -> Account details -> Default currency_)
* Add any product to the cart and proceed to the checkout
* Before continuing with the next steps, ensure that the email input field on the checkout page is not filled out with the email that exists on the Stripe Link. Refresh the page if any changes were made to accomplish this
* On the checkout page, confirm that the Stripe Link button is visible in the email input field


<img width="355" alt="image" src="https://user-images.githubusercontent.com/22319444/232046031-2500205a-3d6a-4015-a358-3a40fb0f95e8.png">

* In case page loading ended up with the email input field being filled out with an email address, click the Stripe Link button and confirm, that the _Save your information to pay faster with Link_ is shown as part of the Stripe Payment Element.

<img width="239" alt="image" src="https://user-images.githubusercontent.com/22319444/232049144-1cf8b31f-ea67-478f-abbc-a0ab335713b2.png">

* In case page loading ended up with the email input field being empty, type any email that doesn't exist in the Stripe Link system and confirm that the checkbox from the screenshot above is successfully displayed as part of the Stripe Payment Element.
* After providing all the informations, click _Place order_ and confirm that the checkout finished successfully.

* Add a new product to the cart and go to the checkout page
* Type in the email address that was previously saved to the Stripe Link account
* Confirm that the Stripe autofill authentication modal appeared
  <img width="437" alt="image" src="https://user-images.githubusercontent.com/22319444/232052955-74fdfb1f-d152-4cb5-9db9-356c8467e906.png">


* Enter `000000` and confirm, that the autofill modal now lists the address that was saved in the previous testing steps
  <img width="433" alt="image" src="https://user-images.githubusercontent.com/22319444/232052752-48d3e0df-2aad-4503-8e95-43e816bb8fc5.png">


* Confirm that all the billing fields (First Name, Last Name, Address Line 1, Address Line 2, City, State, Postcode and Country) are populated successfully from the saved Stripe Link account
* Type in a phone number
* When opening Card gateway, confirm that it's replaced with the Stripe Link element that refers to the card that was saved in the previous steps
  <img width="231" alt="image" src="https://user-images.githubusercontent.com/22319444/232052005-540a71aa-86ca-40fd-8570-aba19549a02f.png">

* Click _Place order_ and confirm that the checkout ended up with a success
* Navigate to WooCommerce -> Orders, find the order you've just made and confirm that it's in the _Processing_ status
  <img width="1563" alt="image" src="https://user-images.githubusercontent.com/22319444/232053474-2c237a98-b201-4d3a-a8bc-741820ce6de5.png">



## Stripe Link - Checkout with Blocks
Perform all the steps as for the classic checkout described above (except the note below), in the same sequence. Instead of classic checkout, create a Blocks checkout page and use it for the checkout.

> Note: For the blocks checkout, the Stripe Link button will appear only after the Payment Element radio button is clicked and the element is opened.
<img width="389" alt="image" src="https://user-images.githubusercontent.com/22319444/232053941-d8b5ffdc-7df0-44da-a3bb-44a0280eee12.png">


### Checkout from Product Page

1. Go to product page and select product options (quantity and other params if required by product).
2. Click Pay now button.
3. Pick saved card from Chrome payment UI.
4. Order should be completed successfully.

### Checkout from the Cart

1. Add several products to cart and go the cart page.
2. Adjust cart settings if needed.
3. Click Pay now button.
4. Pick saved card from Chrome payment UI.
5. Order should be completed successfully.

### Checkout with 3DS card

1. Set-up Payment Request as described above.
2. Add a 3DS test card like 4000002500003155 to [Chrome Payment settings](chrome://settings/payments). Any cardholder name, valid expiration date and any CVV will work.
3. Try to pay with that card using the Payment Request button.
4. Order should be completed successfully.

## Open admin area as non-admin

1. Open an incognito window
2. As a Merchant go to wp-admin > Users > Add new user
3. Create a new user with the editor role
4. Log to wp-admin using the newly created user credentials
5. Make sure no error shows up
6. Keep this tab open and execute again steps 3 and 4 while doing the [onboarding](#onboard-via-woocommerce-setup-wizard) as an admin on another tab/browser repeat again after onboarding

## Onboard via Payments Connect

1. Create _a fresh site_ with WooCommerce and the WCPay Dev Tools plugin ([link to latest zip](https://github.com/Automattic/woocommerce-payments-dev-tools-ci/releases/latest/download/woocommerce-payments-dev-tools-trunk.zip)) - (here is a [direct Jurassic Ninja create link](https://jurassic.ninja/create/?shortlived&nojetpack&woocommerce&woocommerce-payments-dev-tools)). Go to the site's WordPress admin dashboard.
1. Make sure the WCPay Dev Tools plugin is activated and that `dev mode` is enabled when clicking on the WCPay Dev main menu item:
![LZZ9k7.png](https://github.com/user-attachments/assets/6a0094ca-72ba-4cb1-9a71-a96433d55d43)
1. Click on the "WooCommerce" main menu item and you will be redirected to the WooCommerce setup wizard. Click on the "Skip guided setup" link:
![skip-guided-setup.png](https://github.com/user-attachments/assets/b45a47dd-aa43-4e7b-b241-644194f8d6dc)
1. Choose "United States" as your business location (the region doesn't matter) and click on "Go to my store":
![ReHN2w.png](https://github.com/user-attachments/assets/e612c231-83de-4396-8531-d63d0054e2b5)
1. Go to **Plugins > Add New** on your WordPress site. Click on **Upload plugin** and upload the current WooPayments testing plugin .zip file. Activate the installed WooPayments plugin.
1. Click on the **Payments** menu item to go to the **Payments Connect** page. Make sure you see a notice that "Sandbox mode is enabled, only test accounts will be created."
1. Click on the **Connect your store** button, and you should be asked to connect your site to your WordPress.com account (you may need to login and/or create a WordPress.com account):
![Jetpack popup](https://github.com/user-attachments/assets/d118e29d-98de-4032-9cd2-66f83d751a22)
1. Once you approved your site WPCOM connection, you will be redirected to the WooPayments setup wizard:
![Onboarding Wizard.png](https://github.com/user-attachments/assets/f6c216fb-3224-4c14-abce-3db6772eac5b)
1. You should now see the step asking for business details, such as country, business type and business industry. Some fields might be prefilled. Fill in all the fields and make sure that for the business legal structure field (labeled **What type of legal entity is your business?**) you choose the **Individual** select option. You should also see the wizard asking for an estimated annual ecommerce revenue and timeline for taking your store live. Choose the **Less than 250k** option for the select field labeled with **What is your estimated annual ecommerce revenue (USD)?**, and **Within 1 month** for the select field labeled with **What is the estimated timeline for taking your store live?**. Click on **Continue**.
![Onboarding Wizard - final step](https://github.com/user-attachments/assets/d1292ceb-252a-4ff0-8639-5496eb31b055)
1. You should see a loading and then the following screen:
![stripe kyc - initial](https://github.com/user-attachments/assets/7ec9a675-71cd-424a-b29f-1e4e67b15a69)
1. Click `Add Information`. A pop-up should appear. Enter the test phone number, an email address, and then use the test 2FA code. After clicking continue, the pop-up will close and you should see a screen similar to the following as part of the WooPayments onboarding:
![stripe kyc - personal step](https://github.com/user-attachments/assets/7144ec90-8131-4c93-bddd-a08e7cfd0334)
1. Click `X` in the top right corner to exit the onboarding early.
1. You will be redirected to the **Payments Connect** page. Click on "Finish business details verifications" and you will be redirected to the onboarding page again:
![connect page - finish verifications](https://github.com/user-attachments/assets/dcce9892-af16-464b-b032-bce8070653b7)
1. Complete the onboarding by entering the details (legal name, email, and date of birth).
1. Click on **Continue**, and you will be taken _directly_ to the last step of the Stripe KYC with an **Agree and submit** button. You _should not be required_ to provide bank account details or other documents, even if on "Payout details" it might say "Information required" for the bank account.
1. Click on the **Agree and submit** button, and you will see "Thanks for adding information to set up your account..." notice and then in a few seconds get redirected to the **Payments > Overview** page (with the menu 'Payments' active).
1. You will see a popup window asking you if you want to setup payments and payouts or just enable payments. Click on "Start selling" and the popup window will close:
![overview - ready to sell modal.png](https://github.com/user-attachments/assets/9994694f-3b72-4e46-b706-b21c9d89461d)
1. Go to the **Account details** page section and make sure that **Payments** are **enabled**. Click on the "Update" button from the Stripe notification banner embedded component:
![overview - setup deposits.png](https://github.com/user-attachments/assets/4432c263-0b5c-4a17-9ed1-7bd5312adf33)
1. Provide all the details asked during the Stripe KYC, such as full address, phone number, social security number, test bank account, etc. On the last step, wait for all verifications to finish (they have "Verifying" loading badges) and then click the "Confirm" button.
1. Refresh the Payments > Overview page using the notice below:
![image](https://github.com/user-attachments/assets/3f107fc5-28ad-4eed-97aa-29967520e953)
1. Check that both Payments and Payouts are enabled. Please note that it may take around 30 seconds to a minute for platform webhooks to arrive at your test store; in that case, you need to wait and refresh the page.
![overview - complete.png](https://github.com/user-attachments/assets/776b055d-619b-4319-bcda-3cc3459695e7)

## Onboard via Payments Connect as a builder

1. Create _a fresh site_ with just WooCommerce, **NOT also the WCPay Dev Tools plugin** - (here is a [direct Jurassic Ninja create link](https://jurassic.ninja/create/?shortlived&nojetpack&woocommerce)). Go to the site's WordPress admin dashboard.
1. Click on the "WooCommerce" main menu item, and you will be redirected to the WooCommerce setup wizard. Click on the "Skip guided setup" link:
![skip-guided-setup.png](https://github.com/user-attachments/assets/e73b12fd-165d-4dd4-b5a3-8c8d69711f3c)
1. Choose "United States" as your business location (the US state doesn't matter) and click on "Go to my store":
![ReHN2w.png](https://github.com/user-attachments/assets/e612c231-83de-4396-8531-d63d0054e2b5)
1. Go to **Plugins > Add New** on your WordPress site. Click on **Upload plugin** and upload the current WooPayments testing plugin .zip file. Activate the installed WooPayments plugin.
1. Click on the **Payments** menu item to go to the **Payments Connect** page. Make sure you **do not** see a notice that "Sandbox mode is enabled, only test accounts will be created."
1. Click on the **I'm setting up a store for someone else** section and then click the **Enable sandbox mode** button.
![connect page - enable sandbox mode.png](https://github.com/user-attachments/assets/5ffdea3d-3494-4305-95b8-5057888a8a43)
1. A full-screen loading screen will open, and you will need to wait a couple of seconds (30 seconds max):
![connect page - sandbox mode in progress.png](https://github.com/user-attachments/assets/816c19c3-f981-4c03-9ac2-5213cc483e55)
1. You will be redirected to the **Payments > Overview** page. Go to the **Account details** page section and make sure that **Payments** and **Payouts** are **enabled**
![overview page - payments enabled](https://github.com/user-attachments/assets/2382188b-c775-4f42-a80a-e8d8ae3926a2)
1. There should be a notice at the top of the page about the account being in sandbox mode. Click the "activate your WooPayments account" link in the notice. It will open a popup titled "Activate payments on your store"; click the "Activate payments" button:
![overview page - sandbox mode notice.png](https://github.com/user-attachments/assets/41e919ed-3143-4dc9-b98e-05e9ed2cba60)
![overview page - activate payments modal.png](https://github.com/user-attachments/assets/3cedc8f1-17d4-4b36-8d54-7d8ec4facdee)
1. You should be redirected to the WooPayments onboarding wizard.
![onboarding wizard - initial.png](https://github.com/user-attachments/assets/cc292193-b762-402f-b900-eb13dd577a5c)
1. Select "Company" for the "What type of legal entity is your business?" field and "Sole proprietorship" for the "What category of legal entity identify your business?" field. Finish the wizard and choose any value for the rest of the fields.
![onboarding wizard - company.png](https://github.com/user-attachments/assets/ba30f937-215a-4f02-a23f-3f0b358b6433)
1. You should see a loading and then the following screen:
![stripe kyc - initial](https://github.com/user-attachments/assets/e4b52aa8-bc97-498d-96e0-eeeb3b2aab30)
1. Click "Add information". The pop-up that appeared should not contain test mode indicator. Close popup and click "X":
![stripe kyc - otp popup](https://github.com/user-attachments/assets/0e6e28f3-6aac-4bfe-b103-9919d18eb6ac).
1. You should be taken back to your site's Payments Connect page with a notice saying "Please complete your WooPayments setup to process payments."
![connect page - finish verifications](https://github.com/user-attachments/assets/9457a186-53aa-46b9-85d3-dfdf6047211b)
1. Click on the "Finish business details verifications" button, and you should be taken to the embedded KYC again, with no "Test mode" badge in the popup.
1. Close the popup and click "X" again, and you should be again taken back to your site's Payments Connect page with a notice saying "Please complete your WooPayments setup to process payments."
1. Click on the "Reset account link" and you will be presented with a modal titled "Reset account". Click on the "Yes, reset account" button.
![connect page - reset account.png](https://github.com/user-attachments/assets/1003cc3a-f6d4-4231-8705-9ee48b7809fd)
![connect page - reset account modal.png](https://github.com/user-attachments/assets/a16f2c6c-efa3-494f-99c5-eb344d8d0a58)
1. You should be taken to the Payments Connect page with no notices and with both sections present: the main one with the "Verify business details" button and the "I'm setting up a store for someone else" collapsed section. There may be a promo section between the two.
![connect page](https://github.com/user-attachments/assets/c7462e1c-d980-4035-bcaf-e6c929a71d7f)
1. Click on the "Verify business details" button, and you will be directed to the WooPayments onboarding wizard.

## Onboard via WooCommerce setup wizard

_Note: this flow downloads and installs the latest plugin version from WordPress.org._

1. Create _a fresh site_ with WooCommerce and the WCPay Dev Tools plugin ([link to latest zip](https://github.com/Automattic/woocommerce-payments-dev-tools-ci/releases/latest/download/woocommerce-payments-dev-tools-trunk.zip)) - (here is a [direct Jurassic Ninja create link](https://jurassic.ninja/create/?shortlived&nojetpack&woocommerce&woocommerce-payments-dev-tools)). Go to the site's WordPress admin dashboard.
1. Make sure the WCPay Dev Tools plugin is activated and that `dev mode` is enabled when clicking on the WCPay Dev main menu item:
![LZZ9k7.png](https://github.com/user-attachments/assets/6a0094ca-72ba-4cb1-9a71-a96433d55d43)
1. Click on the "WooCommerce" main menu item and you will be redirected to the WooCommerce setup wizard:
![setup-my-store.png](https://github.com/user-attachments/assets/ed24e763-eb35-42f4-a72c-f14003798151)
1. Click on "Set up my store" and then click on "Continue" to the next step.
1. On the "Tell us a bit about your store" step, fill in the required information and _make sure_ you select "United States" for the "WHERE IS YOUR STORE LOCATED?" field (the specific US state doesn't matter):
![tell-us-about-your-store.png](https://github.com/user-attachments/assets/ccd5024f-a07d-4906-b8db-664201c66594)
1. Click "Continue" to proceed to the next step: "Get a boost with our free features". Make sure WooPayments is checked in the list (it should be checked by default):
![OJshyC.png](https://github.com/user-attachments/assets/590c1882-4783-4828-99e4-1fc40a5d9dd7)
1. Click on "Continue" to install all the recommended extensions, including WooPayments.
1. When presented with/redirected to the screen to connect your store to your WordPress.com account, approve the connection (you may need to login and/or create a WordPress.com account):
![jetpack-popup.png](https://github.com/user-attachments/assets/96995181-3996-4aec-bf79-4a78a2240857)
1. You should be redirected back to your store's WooCommerce > Home page. Click on the "Get paid with WooPayments" task (it may have a discount badge attached):
![ncV205.png](https://github.com/user-attachments/assets/d9acb25d-46cf-4d92-8947-c8d947945244)
1. You should be redirected to the onboarding wizard. Click on the "Verify business details" button to open the WooPayments onboarding wizard. The "Business location" should be "United States".
![onboarding wizard - business location.png](https://github.com/user-attachments/assets/8b99b853-a2e9-4a7a-a619-39589c5b7688)
1. Complete the WooPayments onboarding wizard by selecting any option you want for the requested fields, and you will be redirected to the Stripe embedded KYC flow.
![stripe embedded kyc - initial.png](https://github.com/user-attachments/assets/91669bb2-901c-4609-9c04-00c791c617b2)
1. You should see a "Test mode" badge. Use test data helpers (where available) and complete the Stripe KYC.
![stripe embedded kyc - otp popup test.png](https://github.com/user-attachments/assets/1d7a78ef-8a91-41db-a9bb-ce2b1401b0c0)
1. After the Stripe KYC flow completion, you should be redirected back to your site's **Payments > Overview** page. Depending on the information you've provided, you may see a modal titled "You're ready to sell" - click on "Start selling":
![overview - ready to sell modal.png](https://github.com/user-attachments/assets/976743cb-a08e-4219-b840-01342493f34f)
1. Confirm the account is created and its status displayed: (payments and payouts may show as enabled instead of pending verification - see p1724749570101749/1723560302.786919-slack-C011ENB20Q1)
![HyITq6.png](https://github.com/user-attachments/assets/a062106c-cd91-43a5-80ae-e5767dd908ae)
1. Go to Payments > Settings and confirm that:
  - the "Enable WooPayments" checkbox is checked;
  - there is no "Enable test mode" checkbox, but you see a notice with "WooPayments is in sandbox mode" and a "Set up payments" button;
  - "Credit/Debit Card" is checked/enabled in the "Payments accepted on checkout" section, under Payments methods.
  ![woopayments settings - enabled.png](https://github.com/user-attachments/assets/b2f70d5c-fbe6-4f06-82e4-c1e21925e42b)
1. Click on the "Set up payments" button in the "WooPayments is in sandbox mode" notice, and you should be presented with a modal titled "Activate payments on your store". Click the "Activate payments" button.
![Screenshot 2024-09-09 at 17 01 17](https://github.com/user-attachments/assets/e39f50d4-dba5-4459-aec0-79e6abdc30d0)
1. After a couple of seconds, you should be redirected to the WooPayments onboarding wizard to start a new onboarding process:
![Screen Shot on 2025-01-17 at 14-03-32](https://github.com/user-attachments/assets/6c192034-291e-46ec-8763-a66b6dccb186)

## Onboard via WooCommerce Home Task List

_Note: this flow downloads and installs the latest plugin version from WordPress.org._

1. Create _a fresh site_ with WooCommerce and the WCPay Dev Tools plugin ([link to latest zip](https://github.com/Automattic/woocommerce-payments-dev-tools-ci/releases/latest/download/woocommerce-payments-dev-tools-trunk.zip)) - (here is a [direct Jurassic Ninja create link](https://jurassic.ninja/create/?shortlived&nojetpack&woocommerce&woocommerce-payments-dev-tools)). Go to the site's WordPress admin dashboard.
1. Make sure the WCPay Dev Tools plugin is activated and that `dev mode` is enabled when clicking on the WCPay Dev main menu item:
![LZZ9k7.png](https://github.com/user-attachments/assets/6a0094ca-72ba-4cb1-9a71-a96433d55d43)
1. Click on the "WooCommerce" main menu item and you will be redirected to the WooCommerce setup wizard. Click on the "Skip guided setup" link:
![K4vYGL.png](https://github.com/user-attachments/assets/4eef5566-ca3b-4213-825b-470a52528811)
1. Choose "United States" as your business location (the region doesn't matter) and click on "Go to my store":
![ReHN2w.png](https://github.com/user-attachments/assets/e612c231-83de-4396-8531-d63d0054e2b5)
1. Go to the WooCommerce > Home page, and click on the **Get paid with WooPayments** task (it may have a discount badge associated with it):
![Screenshot 2024-09-09 at 18 30 54](https://github.com/user-attachments/assets/02401951-a119-469d-9464-94c4bf61d4f3)
1. You should be navigated to the WooPayments welcome page. Click Install WooPayments for free:
![wcpay-welcome-page.png](https://github.com/user-attachments/assets/bdad1ac9-ed2e-4dc2-a7b3-8b1259cd88ac)
1. After a couple of seconds WooPayments is installed and activated, and you are redirected to the WPCOM connection setup screens. Click on the "Connect to WordPress.com" button and connect your site to your WordPress.com account (you may need to login and/or create a WordPress.com account):
![qEOpdG.png](https://github.com/user-attachments/assets/e3b7d912-e286-4479-9818-3c82309281fd)
1. Once you approved your site WPCOM connection, you will be redirected to the WooPayments setup wizard:
![1wTptN.png](https://github.com/user-attachments/assets/b3582136-c107-48e8-af16-7331b4ec8add)
1. Complete the WooPayments wizard, and you will be redirected to the Stripe KYC embedded flow.
![stripe embedded kyc - initial.png](https://github.com/user-attachments/assets/91669bb2-901c-4609-9c04-00c791c617b2)
1. You should see a "Test mode" badge. Use test data helpers (where available) and complete the Stripe KYC.
![stripe embedded kyc - otp popup test.png](https://github.com/user-attachments/assets/bfe088b3-2d71-4342-b0fe-0bb69d7e1388)
1. After the Stripe KYC flow completion, you should be redirected back to your site's **Payments > Overview** page.
1. Confirm the account is created and its status displayed:
<img width="1728" alt="Screen Shot 2025-01-17 at 14 24 57" src="https://github.com/user-attachments/assets/0d4879b6-e625-4319-a6e0-5fb6eee1e6be" />

## Onboard via WooCommerce Payments Settings

_Note: this flow downloads and installs the latest plugin version from WordPress.org._

1. Create _a fresh site_ with WooCommerce and the WCPay Dev Tools plugin ([link to latest zip](https://github.com/Automattic/woocommerce-payments-dev-tools-ci/releases/latest/download/woocommerce-payments-dev-tools-trunk.zip)) - (here is a [direct Jurassic Ninja create link](https://jurassic.ninja/create/?shortlived&nojetpack&woocommerce&woocommerce-payments-dev-tools)). Go to the site's WordPress admin dashboard.
1. Make sure the WCPay Dev Tools plugin is activated and that `dev mode` is enabled when clicking on the WCPay Dev main menu item:
![LZZ9k7.png](https://github.com/user-attachments/assets/6a0094ca-72ba-4cb1-9a71-a96433d55d43)
1. Click on the "WooCommerce" main menu item and you will be redirected to the WooCommerce setup wizard. Click on the "Skip guided setup" link:
![K4vYGL.png](https://github.com/user-attachments/assets/29d809c7-ee41-49c2-a1d6-467f91b75ac4)
1. Choose "United States" as your business location (the region doesn't matter) and click on "Go to my store":
![ReHN2w.png](https://github.com/user-attachments/assets/e612c231-83de-4396-8531-d63d0054e2b5)
1. Go to the WooCommerce > Settings, click on the "Payments" tab, and you should see a WooPayments line at the top of the payment methods list. Click on "Install":
![settings - install woopayments.png](https://github.com/user-attachments/assets/6937bc79-aea9-4b0d-88ad-8219e18bbbaa)
1. After WooPayments is installed, you will be redirected to the Payments Connect page. Click on the **Connect your store** button and you should be asked to connect your site to your WordPress.com account (you may need to login and/or create a WordPress.com account):
![qEOpdG.png](https://github.com/user-attachments/assets/4d30af05-8b10-4f57-b0ee-db699b5d04d2)
1. Once you approved your site WPCOM connection, you will be redirected to the WooPayments setup wizard:
![1wTptN.png](https://github.com/user-attachments/assets/b3582136-c107-48e8-af16-7331b4ec8add)
1. Complete the WooPayments wizard, and you will be redirected to the Stripe KYC embedded flow.
![stripe embedded kyc - initial.png](https://github.com/user-attachments/assets/91669bb2-901c-4609-9c04-00c791c617b2)
1. You should see a "Test mode" badge. Use test data helpers (where available) and complete the Stripe KYC.
![stripe embedded kyc - otp popup test.png](https://github.com/user-attachments/assets/bfe088b3-2d71-4342-b0fe-0bb69d7e1388)
1. After the Stripe KYC flow completion, you should be redirected back to your site's **Payments > Overview** page.
1. Confirm the account is created and its status displayed:
<img width="1728" alt="Screen Shot 2025-01-17 at 14 24 57" src="https://github.com/user-attachments/assets/0d4879b6-e625-4319-a6e0-5fb6eee1e6be" />

## Manual plugin installation and setup

1. Create a new site and click on "Skip guided setup" when redirected to the WooCommerce setup wizard:
![K4vYGL.png](https://github.com/user-attachments/assets/7037634a-b290-4065-9f94-51fbc2f6e8ca)
2. Choose "United States" as your business location (the region doesn't matter) and click on "Go to my store":
![ReHN2w.png](https://github.com/user-attachments/assets/e612c231-83de-4396-8531-d63d0054e2b5)
3. Follow instructions in the docs (https://docs.woocommerce.com/document/payments/#section-2) to manually install and set up WooPayments.
4. After completing the onboarding wizard and KYC flow you should be redirected to Payments > Overview Page (with the menu 'Payments' active).
5. Make sure there is success note.

## Manual capture

1. Using Merchant account enable **Manual capture** on **Payments > Settings** page and save settings.
   ![](![ArY-byq1_h.png](https://user-images.githubusercontent.com/1527164/188526579-ab24fd59-c4c2-41c8-9cb8-c46fe3dcf634.png))
1. Follow normal card checkout flow as a Shopper to make a purchase. Take a note of order number created.
1. Using Merchant account go **WooCommerce > Orders** page and open the order created above. The order should have status `On Hold`.
1. In the order sidebar choose **Capture charge** in Order actions dropdown and click `>` button next to it. After page reload the order should change status to `Processing` and notes should be added to the order about successful charge.
   ![](![no0wYzvzEF.png](https://user-images.githubusercontent.com/1527164/188526578-5c1f6a56-04de-42a1-afec-a36c9558c49b.png))

**Note:** when trying to change order status to "Cancelled" before capturing a payment, a modal should appear to indicate that authorization will be cancelled. If approved, order form will be submitted to process status change.

## Full refund

1. Go to the order page for the order purchased with WC Payments. You might need to create one using steps from [normal card checkout flow](#regular-checkout).
2. Click `Refund` button to activate refund UI.
3. Update `Qty` and `Refund amount` fields to make sure all products and fees are refunded.
4. Click `Refund via WooPayments` button to issue refund.
5. After page reload check order status (`Refunded`) and notes in the right sidebar. Successful refund notes should be added.
6. Go to transaction details page by clicking the link at one of the order notes (`pi_abcd...`).
7. Check transaction summary and timeline details. It should reflect status `Refunded` and refunded amounts.

## Partial refund

1. Go to the order page for the order purchased with WC Payments. You might need to create one using steps from [normal card checkout flow](#regular-checkout).
2. Click `Refund` button to activate refund UI.
3. Update `Qty` and `Refund amount` fields to make sure only part (not all) products and fees are refunded.
4. Click `Refund via WooPayments` button to issue refund.
5. After page reload check order status (`Processing`) and notes in the right sidebar. Successful refund notes should be added.
6. Go to transaction details page by clicking the link at one of the order notes (`pi_abcd...`).
7. Check transaction summary and timeline details. It should reflect status `Partial refund` and refunded amounts.
8. Repeat steps 2-6. Make sure following partial refunds work well and reflected on `Payment details` page.

## Refund failure

1. As a Shopper make a purchase using test card 4000000000005126 and make a note of order number.
2. As a Merchant go to the order page for the created order.
3. Click `Refund` button to activate refund UI.
4. Update `Qty` and `Refund amount` fields to make sure all or part of the products and fees are refunded.
5. Click `Refund via WooPayments` button to issue refund.
6. After page reload check order status (`Refunded`) and notes in the right sidebar. **Successful refund notes should be added**.
7. Reload the order page, check that refund failure notes added to the order.
8. Go to **Payments > Transactions** page.
9. Check transaction with `Refund failure` status is listed.

## View account balances

1. As a Merchant, navigate to 'Payments -> Overview'.
2. Ensure you can see a currency-formatted `Total balance` value. It can be a negative, positive or zero value.
2. Ensure you can see a currency-formatted `Available funds` value. It can be a negative, positive or zero value.

<img width="704" alt="payments-overview-account-balances" src="https://github.com/user-attachments/assets/fdbc5aba-322e-432a-a1e3-395d7b71065f">


## View transactions

1. As a Merchant, navigate to 'Payments -> Transactions'.
2. For a random transaction, ensure the presented links from columns 'Order', 'Subscription', 'Customer' and 'Payout' are opening.
3. Ensure the totals rendered at the transactions list bottom reflecting the correct amount of transactions.
4. Ensure that sorting the list by 'Date/Time', 'Amount', 'Fees', 'Net' is not changing the totals and sorts list entries as expected.

## Filter transactions

1. As a Merchant, navigate to 'Payments -> Transactions'.
2. Note the select box above the transactions list.
3. Click it, click 'Advanced filters', 'Add filter', 'Date' appearing sequentially when the previous element being clicked.
4. The newly appeared element will list a select box with several operators: 'Before', 'After', 'Between'.
5. For each of the operators, provide a date/dates range and click 'Filter'.
6. Ensure the listing updated and contains only entries satisfying the filter and the totals are reflecting the proper amount of transactions.

## Search transactions

1. As a Merchant, navigate to 'Payments -> Transactions'.
2. Note the search element in the transaction list: ![](![2B1KDg0fHh.png](https://user-images.githubusercontent.com/1527164/188526573-56c70066-cb25-4537-a3f4-73cfb5a873db.png)).
3. Remove the search element content and type in an order number, wait for autocompletion and click the value it suggests (e.g. 'Order #001').
4. Ensure the listing updated and contains only entries satisfying the filter and the totals are reflecting the proper amount of transactions.
5. Remove the search element content and type in a customer name, wait for autocompletion and click the value it suggests (e.g. 'Customer Name (email)').
6. Ensure the listing updated and contains only entries satisfying the filter and the totals are reflecting the proper amount of transactions.

## Download transactions as CSV file

1. As a Merchant, navigate to 'Payments -> Transactions'.
2. Apply a date filter, and date sorting to the transactions list.
3. Note the 'Download' element in the transaction list: ![](![Lk38d_yfSS.png](https://user-images.githubusercontent.com/1527164/188526571-140970bf-9ea8-40ac-9e00-8eb5d75624b1.png)).
4. Click it and open the created file.
5. Ensure the document entries are matching the list contents.

## View transaction details

1. As a Merchant, navigate to 'Payments -> Transactions'.
2. Click on a transaction entry for a card payment.
3. Observe the page content, it should be similar to this screenshot: ![](![aNudUhozdn.png](https://user-images.githubusercontent.com/1527164/188526576-402bb7b3-1636-4eb8-8336-75a4dbf4ef21.png))
4. Ensure the timeline contains similar entries.
5. Ensure the data (order total, fees, dates, and card number) are matching between all 4 blocks.
6. Ensure that the "Transaction breakdown" block displays the correct fee, and, in the case of shoppers' currency being different from the store currency, a correct conversion rate.

## View payouts

This should be tested on a long-lived site to ensure there is an existing history of payouts.

1. As a Merchant, navigate to 'Payments -> Payouts'.
2. Ensure the totals rendered at the payouts list bottom reflecting the correct amount of payouts.
3. Ensure that sorting the list by 'Date', 'Amount' is not changing the totals and sorts list entries as expected.

## Dispute created notifications

1. As a Shopper make a test purchase using card '4000000000002685'.
2. After the order is completed, at merchant's email should arrive an email with the title 'You have a disputed payment for ... (ch_...)'.
3. Ensure the email properly states the order total in 'The disputed charge is for ... USD. This amount, plus a $15.00 USD ...'.
4. Ensure the 'View and respond' link from the email is properly opening to the transaction details page showing the dispute details.

## Add order notes and update order status when disputes are created or closed

#### Expected outcome

- An order note is created when:
    - A dispute is created
    - A dispute is closed
    - Dispute funds have been withdrawn
    - Dispute funds have been reinstated
- An order's status is changed to:
    - `on-hold` when a dispute is created
    - `completed` when a dispute is closed and the dispute is not a loss
    - `refunded` when a dispute is closed and the dispute is a loss
- The order refund button should change to:
    - `disabled` when a dispute is created
    - `enabled` when a dispute is closed and the dispute is not a loss
    - Not visible when a dispute is is closed and the dispute is a loss
- With WooCommerce 7.9+, expect a notice under order details that looks like this:
  <img width="963" alt="image" src="https://github.com/Automattic/woocommerce-payments/assets/3147296/ecd51feb-d085-4aa1-bb55-179673ec8141">

Testing Instructions

* Purchase a product using a [dispute-specific test card](https://stripe.com/docs/testing#disputes)
* Navigate to the order page as admin (WooCommerce > Orders)
* Ensure the order has been set to `on-hold` and there is an order note indicating a dispute was created and that links to the correct dispute page
* Using the dispute link in the order note, navigate to the transaction detail page and make sure dispute details are listed
* Accept the dispute
* Navigate back to the order page as admin
* Ensure there is a new order note indicating the dispute was closed and the order has an appropriate status
* Repeat steps 1-4 above
* This time Challenge the dispute, being sure to include the string winning_evidence in the Additional Information field
* Again, navigate to the order page and confirm the order status (`completed`) and note
* Repeat steps 1-4 once more
* Again, Challenge the dispute, being sure to include the string losing_evidence in the Additional Information field
* Again, navigate to the order page and confirm the order status (`refunded`) and note

## Save evidence

1. Open the link from the email you received in 'Dispute created notifications' testing instructions.
2. Click 'Challenge dispute' button.
3. Pick a product type, e.g. 'Physical product'
4. Fill in some test data (with at least one small file attached) and click 'Save evidence' button at the very bottom of the form.
5. After submission, a list of disputes expected to appear.
6. Ensure the list contains the evidence and it is in 'Under review' status.

## Winning dispute

1. Follow instructions from 'Dispute created notifications'.
2. Follow instructions from 'Save evidence', but provide 'winning_evidence' as value for the 'Additional details' text area.
5. After submission, a list of disputes expected to appear.
6. Ensure the list contains the evidence and it is in 'Won' status.
7. Ensure merchant receives an email with the title  'You won a dispute for ... (ch_...)'.
8. Ensure the email properly states the order total in 'The disputed charge was for ... USD. This amount, plus a $15.00 USD ...'.

## Losing dispute

1. Follow instructions from 'Dispute created notifications'.
2. Follow instructions from 'Save evidence', but provide 'losing_evidence' as value for the 'Additional details' text area.
5. After submission, a list of disputes expected to appear.
6. Ensure the list contains the evidence and it is in 'Lost' status.
7. Ensure merchant receives an email with the title  'You lost a dispute for ... (ch_...)'.
8. Ensure the email properly states the order total in 'The disputed charge is for ... USD. This amount, plus a $15.00 USD ...'.

## Transaction / Dispute / Payout details for large dataset

Please refer to the "Call for testing" post for the test site and its credentials, or ask the release lead if it's missing.

1. Upload the version under test that was provided in the Call for testing
2. Purchase a product using a test card for disputes (https://stripe.com/docs/testing#disputes)
3. Visit Payments > Transactions and make sure that everything displayed looks correct
    - Each column shows the expected value (amount, number, name, ...)
    - `Order #`, `Customer`, and `Payout date` columns have links to another place (like the Order details screen for the Order # column)
    - None of the columns are blank or wrongly formatted (like N/A for the Order # column)
4. Visit Payments > Disputes and make sure that everything displayed looks correct
    - Each column shows the expected value (reason, status, dates, ...)
    - `Order #` and `Customer` columns have links to another place (like the Order details screen for the Order # column)
    - Each row has a link to the related transaction details page that will display dispute details
    - None of the columns are blank or wrongly formatted
5. Visit Payments > Payouts and make sure that everything displayed looks correct
    - Each column shows the expected value (amount, status, date, ...)
    - Each row has a link to the transactions included in that particular payout
    - None of the columns are blank or wrongly formatted

## Manual capture from Uncaptured tab in Transactions page
1. Using Merchant account enable **Issue an authorization on checkout, and capture later** on _Transactions_ section of **Payments > Settings** page and save settings.
2. Follow normal card checkout flow as a Shopper to make a purchase. Take a note of order number created.
3. Using Merchant account go to **Payments > Transactions**. Check there is an **Uncaptured** tab next to **Transactions** tab.

<img width="431" alt="Screenshot 2022-11-23 at 16 58 10" src="https://user-images.githubusercontent.com/1553182/203592042-5132f89d-9bec-44af-bcc2-bb09db2ce5f6.png">

4. Click on  **Uncaptured** tab. Check there is a table of **Uncaptured transactions**, similar to this screenshot:

<img width="1289" alt="Screenshot 2022-11-23 at 17 02 34" src="https://user-images.githubusercontent.com/1553182/203592928-b64f9139-c4db-4c0c-9284-c245d44ac1c6.png">

5. In the **Uncaptured transactions** table, locate the row with the order you created in previous step. Note it and click on 'Capture' button.
6. Check that the button shows a loading state.
7. After a moment, check that a notification appears informing that the order was successfully captured.

<img width="363" alt="Screenshot 2022-11-23 at 13 55 58" src="https://user-images.githubusercontent.com/1553182/203593337-25959c83-d23c-455e-94b0-5717911eaebe.png">

8. Click on **Transactions** tab. Check that a new row of type Charge is added to the table for the order you just captured.

## Manual capture from payment details page
1. Using Merchant account enable **Issue an authorization on checkout, and capture later** on _Transactions_ section of **Payments > Settings** page and save settings.
2. Follow normal card checkout flow as a Shopper to make a purchase. Take a note of order number created.
3. Using Merchant account go to **Payments > Transactions**. Check there is an **Uncaptured** tab next to **Transactions** tab.
4. Click on  **Uncaptured** tab. Check there is a table of **Uncaptured transactions**, similar to this screenshot:

<img width="431" alt="Screenshot 2022-11-23 at 16 58 10" src="https://user-images.githubusercontent.com/1553182/203592042-5132f89d-9bec-44af-bcc2-bb09db2ce5f6.png">

5. In the **Uncaptured transactions** table, click on the row with the order you created in previous step. It will take you to the payment details page.
6. In the payment details page, check that there is a section that contains information about the capture deadline and a **Capture** button, like in this screenshot:

<img width="1067" alt="Screenshot 2022-11-23 at 17 06 59" src="https://user-images.githubusercontent.com/1553182/203593840-b3c81574-e759-411d-9ca7-1179decef3cf.png">

7. Click on 'Capture' button.
8. Check that the button shows a loading state.
7. After a moment, check that a notification appears informing that the order was successfully captured and that the Capture button and deadline disappears.

<img width="363" alt="Screenshot 2022-11-23 at 13 55 58" src="https://user-images.githubusercontent.com/1553182/203593934-055d5614-e7c2-4da3-9ad9-94be44f0917f.png">

8. Check that the **Timeline** section is updated: payment successfully charged, amount added to next payout and payment status changed to Paid

<img width="1054" alt="Screenshot 2022-11-23 at 15 53 07" src="https://user-images.githubusercontent.com/1553182/203594388-f87242af-f40d-427c-99e4-301ba47a367e.png">


## View Uncaptured transactions in Transactions page
1. Using Merchant account enable **Issue an authorization on checkout, and capture later** on _Transactions_ section of **Payments > Settings** page and save settings.
2. Follow normal card checkout flow as a Shopper to make a purchase.
3. Using Merchant account go to **Payments > Transactions**. Check there is an **Uncaptured** tab next to **Transactions** tab and click it.
4. Check the totals rendered at the bottom of the table are correct.

## WooCommerce Subscriptions integration test flows
All of the flows in this section require [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) installed and active.

[_Note: there are separate flows for integrated WCPay Subscriptions._](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions)


### Purchase subscription product
Ensure [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) is installed and active.

1. As a Merchant create a subscription product (see [official documentation](https://docs.woocommerce.com/document/subscriptions/) for more details).
2. As a Shopper purchase the product using a test card.
3. Navigate to 'My account -> Subscriptions'.
4. Ensure the new subscription is listed there: ![](![_iOarYXPcF.png](https://user-images.githubusercontent.com/1527164/188526570-e9399184-01f2-48a4-b254-d4cd5b555841.png)).
5. Ensure 'Subscription' link and 'View' button are opening.

### Purchase free trial subscription
Ensure [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) is installed and active.

1. As a Merchant create a subscription product (see [official documentation](https://docs.woocommerce.com/document/subscriptions/) for more details).
2. Modify the subscription: set 'Free trial' to e.g. 14 days, click 'Update' button in the top-right block on the product edit page.
3. As a Shopper add the product to the cart and start the checkout.
4. Ensure the total is '$0.00' and the product price includes e.g. ' with a 14-day free trial'.
5. Ensure the order items have 'Recurring totals' section with correct subscription price.
6. Complete the checkout and navigate to 'My account -> Subscriptions'.
7. Ensure the new subscription is listed.

> **Note:** "Payment Request" option ( Apple Pay, Google Pay, etc. ) will be disabled for subscriptions with free trial if the product isn't virtual or downloadable. This is a limitation of checkout flow and not an issue.

### Purchase multiple subscriptions
Ensure [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) is installed and active.

1. As a Merchant create 2 subscription products (see [official documentation](https://docs.woocommerce.com/document/subscriptions/) for more details).
2. As a Shopper add both products to the cart and complete checkout.
3. Navigate to 'My account -> Subscriptions'.
4. Ensure the listing contains only one new entry, click the 'View' button on the right side of the entry.
5. Ensure 'Subscription totals' section lists the subscription products with the correct price.

### Renew subscription
Ensure [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) is installed and active.

1. Follow steps from 'Purchase subscription product'.
2. As a Shopper, navigate to 'My account -> Subscriptions'.
3. Note the newly created subscription and click the 'View' button located on the right side of the corresponding list entry.
4. Note the content of the 'Related orders' section (after renewing a new entry expected to be listed there).
4. Note the 'Renew now' button and click it.
5. You expected to land on the checkout page.
6. Ensure the 'Complete checkout to renew now.' success message is shown up.
7. Complete the checkout and ensure the 'Related orders' section in the subscription has a new entry.

### Change subscription payment method to a new card
Ensure [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) is installed and active.

1. Follow steps from 'Purchase subscription product'.
2. As a Shopper, navigate to 'My account -> Subscriptions' and open the newly created subscription entry.
3. Observe 3 buttons for 'Actions'. Click 'Change payment' button.
4. In the second block, select 'Use a new payment method' option.
5. Provide 4242424242424242 as the test card number, future expiration date, and a CVC code.
6. Click 'Change payment method' button.
7. Observe the 'Payment method updated.' success message.
8. Ensure the 'Payment' line in the very first block is reflecting the card data you have provided.

### Change subscription payment method to saved card
Ensure [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) is installed and active.

1. Follow steps from 'Add new payment method'.
2. Follow steps from 'Purchase subscription product'.
3. As a Shopper, navigate to 'My account -> Subscriptions' and open the newly created subscription entry.
4. In the very first block, observe 3 buttons. Click 'Change payment' button.
5. In the second block, select the method created at the first step.
6. Click 'Change payment method' button.
7. Observe the 'Payment method updated.' success message.
8. Ensure the 'Payment' line in the very first block is reflecting the card data you have provided.

### Set subscriptions default payment method
Ensure [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) is installed and active.

Follow steps from 'Change payment method to saved card', except:
1. Make 2 purchases of subscription products, so you get 2 entries in the subscription listing.
2. Make sure to mark 'Update the payment method used for all of my current subscriptions (optional)' checkbox when changing the payment method.
3. Ensure both subscription entries are using the selected payment method.

### Change subscriptions default payment method
Ensure [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) is installed and active.

After completing steps from 'Set default payment method' change payment method again:
1. Make sure to mark 'Update the payment method used for all of my current subscriptions (optional)' checkbox when changing the payment method.
2. Ensure both subscription entries are using the new payment method.

### Renew subscription automatically
Ensure [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) is installed and active.

1. As a Merchant create a subscription product (see [official documentation](https://docs.woocommerce.com/document/subscriptions/) for more details).
2. As a Merchant navigate to 'WooCommerce -> Settings -> Subscriptions'
3. Enable 'Display the auto renewal toggle' and click 'Save changes' button on page bottom.
4. As a Shopper add the subscription product to the cart and complete checkout.
5. As a Shopper, navigate to 'My account -> Subscriptions' and open the newly created subscription entry.
6. Ensure 'Auto renew' toggle is available and enabled.
7. Ensure 'Payment' states the selected payment method.
8. Copy the subscription ID (#) for your newly created subscription.
9. As a Merchant, navigate to 'WooCommerce -> Status -> Scheduled Actions'.
10. As a Merchant, use the subscription ID in the 'Search hook, args and claim ID' field, on the top-right corner of the page.
11. Search for a 'Pending' hook named 'woocommerce_scheduled_subscription_payment' and which argument states `'subscription_id' => {SUBSCRIPTION_ID}`.
12. Hover over the table row and click 'Run' to simulate an automatic renewal for the newly created subscription.
13. As a Shopper, navigate to 'My account -> Subscriptions', and ensure the given subscription is updated and another order entry is attached to it under 'Related orders'.

### Renew subscription manually
Ensure [WooCommerce Subscriptions](https://woocommerce.com/products/woocommerce-subscriptions/) is installed and active.

1. As a Merchant create a subscription product (see [official documentation](https://docs.woocommerce.com/document/subscriptions/) for more details).
2. As a Merchant navigate to 'WooCommerce -> Settings -> Subscriptions'
3. Enable 'Accept Manual Renewals', enable 'Accept Early Renewal Payments' and ' Turn off Automatic Payments ' and click 'Save changes' button on page bottom.
4. As a Shopper add the subscription product to the cart and complete checkout.
5. As a Shopper, navigate to 'My account -> Subscriptions' and open the newly created subscription entry.
6. Ensure 'Payment' states 'Via Manual Renewal'.
7. Observe 2 buttons for 'Actions'. Click 'Renew now' button.
8. Ensure you are landed to the checkout page and can complete the checkout.
9. Navigate to 'My account -> Subscriptions -> View Subscription' and ensure the subscription is updated and a new order entry is attached under 'Related orders'.

## Multi-currency: Set up

1. Go to `WooCommerce -> Home`. You will see a generic inbox notification prompting the merchant to set up multi-currency. Clicking `Set up now ` will redirect the merchant to WP Admin on the "Multi-Currency" tab on the `WooCommerce > Settings` page.
1. On the settings page, click the `Add Currencies` button. A modal should appear.
1. Verify that the search box works as expected by searching for a currency and verifying that the currency list updates only the expected currency displays.
1. Verify that all the flags are displaying correctly.
1. Tick the `Danish Krone` option in the currency list then click `Update selected`. The UI should update and Danish Krone should now be in the list of enabled currencies.
1. Verify that currency code isn’t being duplicated in the modal and in the list.
1. Click the bin icon to the right of Danish Krone. Verify that Danish Krone gets removed from the list of enabled currencies.
1. Make sure there is no way to edit/delete the default currency.

## Multi-currency: Edit
1. As a Merchant go to WooCommerce > Settings > Multi-Currency, and then click manage for one of the currencies (You may need to add more than one currency to see manage)
1. Change any setting
1. Save
1. You should see no error or blank page in this process

## Multi-currency: Add widget

1. In WP Admin, click on `Appearance > Widgets`. Verify you can see "Currency Switcher" in the list of available widgets.
1. Click on the currency switcher widget and add it to the sidebar of the site. Tick both the `Display currency symbols` and `Display flags` options.
1. Go to Settings -> General and change the default currency of the store from USD to EUR.
1. Go to Settings -> Multi-Currency. Check that the default currency is Euros, and the rates displayed for the other currencies are roughly in line with the current currency conversion rates between Euros and each currency.
1. Go to Settings -> General and change the default currency of the store back to USD.
1. Go back to the Settings -> Multi-Currency page and verify that USD is now the default currency, and the rates being displayed are now in line with the conversion rates between USD and each currency.

## Multi-currency: onboarding

### Expected outcome

If the users didn't complete the MC onboarding, the action button on the note on `WooCommerce > Home` titled `Sell users in multiple currencies` should redirect the users to the Multi-currency onboarding screen. And users can complete the onboarding and set the Multi-currency parameters like enabled currencies, storefront breadcrumb switcher and auto currency switch feature from that screen.

### Testing instructions

#### Manual Testing:

1. Open *WooCommerce > Home* page and click **Sell worldwide in multiple currencies** link in the **Things to do next** task list, or click the **Set up now** button in the **Sell worldwide in multiple currencies** titled note.
1. Check the currency in the description matches the store currency.
1. Follow the wizard tasks
1. Check if the button shows the right amount
1. Check if WooCommerce Multi-Currency tab settings match with the settings you've chosen in the onboarding wizard.
1. Check if you can re-enter the onboarding wizard once you've completed the tasks.

#### Upe manual testing

1. Enable some UPE methods to pre-add currencies to the enabled currencies list
1. Open the onboarding wizard
1. Check if those pre-added currencies available for selection, they shouldn't be on the checkbox list, they should be displayed as text above the currency selection form.

#### Status Reset

Once you completed the onboarding wizard, you can delete the `wcpay_multi_currency_setup_completed` option to reset the onboarding status with this query:

```sql
DELETE FROM wp_options where option_name = 'wcpay_multi_currency_setup_completed'
```

If you want the whole multi-currency states reverted back, you can run this query:

```sql
DELETE FROM wp_options where option_name like '%multi_currency%'
```

## Multi-currency: Block Widget for Currency Switcher

### Expected outcome

Users will have a configurable currency switcher on their widget areas, which they can style and hide/show features as they want. They can have multiple widgets with different settings.

ℹ️ **Known issue**: Flags icons (emojis) are not supported on every device. For example Windows will render the country code instead.

### Testing instructions

#### As a block widget:

1. Go to Appearance -> Widgets in WP Admin, add a new block to the sidebar by clicking the plus icon at the bottom of the existing sidebar widgets, and selecting Currency Switcher.
1. Click update on the top right corner of the page, then open a new tab on your site and verify that you can see the currency switcher in the sidebar.
1. Go back to Appearance -> Widgets and open the settings pane on the right. Play with toggling the various settings on/off and verify that the preview of the widget updates accordingly
1. After making some changes, click update, then go to a page on your site and verify the currency switcher style updated accordingly.
1. Test changing the currency via the new widget that was added, and do a few quick smoke tests to make sure currency is converted as expected on the store and when purchasing a product.

#### As a block via the editor:

1. Go to Pages -> Add New and add a test page to your site. Open the block editor for the new page. Add a new block to this page and select Currency Switcher.
1. Switch to Preview mode (or save the change then go to the page on your store) and verify that you can see the currency switcher on the page where you added it.
1. Repeat the tests above (changing the options and ensuring the changes get applied) to make sure all is working as expected when the widget is added as a block on a page.

## Multi-currency: Check out as a guest shopper

1. Go to the shop page on the site. Verify the currency switcher appears in the sidebar. Change the selected currency and verify that the page should reload and all items in the shop will now display in the selected currency.
1. Test toggling the `Display currency symbol` option and verify the currency symbol no longer displays in the currency switcher list. Do the same with the `Display flags` option.
1. Add some items to the cart and go to the cart page, click `Proceed to checkout`, then click `Place order` on the checkout page. Use a Stripe test card: 4242 4242 4242 4242, any cardholder name, valid expiration date and CVV will work.
1. Order should be completed correctly.

## Multi-currency: Checkout as a logged-in shopper

1. Go to the `My Account -> Account Details` page. Update the "Default currency" option, save changes.
1. Go to the shop page. Prices should be displayed in your selected currency.
1. Add some items to the cart and go to the cart page, click `Proceed to checkout`, then click `Place order` on the checkout page. Use a Stripe test card: 4242 4242 4242 4242, any cardholder name, valid expiration date and CVV will work.
1. Order should be completed correctly.