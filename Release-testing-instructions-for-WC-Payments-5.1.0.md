<!-- - [ ] Tab availability
    - [ ] Settings on & no authorizations
    - [ ] Settings on & authorizations
    - [ ] Settings off & no authorizations
    - [ ] Settings of & authorizations -->

# Improvements to the Authorization and Capture workflow.
There will be a number of improvements when merchants enable "Issue an authorization on checkout, and capture later" option in WP Admin > Payments.

Please find below the instructions to test those improvements.
## Display Uncaptured tab in Transactions page (WP Admin) when there are no results to display.

There will be a new Uncaptured tab in the Transactions page
- Navigate to WP Admin > Payments and enable the setting "Issue an authorization on checkout, and capture later" (you'll find it at the bottom of the page).
- Navigate to Payments > Transactions.
- You'll see that this page now displays two tabs:
    - Transactions
    - Uncaptured (0)
- Click on Uncaptured (0) tab.
- The UI will show a loading state.
- After it finishes loading, you'll see:
//TODO screenshot of the empty auth.table
- Click on three-dots menu and enable Email and Country, disabled by default.
- Check the Email and Country columns are added to the table.
- Navigate to WP Admin > Payments and disable the setting "Issue an authorization on checkout, and capture later" (you'll find it at the bottom of the page).
- Navigate to Payments > Transactions.
    - You'll see that Uncaptured is not visible
    - Transactions tab is not visible. The layout is the same as before the feature was added.


