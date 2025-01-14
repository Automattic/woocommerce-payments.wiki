# Persist reporting table column visibility in user preferences

[PR #10052](https://github.com/Automattic/woocommerce-payments/pull/10052)

Ideally, this test should be done after all critical tests so that there will be multiple types of payment methods. 

* Open the following reporting list views
	* Payments → Transactions
	* Payments → Disputes
	* Payments → Payouts
* For each, click the three-dot menu in the top-right of the table.
    <img width="1205" alt="image" src="https://github.com/user-attachments/assets/aa3203b2-7dc4-42bd-9acf-d806d98dd37d" />
* Toggle on/off some columns.
* Ensure these changes persist between browser sessions (e.g. login to WP-admin with another incognito mode tab).