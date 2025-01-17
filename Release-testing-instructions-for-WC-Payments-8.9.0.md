# Persist reporting table column visibility in user preferences

https://github.com/Automattic/woocommerce-payments/pull/10052

Ideally, this test should be done after all critical tests so that there will be multiple types of payment methods. 

* Open the following reporting list views
	* Payments → Transactions
	* Payments → Disputes
	* Payments → Payouts
* For each, click the three-dot menu in the top-right of the table.
    <img width="1205" alt="image" src="https://github.com/user-attachments/assets/aa3203b2-7dc4-42bd-9acf-d806d98dd37d" />
* Toggle on/off some columns.
* Ensure these changes persist between browser sessions (e.g. login to WP-admin with another incognito mode tab).

# Improve loading experience in embedded KYC

https://github.com/Automattic/woocommerce-payments/pull/10136

* Reset the account if you have one
* Kick off new account onboarding
* Observe that MOX is now one step and no back button is present, header is updated according to the design

<img width="1705" alt="image" src="https://github.com/user-attachments/assets/8866c2e1-0cd7-49af-bfee-2616c99780c7" />

* Pick MOX params and proceed
* Verify you can see the loader (Stripe Spinner)

<img width="1702" alt="image" src="https://github.com/user-attachments/assets/528b0611-de10-49d6-bf91-60a73cc27c2f" />

* After that, you should see Stripe embedded component

<img width="1689" alt="image" src="https://github.com/user-attachments/assets/cb2a087b-4a27-44de-864a-18e5fce0067b" />

* Proceed with Stripe embedded KYC until the end (after summary step). Verify you can see the loader while information is being submitted

<img width="1696" alt="image" src="https://github.com/user-attachments/assets/9589e66b-9e37-4438-9603-8fbc921817e3" />

* You should get redirected to the overview page

# Added currency code to fee breakdown when currency symbol is same

https://github.com/Automattic/woocommerce-payments/pull/10138

1. Set your store's default currency to **USD**.
2. Enable multi-currency and add **EUR** and **CAD** to your store.
3. Place an order in **USD** and check the order notes:
   - The fee breakdown should display the currency symbol without the currency code.
   - Verify the same in the transaction details page by clicking the intent ID in the order note.
4. Place an order in **EUR** and check the order notes:
   - The fee breakdown should display the currency symbol without the currency code.
   - Verify the same in the transaction details page by clicking the intent ID in the order note.
5. Place an order in **CAD** and check the order notes:
   - The fee breakdown should show both the **CAD** and **USD** currency codes alongside their respective symbols in the relevant sections.
   - Verify the same in the transaction details page by clicking the intent ID in the order note.

# Branding updates in WooPayments

https://github.com/Automattic/woocommerce-payments/pull/10165

* Reset the WooPayments account if you have one using overview page
* Navigate to Payments Connect page `/wp-admin/admin.php?page=wc-admin&path=%2Fpayments%2Fconnect`. Take a look at the logo, it should match the Figma design 

<img width="1477" alt="image" src="https://github.com/user-attachments/assets/275111c4-fd4a-438b-bdfd-10e970f54d25" />

* Click Verify business details, you should get redirected to MOX. Check that Woo logo is updated.

<img width="1728" alt="image" src="https://github.com/user-attachments/assets/c5a4a389-217c-4b0d-a524-28fb7e0a66eb" />

* Put the next params: Individual, Software, More than 100M and more than 6 months (to get non-progressive account).
* Proceed with Stripe embedded KYC and get redirected to the overview page
* Navigate to the WooPayments settings. Check that there is no WooPayments banner

<img width="1477" alt="image" src="https://github.com/user-attachments/assets/36d5ac3b-1550-4cc5-9b9a-2cae88b5e7ca" />

* Scroll down to Express Checkouts. Check WooPay icon

<img width="1160" alt="image" src="https://github.com/user-attachments/assets/d3289790-0c97-4ece-b6f9-949d71306b52" />

* Click Customize on WooPay. Check that no banner exists there too and WooPay icon is updated

<img width="1475" alt="image" src="https://github.com/user-attachments/assets/6fdbfed0-cbe7-4a49-b1eb-8f7ea3fd9fcb" />