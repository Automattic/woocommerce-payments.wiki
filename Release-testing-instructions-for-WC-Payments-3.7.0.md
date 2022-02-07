# EPS gateway in UPE
#### Expected outcome
EPS gateway should be available in UPE to be enabled for stores in the list below, gateway fees are displayed and calculated correctly on checkout.

#### Fee structure
* United States: 1.8% + $0.30 with 1.5% international fee and 1% for currency conversion
* Canada: 1.8% + C$0.30 with 1.5% international fee and 2% for currency conversion
* UK: 1.6% + 20p
* Australia: 1.8% + A$0.30 with 1.5% international fee and 2% for currency conversion
* New Zealand: 1.8% + NZ$0.30 with 1.5% international fee and 2% for currency conversion
* European countries (Ireland, France, Italy, Spain, Portugal, Germany, Austria, Netherlands, Belgium): 1.8% + €0.25
* Poland: 1.8% + 1.00zl
* Switzerland: 2.9% + CHF0.30
* Singapore: 1.8% + S$0.50 with 1.5% international fee and 2% for currency conversion
* Hong Kong: 1.8% +HK$2.35 with 1.5% international fee and 2% for currency conversion

#### Testing instructions
* Under dev tools the boxes for _Enable grouped settings_, _Enable UPE checkout_, and _Add UPE additional payment methods_ need to be checked.
* If EUR is your default currency, navigate to WooCommerce > Settings > General and change the currency to USD.
* If EUR is an enabled currency in your store, navigate to WooCommerce > Settings > Multi-Currency and remove EUR as a currency.
* Navigate to Payments > Settings.
* Find _Payments accepted on checkout_, verify EPS is in the list, along with its icon.
* Select EPS and click _Save changes_, verify that changes were saved.
* Navigate to WooCommerce > Settings > Multi-Currency and verify EUR is now an enabled currency in your store.
* On the frontend, add an item to your cart, and go to checkout.
* Verify your currency *is not* EUR, payment method should show as _Credit card / debit card_ and when selecting _Use a new payment method_, EPS should not appear.
* Switch your currency to EUR, payment method should show as _Popular payment methods_ and when selecting _Use a new payment method_, EPS should appear.
* Select EPS.
* Complete checkout/place order.
* You will be taken to a Stripe test confirmation page, choose _Authorize test payment_.
* Once order is received, navigate to WooCommerce > Orders in the admin.
* Find your order and select it.
* Click _Refund_, and then increase a line item in your order to 1.
* Click _Refund via WooCommerce Payments_, verify your refund completed.
* Navigate to Payments > Transactions, you should see your _Payment_ and _Payment refund_ listed for your order, verify both have the Bancontact logo.
* Click on the Payment, then verify the _Payment method_ both at the top and bottom are correctly formatting (they will have default test info).
* Do the same for the Payment refund.
* Navigate to Payments > Settings, then click the trash can icon to delete EPS. Verify the name and the logo in the modal are correct, then click _Remove_, scroll to the bottom and _Save changes_.
* Verify EPS is no longer in enabled the list of _Payment methods_.

# BECS Direct Debit
#### Expected Outcome
BECS Direct Debit gateway should be available to be enabled for stores in Australia, gateway fees are displayed and calculated correctly on checkout.

**Fee structure**: 1% + A$0.30 capped at A$3.50

