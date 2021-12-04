# Allow UI customizations below checkout payment fields, using WCPay

#### Expected outcome
Below the checkout payment fields, there should be some green text that reads: "Thank you for your purchase".

#### Testing instructions
1. From the admin perspective (`wp-admin`), click on the `WCPay Dev` menu item.
2. Make sure `Enable UPE checkout` is not checked.
3. Go to `Snippets` (requires `Code Snippets` plugin) and click `Add New`.
4. Enter any title and paste the following code snippet in the `Code` section:

```php
add_action('wcpay_payment_fields_wcpay', function ($id) {
  echo "<div style='color: green;'>Thank you for your purchase</div>";
});
```
5. Click `Save Changes`.
6. From the customer perspective, go to the `Shop`, add some product to your cart, and go to `Checkout`.
7. Observe the Expected outcome.

# Allow UI customizations below checkout payment fields, using UPE

#### Expected outcome
Below the checkout payment fields, there should be some purple text that reads: "Thank you for your purchase".

#### Testing instructions
1. From the admin perspective (`wp-admin`), click on the `WCPay Dev` menu item.
2. Make sure `Enable UPE checkout` is checked.
3. Go to `Snippets` (requires `Code Snippets` plugin) and click `Add New`.
4. Enter any title and paste the following code snippet in the `Code` section:

```php
add_action('wcpay_payment_fields_upe', function ($id) {
  echo "<div style='color: purple;'>Thank you for your purchase</div>";
});
```
5. Click `Save Changes`.
6. From the customer perspective, go to the `Shop`, add some product to your cart, and go to `Checkout`.
7. Observe the Expected outcome.


# Fix incorrect amounts on the payment request button for zero decimal currencies

#### Expected outcome
Price shown on the payment request button for zero decimal currencies like Japanese Yen should match the actual amount of the product

#### Testing instructions
1. Add Japanese yen to the list of currencies in WooCommerce -> Settings -> Multi-currency
2. Enable express checkout from Payments -> Settings -> Enable express checkouts
3. As a customer, under My Account > Account Details, switch the currency to JPY and save. (Or use currency switcher widget)
4. Go to a product page
5. Click the payment request button
6. Ensure that the prices shown matches the correct amount for the product

# Initiate transactions export in server via download button

#### Expected outcome
A transaction export is immediately downloaded when no filters are used. When filters are used, a notification indicating the transaction export will be emailed appears, and an email containing the export download link is sent.

#### Testing instructions
1. Via WP-Admin go to Payments > Transactions
2. Click the download link: https://cloudup.com/ccse5g7T_wc
3. Ensure a CSV containing the transactions listed in the table view immediately downloads
4. Select any filter (i.e. before December 1st) and click the download link again
5. Ensure a notice appears letting you know an export will be emailed to you
6. Confirm you receive an email containing a download link for an export containing transactions that meet the filter criteria
7. Repeat steps 3-6 with different combinations of filters

# Show the prices in the correct currency when using the "All Products" block

#### Expected outcome
The currency of the products in the All Products block should be the same as the store's currency.

#### Testing instructions
- Have the default settings for `WooCommerce -> MultiCurrency` (Automatically switch customers to their local currency)
- Set your WooCommerce currency to a different currency than your country's (for example, if you're in Germany, set it to `$`)
- Add your country's currency to the MultiCurrency list (for example, if you're in Germany, add `€`)
- Create a new page. Add the "All Products" block to that page, and publish it.
- Visit the page (on an Incognito window).
- Note that the currency selected in the currency switcher dropdown matches the price amounts in the products grid. For example, if visiting from Germany, everything should be displayed in €.