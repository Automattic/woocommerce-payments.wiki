# Changes to express checkouts settings section and second-level pages

#### Expected outcome

The settings page express checkouts section should display a simple Apple/Google Pay card where the option can be toggled on and off. All other Apple/Google Pay settings should be consolidated into a second-level settings page, accessible via a `Customize` link.

#### Testing instructions

- Go to **Payments > Settings` via WP-Admin
- Ensure you see a simple Apple Pay / Google Pay card next to the Express Checkouts section: https://cloudup.com/cpr7FuUx-l3
- Make sure the Apple Pay / Google Pay checkbox is selected and save settings
- From the front end, add an item to the cart, go to checkout, and attempt to checkout with Apple Pay (safari).
- From the front end, add an item to the cart, go to checkout, and attempt to checkout with Google Pay (chrome).

##### Second level settings pages

- Back in WooCommerce Payments settings, select the 'Customize' link next to Apple Pay / Google Pay
- Ensure you are directed to the Apple Pay / Google Pay second-level settings page: https://cloudup.com/cWbwMtg-sBH
- Ensure you can toggle/change the various checkbox and radio fields and saves persist these changes
- Ensure changing these settings impacts the Apple Pay and Google Pay buttons on the front-end