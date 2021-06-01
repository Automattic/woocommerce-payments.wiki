### Flow change after completing Know Your Customer (KYC).

- Before 2.5.0, after completing KYC, user was redirected to WooCommerce Payments settings page, now user is redirected to WooCommerce home screen.

### Translations-related testing.

Test 1:
- As site admin, go to Settings > General.
- Change language to one of these 4 languages: German, Italian, Spanish, French.
- Click “Save Changes”.
- Go to Dashboard > Updates (or page /wp-admin/update-core.php).
- Click on “Update Translations” (button at the bottom of the page).
- Go to each of the Payments pages (Payments > Deposits, Payments > Transactions, Payments > Disputes, Payments > Settings) and see that the interface is correctly translated.
- As customer, add item to cart, go to checkout and see that the WooCommerce Payments interface is translated, including the credit card fields and the payment request buttons (e.g. Google Pay).

Test 2: Testing Translations using Blocks.
- As admin, install this plugin: https://wordpress.org/plugins/woo-gutenberg-products-block/
- Add new page to store (Pages > Add New), add Checkout block to that page.
- As customer, add product to cart and go to checkout page.
- As customer on the checkout page, see that the credit card fields are translated.

### Account Overview page.

![](https://cloudup.com/c8plL_OvLFy)

### Other.

Please also confirm that these issues GlobalStep discovered have been fixed:
- https://github.com/Automattic/woocommerce-payments/issues/1639
- https://github.com/Automattic/woocommerce-payments/issues/1721
- https://github.com/Automattic/woocommerce-payments/issues/1719#issuecomment-838517662
- https://github.com/Automattic/woocommerce-payments/issues/1891