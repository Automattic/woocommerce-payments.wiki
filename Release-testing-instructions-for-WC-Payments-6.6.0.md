### Deferred intent creation UPE supports SEPA

* Navigate to Payments -> Settings and in the Payment methods cart, choose SEPA Direct Debit to be enabled. Save the changes. 
* Add a product to the cart and navigate to the shortcode checkout
* Confirm that both card and SEPA payment methods are available
* Choose SEPA, insert the test `AT611904300234573201` account number
* Place an order and confirm, that you were successfully redirected to the order received page


### WooPay First Party Authentication Checkout

**Note: Skip for Oct 3rd testing round**

#### New WooPay User
1. Update the `wp_options` table to add an option with `option_name` = `_wcpay_feature_woopay_first_party_auth` and `option_value` = `1` (you can use a plugin like [Options View](https://wordpress.org/plugins/options-view/) to do this or edit the DB/use the CLI.
2. Ensure [WooPay is enabled](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#requirements) on the product and cart page.
3. Ensure customer is logged out of pay.woo.com.
4. As a customer, navigate to a product page for a product (any kind of product should work: simple, variable, virtual)
5. Click "Buy with WooPay" next to the "Add to cart" CTA
6. Customer should be redirected to the WooPay checkout page and presented with a login form.
![Screenshot 2023-10-02 at 3 14 24 PM](https://github.com/Automattic/woocommerce-payments/assets/68524302/e42a0b57-dcb4-4dd1-95f2-b33a7ac93995)
7. Enter a new email address into the "sign up" email field, click "Continue".
8. Enter a valid phone number, click "verify your account"
9. Enter the OTP code you received on the phone number previously entered
10. Wait for the page to refresh and show the checkout fields.
11. Fill in the details for the shipping address, card details
12. Click "Place order"
13. You should be redirected to the "Order success" page on the merchant's site.
14. After this test remain logged into pay.woo.com and do not start a new session, immediately jump into the Returning WooPay User Logged In test.

#### Returning WooPay User Logged In
1. This test should be completed immediately after the New WooPay User test **without** logging out of pay.woo.com.
2. Add a new product to the cart
3. Go to the cart page
4. Click "Buy with WooPay".
5. Customer should be redirected to pay.woo.com, the customer should be logged in already.
6. On the WooPay checkout you should have the payment method/shipping address you used previously
7. Click "Place order"
8. You should be redirected to the "Order success" page on the merchant's site
