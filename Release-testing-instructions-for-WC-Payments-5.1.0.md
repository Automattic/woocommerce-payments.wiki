## Client secret encryption toggle

We added a new setting in **Payments > Settings** page, in the **Advanced** section, named *Enable public key encryption*, which is encryption the `public_secret` exposed in the network request made to our server.  

<img src="https://user-images.githubusercontent.com/3295/203002629-6c727441-eddc-432f-9848-0ac6b7453b28.png" width="800">

Run these tests with the setting enabled, and check if the checkout works as expected. 

### Before switching the toggle on 
> **Note:** No need to test this every time, just seeing this once will be enough before activating the toggle 
* Open network tab on chrome developer tools before you switch to the Checkout page.
* Switch to checkout page
* On the response to the `wc-ajax=wcpay_create_payment_intent` or `wc-ajax=wcpay_create_setup_intent` calls, you should see a `data.client_secret` key  with this pattern: `pi_xxx_secret_yyy`

### After switching the toggle: 
* The `data.client_secret` should be seen as encrypted.

### Flows that need testing after enabling the toggle
* [Checkout with normal credit card](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#checkout-with-normal-credit-card)
* [Blocks: Checkout with normal credit card](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#blocks-checkout-with-normal-credit-card)
* [UPE - Regular Checkout](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#regular-checkout)
* [UPE - Manage Payment Methods](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#manage-payment-methods)
* [UPE - Checkout with blocks](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#checkout-with-blocks)
* [Renew subscription](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#renew-subscription)

## Improvements to the Authorization and Capture workflow for merchants.

We have been working on a set of improvements to the authorization and capture workflow. These improvements were hidden behind a feature flag in previous versions. In this version, the feature flag will be enabled by default, making the feature available for all merchants that install it and enable the setting "Issue an authorization on checkout, and capture later".

These improvements include:
* Add an `Uncaptured` tab in the Transactions page. This new tab includes a list of uncaptured transactions. 
* Ability to capture a transaction from the same table, by clicking on 'Capture' button available in every row.
* Ability to capture a transactions from the payment details summary, by clicking on 'Capture' button available.
* Inform the merchant about transactions pending to be captured, showing a counter in the side menu and the Uncaptured tab and displaying a message in the payment details screen.

Please find below the instructions to test these improvements.

### Display Uncaptured tab in Transactions page (WP Admin) when there are no results to display.

- Navigate to `WP Admin > Payments` and enable the setting `Issue an authorization on checkout, and capture later` (you'll find it at the bottom of the page).
- Navigate to `WP Admin > Payments > Transactions`.
- This page now displays two tabs:
    - Transactions
    - Uncaptured (0)
- Click on Uncaptured (0) tab.
- The UI will show a loading state.
- After it finishes loading, you'll see:

<img width="1342" alt="Screen Shot 2022-11-21 at 12 12 55" src="https://user-images.githubusercontent.com/1553182/203036412-36aa1495-b374-4f19-a5e3-1f7cc56d5c3c.png">

- Navigate to `WP Admin > Payments` and disable the setting `Issue an authorization on checkout, and capture later` (you'll find it at the bottom of the page).
- Navigate to `Payments > Transactions`.
    - You'll see that Uncaptured tab is not visible

### Uncaptured tab in Transactions page (WP Admin) when there are results to display.

- Navigate to `WP Admin > Payments` and enable the setting "Issue an authorization on checkout, and capture later" (you'll find it at the bottom of the page).
- As a shopper, purchase at least one order. Make a note of the number of orders you made, and how much did they cost.
- Navigate to WP Admin. Check the side menu. You should see a badge next to the Transactions link, under the Payments menu.
- This badge displays a number that matches the number of orders you just purchased (i.e. 1):

<img width="159" alt="Screen Shot 2022-11-21 at 12 47 34" src="https://user-images.githubusercontent.com/1553182/203044069-28d9991b-7359-41b2-8316-c676d755d623.png">

- Click on `WP Admin > Payments > Transactions`.
- You'll see that this page now displays two tabs:
    - Transactions
    - Uncaptured (X) -> X: represents the number of Uncaptured payments, it should match the number of orders you made.
- Click on Uncaptured (X) tab.
- The UI will show a loading state.
- After it finishes loading, you'll see:

<img width="1339" alt="Screen Shot 2022-11-21 at 12 49 50" src="https://user-images.githubusercontent.com/1553182/203044749-2b014e71-ced6-4e95-ae53-ed3373a22b8d.png">

- Click on three-dots menu at the header of the table and enable Email and Country, disabled by default.
- Check the Email and Country columns are added to the table.
- Scroll down to the bottom of the table.
- You'll see the information that summarizes the content of the table:
    - The number of results. It should match the number of rows in the table, the number shown in the Tab and the number shown in the side menu.
    - The sum of all the amounts coming from the amount of each order (money)

<img width="1279" alt="Screen Shot 2022-11-21 at 12 51 58" src="https://user-images.githubusercontent.com/1553182/203045419-8cbb2575-fe74-4caa-ba78-e790639283ce.png">

- To test the next steps, your test site needs to support multi-currency. You can add a new currency in `WP Admin > Settings > Multi-currency`. Look for the button labeled 'Add Currencies' and add a new one.
- As a shopper, purchase a new order in the currency you just added.
- Go to `WP Admin > Payments > Transactions`.
- Scroll down to the bottom of the table.
- Check:
    - The number of results. It should match the number of rows in the table, the number shown in the Tab and the number shown in the side menu.
    - The sum of all the amounts is **no longer visible**. This is expected, since we cannot add the amounts in two different currencies.

### Navigating the Uncaptured payments results table.

- Navigate to `WP Admin > Payments` and enable the setting `Issue an authorization on checkout, and capture later` (you'll find it at the bottom of the page).
- As a shopper, purchase at least 26 orders. Make a note of the number of orders you made, and how much did they cost.
- Click on `WP Admin > Payments > Transactions`.
- Click on Uncaptured (X) tab.
- The UI will show a loading state.
- After it finishes loading scroll down to the bottom of the table.
- You'll see some pagination controls that allow to navigate the results:
    - Page 1 of 2: It shows in which page you are at the moment and two arrows to move to next/prev. page
    - Go to page: you can jump to a specific page number using this control
    - Rows per page: there is a dropdown that allows to choose the number of results you wish to see per page.

<img width="1279" alt="Screen Shot 2022-11-21 at 12 58 36" src="https://user-images.githubusercontent.com/1553182/203047352-1357e22f-d553-4365-9bed-fee428dc8176.png">

- Using this controls, navigate the results and make sure that the table displays results correctly.
- Click in the order column of row and check that it takes you to the order details screen.
- Navigate back to the Uncaptured tab
- Click in any column of the row except the one that contains the order identifier and check that it takes you to the payment details summary screen.

### Capture a payment from the Uncaptured payments results table
- Navigate to `WP Admin > Payments` and enable the setting `Issue an authorization on checkout, and capture later` (you'll find it at the bottom of the page).
- As a shopper, purchase two different orders.
- Click on `WP Admin > Payments > Transactions`.
- Click on Uncaptured (X) tab.
- The UI will show a loading state.
- Focus on one single row in the table. You'll notice a Capture button in Action column

<img width="1279" alt="Screen Shot 2022-11-21 at 13 00 25" src="https://user-images.githubusercontent.com/1553182/203047843-36a3e377-4a75-40c1-9044-7512cd211a24.png">

- Take a note of the order and click on Capture button. Notice the button shows a loading state.
- After a few moments, the table will reload.
- Check that the payment you just clicked is no longer present in the table.
- Check that the total number of payments is updated (one less) at the bottom of the table.
- Check that the total number of payments is updated (one less) in the uncaptured tab.
- Click on Transactions tab.
- Check that the order you just captured is listed in the transactions table.
- Navigate to `WP Admin > Payments` and **disable** the setting `Issue an authorization on checkout, and capture later` (you'll find it at the bottom of the page).
- Navigate to `WP Admin > Payments > Transactions`.
- Check that the Uncaptured tab is still available even you just disabled the setting `Issue an authorization on checkout, and capture later` (we don't want the merchant to miss the payment even if they disable it)
- Click the Uncaptured tab. Check that there is one authorization listed.
- Click on the Capture button.
- Once the order is captured, check that there is a success message shown at the bottom of the page and check that the Uncaptured tab is no longer visible.

### Capture a payment from the payment details screen

- Navigate to `WP Admin > Payments` and enable the setting `Issue an authorization on checkout, and capture later` (you'll find it at the bottom of the page).
- As a shopper, purchase an order.
- Click on `WP Admin > Payments > Transactions`.
- Click on Uncaptured (X) tab.
- Click in any column of the row except the one that contains the order identifier and check that it takes you to the payment details summary screen.
- Check there's a new section below the Payment summary information

<img width="1054" alt="Screen Shot 2022-11-21 at 13 03 14" src="https://user-images.githubusercontent.com/1553182/203048540-3d891e6c-a91d-4f6d-bc32-b680aafc8fa1.png">

- The new section should contain:
    - A text that informs the merchant that the payment should be captured before a certain date
    - The deadline date. Add 7 days to the order creation date, and the result should match the one you see.
    - A button labeled 'Capture'
- Click on the Capture button.
- Check that it transitions to a loading state.
- Verify that there is a message informing the user that the payment was captured sucessfully.
- Verify that the timeline information is updated correctly:
    - A payment of $X.XX USD was successfully charged (contains fee information as well).
    - $XX.XX USD was added to your Nov XX, 2022 deposit.
    - Payment status changed to Paid.
- Refresh the page and check that the counter of pending authorizations is updated correctly in the side bar.
- Navigate to WP Admin > Payments > Transactions.
- Verify that the counter is updated on Uncaptured tab
- Click on Uncaptured tab:
    - Verify that the list of authorizations is updated, it should show one less item (the one you just captured)
    - Verify that the summary information at the bottom is correct.
  


















