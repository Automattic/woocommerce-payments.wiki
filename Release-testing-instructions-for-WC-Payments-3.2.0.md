# Rounded shipping price
#### Expected outcome
The shipment should be charged correctly without rounding the price

#### Testing instructions
- Deactivate the WC Subscriptions extension.
- Enable the WCPay Subscriptions feature via the feature flag (WCPay Dev tools has a setting for this)
- Create a flat rate shipping method that includes cents $20.10.
- Purchase a subscription.
- Note the subscription total (https://d.pr/i/fo69Fw)
- View the subscription in the Stripe dashboard.
- Note shipping amount match.


# Prevent currency switcher to show when enabled currencies list is empty

#### Expected outcome 
The currency switcher widget should be shown when WCPay is not set up or there is only one store currency enabled.

#### Testing instructions
1. Create a new JN site.
2. Install the WooCommerce plugin from the branch.
3. Set the development mode with the Code Snippets plugin https://docs.woocommerce.com/document/payments/testing/dev-mode/#section-2.
4. Install the Organic Goodness theme p1632844372035200/1631896155.144900-slack-C01B8KNUYSW.
5. Add the following code to the theme template part `organic-goodness/template-parts/header/menu-secondary.php` 

```
<?php if ( function_exists('wc_get_currency_switcher_markup') ) { ?>
    <li id="woocommerce-multi-currency-switcher" class="menu-item">
        <?php
            $instance = [
                'symbol' => true,
                'flag'   => false,
            ];
            echo wc_get_currency_switcher_markup( $instance, [] );
        ?>
    </li>
<?php } ?>
```

5. Observe that no currency switcher widget is added (before WC Payments onboarding is passed and MC is set up).
6. Pass WC Payments onboarding and enable Multi-Currency (add at least one currency except store currency).
7. Observe that currency switcher widget is now added.
8. Remove all the currencies except store currency. Switcher widget should not be added to the theme header.

# Show currency switcher notice until customer explicitly dismisses it

#### Expected outcome
Currently, currency switcher notice is being shown to customers only once. Then geolocated currency becomes selected currency and notice isn't shown anymore due to existing logic. That might be confusing for customers if they moved out from the page too quickly or in case the customer didn't see it at first.
It should be shown until the customer explicitly dismisses it.

#### Testing instructions
1. Open the shop on the incognito page.
2. Observe the notice that currency was switched to a geolocated one.
3. Reload the page with Ctrl+R / press Enter in the address bar / Close the page and open new.
4. The notice should still show.
5. Click Dismiss / `Use ... instead` and repeat instruction 3, now the notice shouldn't show up.
6. Repeat instructions 1-6 in non-incognito mode. If the notice does not show up, clean the cookie.
6. Check the simulation flow under _WooCommerce -> Settings -> Multi-Currency_. That's **Preview** button near the _Customers will be notified via store alert banner_.

# Change fee breakdown when there's only a base fee

#### Expected outcome
Fee breakdown of a transaction should not be displayed when only the base fee is applied. Also fee should be changed from "Fee" to "Base fee" when there's only a base fee. If there's more than the base fee, the breakdown should show as before.

#### Testing instructions

##### To test a transaction with just the base fee

1. Make a purchase.
2. Go to transaction details page.
3. See fee breakdown with a single item.
4. Ensure that fee title show up as "Base Fee" and a breakdown is not displayed

![Screen Shot 2021-09-16 at 10 12 07 AM](https://user-images.githubusercontent.com/6216000/133638262-556eb180-171d-45d2-9ba6-d202e4a3a3a0.png)

**To test transactions with multiple fees** 

This flow should stay unchanged with the new changes.
1. Make a purchase with a different currency than store's currency

    i. Set store currency to US

    ii. Enable giropay and/or Sofort from Payments -> Settings -> Add Payment Method 

    iii. In checkout page as a buyer, change the currency to EUR and make a purchase 
2. See that fee breakdown is still visible and fee label shows as "Fee"

![Screen Shot 2021-09-16 at 10 12 21 AM](https://user-images.githubusercontent.com/6216000/133638297-32d4f695-8f38-4dda-8637-e6949b919a61.png)

# Fix inconsistent shipping options in Google Pay payment sheet

#### Expected outcome
When a shipping method is not set, Payment Request payments popup should work the same way in product page and checkout page. Previously, checkout page allowed the purchase when a shipping method is absent while the product page payment sheet did not. 

#### Testing instructions
1. Go to WooCommerce > Settings > Shipping.
2. Create a shipping zone for United States but don't add a shipping method
3. Add some products.
4. Enable Express Checkouts for Checkout and Product Page from Payment->Settings.
5. Visit any Product page on Google Chrome.
6. Click on Google Pay button (or Payment Request button).
7. Ensure that user is allowed to checkout.

# Fix missing customer information when guests checkout using Checkout Block

#### Expected outcome
Customer information should be visible on the following places when a guest customer places an order using WooCommerce Blocks.

| Payment Details | Payment Overview | Transactions List |
|:---:|:---:|:---:|
| ![image](https://user-images.githubusercontent.com/13835680/122941253-bf068d00-d364-11eb-8622-c5d1b1ee26bf.png) | ![image](https://user-images.githubusercontent.com/13835680/122941283-c75ec800-d364-11eb-90f4-079c0522a699.png) | ![image](https://user-images.githubusercontent.com/13835680/122941307-ccbc1280-d364-11eb-9e35-a9fc064dede3.png) |

#### Testing instructions
1. Install the [WooCommerce Blocks](https://wordpress.org/plugins/woo-gutenberg-products-block/) plugin
2. Create a new page and add the Checkout block to that page
3. Open up a new private browser window (or any other form of a new session)
4. Navigate to the new block-based checkout page
5. Fill in the required information to checkout
6. Navigate to Payments > Transactions in wp-admin
7. Ensure that customer information associated with the transaction is visible in the transaction list and in the transaction details.
8. Click the order number in the transactions list to navigate to the order associated with the transaction
9. Ensure that the customer information is present

# Fix problem where an order gets canceled being paid properly in Stripe

#### Expected outcome
Orders made with standard checkout and checkout block get processed successfully and marked as completed when making the payment. 

#### Testing instructions
1. Make a purchase with the standard checkout and paying with credit card.
2. Go to WooCommerce - Orders
3. Check appears as "Complete".
4. Click on the order and check the notes shows "Order status changed from Pending payment to Completed." and its marked as Completed.
5. Install the [WooCommerce Blocks](https://wordpress.org/plugins/woo-gutenberg-products-block/) plugin
6. Create a new page and add the Checkout block to that page
7. Open up a new private browser window (or any other form of a new session)
8. Navigate to the new block-based checkout page
9. Fill in the required information to checkout
10. Go to WooCommerce - Orders
11. Check appears as "Complete".
12. Click on the order and check the notes shows "Order status changed from Pending payment to Completed." and the order marked as Completed.

# SEPA Direct Debit
#### Expected Outcome
SEPA Direct Debit gateway should be available to be enabled for stores in supported countries, gateway fees are displayed and calculated correctly on checkout.

**SEPA Direct Debit supported countries & fee structure**

| Country | Currency | Base Fee |
|:---|:---:|:---|
| United States | United States (US) dollar ($) | 0.8% + 30¢ capped at $6 USD <br> +1.5% for transactions paid using an international payment method <br> +1% for conversion of currencies other than USD |
| Canada | Canadian dollar ($) | 0.8% + $0.30 capped at $8 CAD <br> +1.5% for transactions paid using an international payment method <br> +2% for conversion of currencies other than CAD |
| Australia | Australian dollar ($) | 0.8% + $0.30 capped at $8 AUD <br> +1.5% for transactions paid using an international payment method <br> +2% for conversion of currencies other than AUD |
| New Zealand | New Zealand dollar ($) | 0.8% + $0.30 capped at $9 NZD <br> +1.5% for transactions paid using an international payment method <br> + +2% for conversion of currencies other than CAD |
| Hong Kong | Hong Kong dollar ($) | 0.8% + $2.35 capped at $45 HKD <br> +1.5% for transactions paid using an international payment method <br> +2% for conversion of currencies other than HKD |
| Singapore | Singapore dollar ($) | 0.8% + $0.50 capped at $8 SGD <br> +1.5% for transactions paid using an international payment method <br> +2% for conversion of currencies other than SGD |
| United Kingdom | Pound sterling (£) | 1% + 20p capped at £5 |
| Switzerland | Swiss franc (CHF) | 0.8% + CHF0.30 capped at CHF5 |
| Poland | Polish złoty (zł) | 0.8% + 1zł capped at 22zł |
| France | Euro | 0.8% + €0.25 capped at €5.00 |
| Ireland | Euro | 0.8% + €0.25 capped at €5.00 |
| Italy | Euro | 0.8% + €0.25 capped at €5.00 |
| Portugal | Euro | 0.8% + €0.25 capped at €5.00 |
| Spain | Euro | 0.8% + €0.25 capped at €5.00 |
| Austria | Euro | €0.35 |
| Belgium | Euro | €0.35 |
| Germany | Euro | €0.35 |
| Netherlands | Euro | €0.35 |

#### Testing instructions
* The testing instructions should be followed with each country on the table above by on-boarding new WCPay accounts
* If SEPA Debit is not displayed on checkout, reach out to us and we'll enable SEPA for your test accounts

-----

1. Setup a new JN site with WooCommerce, WooCommerce Payments & WooCommerce Payments Dev Tools
2. Configure WooCommerce Payments Dev Tools according to this [screenshot](https://user-images.githubusercontent.com/1161872/138716306-978b2923-6d23-4ec5-88bd-3c28872b618c.png)
3. Make sure to change the default store currency according to the country you're on-boarding
4. Create 2 simple products with a low & high price to test SEPA capped fees. e.g. $2 & $1000
5. Proceed with on-boarding WooCommerce Payments with each country on the table above
6. Go to `WP-ADMIN -> Payments -> Settings -> Payments accepted on checkout -> Add payment method` and confirm that `SEPA Direct Debit` is displayed and the fees match the country you've on-boarded. [Screenshot](https://user-images.githubusercontent.com/1161872/138738675-39f16170-a15b-4e92-bdb3-3d9bab011821.png) for reference
7. Choose `SEPA Direct Debit`, click `Add selected` & save the changes
8. Change store currency to `Euro` under `WP-ADMIN -> WooCommerce -> Settings -> General` to enable SEPA on checkout
9. Add the low cost ($2) product to cart
10. Checkout with `SEPA Debit` with Test IBAN's from Stripe - https://stripe.com/docs/payments/sepa-debit/accept-a-payment#test-integration
11. Confirm that the checkout works as expected
12. Go to `WP-ADMIN -> Payments -> Transactions`, click on the latest transaction & confirm that Base fee is not capped and international payment fees and currency conversion fees are charged if applicable. Check references section for sample screenshots
13. Add the higher cost ($1000) product to cart & checkout
14. Go to `WP-ADMIN -> Payments -> Transactions`, click on the latest transaction & confirm that Base fee is capped and international payment fees and currency conversion fees are charged if applicable. Check references section for sample screenshots

#### References
* SEPA Transaction without base fee capping - Screenshot
* SEPA Transaction with base fee capping - Screenshot
* SEPA Transaction with international payment fee & currency conversion fee - Screenshot