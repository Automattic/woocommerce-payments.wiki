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

# Introduce Advance filters on the disputes page
### Expected outcome
The data in the Disputes list can be filtered by applying filters from the `Advanced filters` drop-down.

#### Testing instructions
**Prerequisites**
You need some disputes data to be shown in the table. To do so you can create a number of orders in test mode and pay for them using one of [Stripes's testing cards](https://stripe.com/docs/testing#disputes) i.e: `4000000000000259`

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