#### Testing instructions
1. Setup a new JN site with WooCommerce, WooCommerce Payments & WooCommerce Payments Dev Tools.
2. Configure WCPay Dev according to this [screenshot](https://user-images.githubusercontent.com/1161872/138716306-978b2923-6d23-4ec5-88bd-3c28872b618c.png).
3. On-board WooCommerce Payments choosing `Australia` as country.
4. Go to `WP-ADMIN -> Payments -> Settings -> Payments accepted on checkout -> Add payment method` and confirm that `BECS Direct Debit` is displayed, along with its icon, and the fees match. [Screenshot](https://user-images.githubusercontent.com/7670276/150123868-dab9bfc4-5ab1-48fa-a0ad-602a3048f395.png)
5. Enable `BECS Direct Debit`, and click `Save changes`.
6. On the store, add an item to your cart, and go to checkout.
7. Verify your currency **is not** `AUD`, BECS should not appear under Popular payment methods.
8. Switch your currency to `AUD`, BECS should be available under Popular payment methods. [Screenshot](https://user-images.githubusercontent.com/7670276/150123855-07fecba0-19f9-415c-95b2-464c19d211e2.png)
9. Make 3 purchases using the following accounts numbers and 000000 as BSB.
- `000123456` - [Order notes screenshot](https://user-images.githubusercontent.com/7670276/150123846-197e499f-feda-4a16-8481-ad2337dfc53c.png)
- `111111113` - [Order notes screenshot](https://user-images.githubusercontent.com/7670276/150123851-f73c2bb8-c24d-4f1a-8318-ee857b87eb26.png)
- `922222227` (have a 3 minutes delay) - [Order notes screenshot](https://user-images.githubusercontent.com/7670276/150123854-2bb83d42-309a-40ca-9866-3787d3ee3d21.png)
10. Use the 1st account number again to do a purchase over $500 to test capped fees.
11. Go to `WP-ADMIN -> WooCommerce -> Orders`.
12. Open the first order (with account number 000123456).
13. Click `Refund`, and then increase the line item in your order to 1.
14. Click `Refund via WooCommerce Payments`, verify your refund is completed.
15. Confirm that the orders notes match the ones on the screenshots above in `9. Order notes screenshot`.
16. Go to `WP-ADMIN -> Payments -> Transactions`, you should see your `Payment` and `Payment refund` listed for your order, verify both have the Direct Debit logo. [Screenshot](https://user-images.githubusercontent.com/7670276/150123859-00addae8-5ae1-4f37-bb83-fdddcc2514d7.png)
17. Click on the Payment, then verify the Payment method both at the top and bottom are correctly formatted. [Screenshot](https://user-images.githubusercontent.com/7670276/150123862-86f777a4-7ea3-402d-b6c6-3bc31e1b41a9.png)
18. Go to `WP-ADMIN -> Payments -> Settings`, then uncheck `BECS Direct Debit`.
19. Verify that the name and the logo in the modal are correct ([screenshot](https://user-images.githubusercontent.com/7670276/150126381-3d8b761f-9c82-4224-b748-db4136ffcd9f.png)), then click `Remove` and `Save changes`.
20. Verify BECS Direct Debit is no longer in enabled the list of Payment methods.

# Introduce Advance filters & currency filter on the disputes page
### Expected outcome
The data in the Disputes list can be filtered by applying filters from the `Advanced filters` drop-down.

#### Testing instructions
**Prerequisites**
You need some disputes data to be shown in the table. To do so you can create a number of orders in test mode and pay for them using one of [Stripes's testing cards](https://stripe.com/docs/testing#disputes) i.e: `4000000000000259`

**Advanced filters:**
1. Visit **Payments -> Disputes** page.
2. You should see a dropdown labeled as **Show** and then select **Advanced filters** from the drop-down.
3. Make sure you have more than 30 disputes in the table to validate the pagination.
4. Make sure you get the desired result with the Disputed on data filter.
5. Make sure you get the desired result with the Status filter.
6. Make sure you get the desired result with the Match filter in combination with Disputed on date and Status.
7. Make sure table summary data (total count of rows for selected filters) and pagination of the table are working as expected.
8. Make sure the disputes page is working as expected without applying advanced filters.

Note: For **match** filter 
- selecting **All** - will fetch results with **AND** operator among applied filters.
- selecting **Any** - will fetch results with **OR** operator among applied filters.

**Currency filter:**
1. Make sure you have disputes in different currencies. To do that, WooCommerce Admin > Settings > Multi-Currency > Add a new currency (like EUR)
2. Add a multi-currency widget to your site so end-users can switch between currencies
3. Make some purchases using the EUR currency and use a Dispute Stripe card for paying
4. Visit **Payments -> Disputes** page.
5. You should see a dropdown labeled as **Dispute currency**
6. Make sure the currencies in the dropdown menu are the same currencies you have in your disputes (ie USD and EUR).
7. Select one currency from the dropdown menu. Make sure the displayed disputes match the filter.
8. Refresh the page. Make sure the currency filter is still selected and page is working.
9. Make sure the currency filter works with other advanced filters.


# Introduce sorting on Disputes page
### Expected outcome
The data in the Disputes list can be sorted in ascending / descending order by clicking on one of this columns: `Disputed on`, `Amount`, `Respond by`. By default, the list is sorted by `Disputed on` column, in descending order.

#### Testing instructions
**Prerequisites**
You need some disputes data to be shown in the table. To do so you can create a number of orders in test mode and pay for them using one of [Stripes's testing cards](https://stripe.com/docs/testing#disputes) i.e: `4000000000000259`

1. Go to `WP-ADMIN -> Payments -> Disputes`.
2. Check that the Disputes list is sorted by `Disputed on` column in descending order.
3. Click on any of sortable columns.
4. Verify that the available data is sorted accordingly.


# Add currency field to Disputes export
### Expected outcome
Dispute export CSV file has a column containing currency. 

#### Testing instructions
**Prerequisites**
You need some disputes data to be shown in the table. To do so you can create a number of orders in test mode and pay for them using one of [Stripes's testing cards](https://stripe.com/docs/testing#disputes) i.e: `4000000000000259`

1. Go to `WP-ADMIN -> Payments -> Disputes`.
2. Click the "Download" button.
3. Verify that the downloaded CSV file contains the currency field. 

# Introduce Safe Mode banner
### Expected outcome

Safe Mode banner for IDC (Identity crisis) issue with the WooCommerce Payments customization should display for both admins and non-admins in the WP-Admin area. 

#### Testing instructions

As an admin, see the full banner:

1. Download the zip file, install, and activate this plugin `Jetpack Debug Tools` https://github.com/Automattic/jetpack-debug-helper . If there is any error related to the plugin header, goes to site.com/wp-admin/plugins and reactivate it.
2. In wp-admin, click the `Jetpack Debug` menu item.
3. Enable the Identity Crisis Simulation Utility.
4. Navigate to wp-admin -> Jetpack Debug -> IDC Simulator
5. Enable the IDC simulation (you can enter a spoof url if you’d like, or just use the default spoof url, which is `https://example.org”.
6. Click “Send Remote Request” button in the IDC Simulator. OR visit some pages under Payments menu such as Overview, Transactions, Deposits, etc.
7. **Verify: The IDC/Safe Mode should be detected, and the UI should be displayed - [screenshot](https://user-images.githubusercontent.com/10045087/150748634-a1af896a-4bc5-4308-8ab4-99269d4651af.png)** 
8. Click the link in `Or decide later and stay in Safe mode`, which is in the bottom of the banner.
9. **Verify: Orange button with text `WooCommerce Payments Safe Mode` displays in the admin bar - [screenshot](https://user-images.githubusercontent.com/10045087/151482571-634c68d8-e6f6-405d-b2b8-fa142aae91e4.png)**. 
10. Click this orange button.
11. **Verify: See the banner again**. 
12. Visit wp-admin -> Payments -> Overview.
13. **Verify: See a notice asking to take action for Safe Mode. - [screenshot](https://user-images.githubusercontent.com/10045087/150748570-d4923a84-340a-43ac-bb1e-28251ee15f57.png)** 
14. Click the link in this notice. 
15. **Verify: the link destination is site.com/wp-admin/admin.php?page=wc-settings&tab=checkout&section=woocommerce_payments, and the Safe Mode banner continues to display.**
16. Go to wp-admin > Plugins > Add New, install and activate "Jetpack".
17. **Verify: In wp-admin > Jetpack, it displays the banner with Jetpack logo and text. But other pages continue to display the banner with WooCommerce Payments info.**

As an author, see another banner: 

1. Create a new user with the author role.
2. Log into this account.
3. **Verify: See the Safe Mode banner with the content asking to contact admins - [screenshot](https://user-images.githubusercontent.com/10045087/150748586-4c69a3ea-9735-46cb-8fdf-e6156f231214.png)**

As an admin, take action: 

1. Log in the site again as an admin.
2. See the banner, and click either black buttons.
3. **Verify: see a successful banner or an error message. [success](https://user-images.githubusercontent.com/10045087/150748657-6f18c5da-d943-43ed-98ca-992ccede4317.png) - [error](https://user-images.githubusercontent.com/68396823/151358884-06815672-40e7-4ff5-a1fd-6300476b37ae.png)**. Note: seeing an error is OK as we're using the IDC simulator.

# Bumped tested up to versions for WC and WP
#### Expected outcome
All flows should work as intended till the newly supported versions of WooCommerce(`6.2.0-rc.1`) and WordPress(`5.9`)

# Cache UPE intents for reuse

When UPE is enabled, new payment or setup intents are created on each load of the Checkout page. This results in a high number of abandoned intents, potentially wasting network resources. This change fixes this behavior by caching the newly created intent in a cookie. Once cached, it is then reused in the next mounting of UPE. 

#### Expected outcome

Reloading the Checkout page does not lead to the creation of a new intent.

#### Testing instructions

Testing will require you to enable UPE first. Do this by using the "Enable the new Stripe checkout experience" option on the Settings page. Update the store currency as per the payment methods you want to test. Eg. Giropay, iDEAL, etc. will require Euro as the store currency.

##### Payment Intent

* Create a new order in the front-end.
* Open Network tab in browser's dev tools, and visit the Checkout page.
* On this page, notice an XHR call to `create_payment_intent`.
* Also confirm that a new cookie `wcpay_upe_payment_intent` is created.
* Reload the page. No fresh XHR call to create_payment_intent should be observed.
* Complete the payment. The above cookie should be now removed.
* Also check if the cookie is removed when a payment fails, for example when:
  * using a [credit card that is immediately declined](https://stripe.com/docs/testing#cards-responses)
  * using a [card that requires further authentication](https://stripe.com/docs/testing#regulatory-cards) and eventually the transaction fails
  * using a redirection payment method (e.g. Giropay, SEPA, iDEAL, Sofort, etc.) and eventually the transaction fails
  * using a saved payment method that fails

**FYI:** The intent id retrieved from cache or received as a response from `create_payment_intent` is used only when a new payment method is used. Using saved cards will create a new intent on the server, resulting in the UPE intent being abandoned.

##### Setup Intent

* Open Network tab in browser's dev tools, and visit My account → Payment methods → Add payment method.
* On this page, notice an XHR call to `init_setup_intent`.
* Also confirm that a new cookie `wcpay_upe_setup_intent` is created.
* Reload the page. No fresh XHR call to create_payment_intent should be observed.
* Add a new payment method. The above cookie should be now removed.

##### Scenarios to be tested to verify cookie removal

* New card - successful payment
* New card - declined
* New card - authentication failed
* Saved card - successful payment
* Saved card - authentication failed
* New SEPA - successful payment
* Saved SEPA - successful payment
* Giropay - successful payment
* Giropay - failed payment

For a full sanity testing, it's a good idea to see if the remaining UPE methods are not breaking due with the new changes — Bancontact, iDEAL, Sofort, and Przelewy24.