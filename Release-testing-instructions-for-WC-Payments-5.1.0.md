<!-- - [ ] Tab availability
    - [ ] Settings on & no authorizations
    - [ ] Settings on & authorizations
    - [ ] Settings off & no authorizations
    - [ ] Settings of & authorizations -->

# Improvements to the Authorization and Capture workflow.
There will be a number of improvements available when merchants enable "Issue an authorization on checkout, and capture later" option in WP Admin > Payments.

Please find below the instructions to test those improvements.
## Display Uncaptured tab in Transactions page (WP Admin) when there are no results to display.

There will be a new Uncaptured tab in the Transactions page
- Navigate to WP Admin > Payments and enable the setting "Issue an authorization on checkout, and capture later" (you'll find it at the bottom of the page).
- Navigate to WP Admin > Payments > Transactions.
- You'll see that this page now displays two tabs:
    - Transactions
    - Uncaptured (0)
- Click on Uncaptured (0) tab.
- The UI will show a loading state.
- After it finishes loading, you'll see:
//TODO: screenshot of the empty auth.table
- Click on three-dots menu and enable Email and Country, disabled by default.
- Check the Email and Country columns are added to the table.
- Navigate to WP Admin > Payments and disable the setting "Issue an authorization on checkout, and capture later" (you'll find it at the bottom of the page).
- Navigate to Payments > Transactions.
    - You'll see that Uncaptured tab is not visible
    - Transactions tab is not visible.

## Uncaptured tab in Transactions page (WP Admin).

There will be a new Uncaptured tab in the Transactions page

- Navigate to WP Admin > Payments and enable the setting "Issue an authorization on checkout, and capture later" (you'll find it at the bottom of the page).
- As a shopper, purchase an order(s). Make a note of the number of orders you made, and how much did they cost.
- Navigate to WP Admin. Check the side menu. You should see a badge next to the Transactions link, under the Payments menu.
- This badge displays a number that matches the number of orders you just purchased (i.e. 1)
// TODO: screenshot of the side menu with the badge.
- Click on WP Admin > Payments > Transactions.
- You'll see that this page now displays two tabs:
    - Transactions
    - Uncaptured (X) -> X: represents the number of Uncaptured payments, it should match the number of orders you made.
- Click on Uncaptured (X) tab.
- The UI will show a loading state.
- After it finishes loading, you'll see:
//TODO: screenshot of the filled auth.table
- Scroll down to the bottom of the table.
- You'll see some summary information there:
    - The number of results. It should match the number of rows in the table, the number shown in the Tab and the number shown in the side menu.
    - The sum of all the amounts coming from the amount of each order (money)
//TODO: screenshot of summary information

// TODO: Add multicurrency scenario

## Navigating the Uncaptured payments results table

- Navigate to WP Admin > Payments and enable the setting "Issue an authorization on checkout, and capture later" (you'll find it at the bottom of the page).

- As a shopper, purchase at least 26 orders. Make a note of the number of orders you made, and how much did they cost.

- Click on WP Admin > Payments > Transactions.

- Click on Uncaptured (X) tab.

- The UI will show a loading state.

- After it finishes loading, you'll see:
//TODO: screenshot of the filled auth.table

- Scroll down to the bottom of the table.

- You'll see some pagination controls that allow to navigate the results:
    - Page 1 of 2: It shows in which page you are at the moment and two arrows to move to next/prev. page
    - Go to page: you can jump to a specific page number using this control
    - Rows per page: there is a dropdown that allows to choose the number of results you wish to see per page.
//TODO: screenshot of pagination controls

- Using this controls, navigate the results and make sure that the table displays results correctly.

## Capture a payment from the Uncaptured payments results table

- Navigate to WP Admin > Payments and enable the setting "Issue an authorization on checkout, and capture later" (you'll find it at the bottom of the page).

- As a shopper, purchase at least one order.

- Click on WP Admin > Payments > Transactions.

- Click on Uncaptured (X) tab.

- The UI will show a loading state.

- Focus on one single row in the table. You'll notice a Capture button in Action column

//TODO: screenshot of Capture cta.

- Take a note of the payment and click on Capture button. Notice the button it shows loading state.
- After a few moments, the table will reload.
- Check that the payment you just clicked is no longer present in the table.
- Check that the total number of payments is updated (one less)
-







