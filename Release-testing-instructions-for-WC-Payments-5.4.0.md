## Fix TOS acceptance can prevent saving settings or accessing the account dashboard [PR #5414](https://github.com/Automattic/woocommerce-payments/pull/5414)

Currently, if the merchant leaves the Stripe KYC immediately (before entering their phone number and 2FA, selecting country), they are not able to get back to the payments connect page, save their settings and complete the onboarding by generating a new link using the `Update WooCommerce Payments business details` task. See screenshots and steps to reproduce [here](https://github.com/Automattic/woocommerce-payments/issues/5275#issuecomment-1372575369).

This PR is aimed at allowing our merchants to finish the Stripe KYC if they have left it immediately (before entering their phone number and 2FA, selecting country). This is done by treating those customers as new and navigating them to the connect page if they have left the onboarding immediately.

### Testing steps

* Navigate to the payments connect page (WP Admin > Payments). Verify it can be opened and click Finish Setup.
* Right after Stripe KYC starts, write down / memorize the stripe account id (we'll need it to compare during the next steps). Leave the onboarding immediately by clicking "Back" in the browser (and refresh the page).
* You should get back to the payments connect page again. Click Finish Setup and verify that it's **the same Stripe account**.
* Now enter your phone, pass 2FA and select a country. Click continue and leave the onboarding.
* Verify you are able to open the payments overview page.
* Verify you can generate a login link by clicking Update near the `Update WooCommerce Payments business details` task. The Stripe Express dashboard should open.
* Verify you can save account settings in WP Admin > Payments > Settings (after setting up the customer bank statement).
* Update all the details in Stripe Express and verify that account can accept payments and support deposits (account status is complete).
* Check happy path without leaving the Stripe KYC: onboard one more Stripe account, but now don't leave the Stripe KYC, fill it out successfully, and check that the account status is complete.

## Generate mandates only for INR
##### Initial setup
- Enable `Allow Switching` and `Early Renewal` in WooCommerce Subscriptions settings.
- Create three simple subscriptions: free, $100, and $200 USD.
- Create a grouped product and include these three products under `Linked products > grouped products`. This allows switching between the subscriptions.

##### Switching from a free subscription to a paid one
- Place an order in USD for the free subscription.
- Go to **My account → Subscription**, open your new subscription, and click on `Upgrade or Downgrade`. This will take you to the grouped product page where you can select a new plan.
- On the plan selection page, choose a paid subscription.
- Complete the checkout.
- It should work without any issue.

##### Switching between paid subscriptions
- Place an order in USD for the $100 subscription.
- Go to **My account → Subscription**, open your new subscription, and click on `Upgrade or Downgrade`. This will take you to the grouped product page where you can select a new plan.
- On the plan selection page, choose the $200 subscription.
- Complete the checkout.
- It should work without any issue.

##### INR renewal
- Place an order in INR for the $200 USD subscription using card `4000003560000123`.
- Wait a minute for the mandate to be active.
- Go to **WooCommerce → Status → Scheduled Actions → Pending** and filter by `woocommerce_scheduled_subscription_payment`.
- Run the hook where subscription_id matches the subscription you have just created.
- Wait patiently for Stripe webhook 🕙 (~10 min).
- The renewal order notes should match:
<img width="270" alt="203037780-3c213e65-9875-4b3a-b6b9-b8337d6c4feb" src="https://user-images.githubusercontent.com/7670276/214047502-d4a16ec9-3d35-4cbc-852f-d6920f17e790.png">

## Update Business Details Task needs more context

1. On a new store which doesn't have a WC Payments account yet, ensure that [dev mode](https://woocommerce.com/document/woocommerce-payments/testing-and-troubleshooting/dev-mode/) is enabled.
2. Start the onboarding by clicking `Payments` on the WC Admin menu, then `Finish Setup`.
3. You should be redirected to Stripe. Create a new US account using test data. When prompted for the address, enter the following value into the address fields (make sure to use the exact values, or this won't work):

*Line 1*: `address_no_match`
*Line 2*: leave blank (don't enter anything)
*City*: New York
*State*: New York
*ZIP*: 10001

4. Finish the account setup. After it is done, you will be redirected back to WCPay.
5. Go to `Payments > Settings` and change the "Customer Bank Statement" field (it doesn't matter what you change it to), then click `Save Changes`.
6. Go to `Payments > Overview`, and you should see a task item similar to the following:

<img width="741" alt="Screenshot 2023-01-24 at 16 42 18" src="https://user-images.githubusercontent.com/11770181/214354192-e6e4f278-0067-4ccf-a25b-4844f8fc7548.png">

7. Clicking `More Details will open a modal that looks like this:


<img width="771" alt="Screenshot 2023-01-24 at 16 42 24" src="https://user-images.githubusercontent.com/11770181/214354268-55e11a1c-5730-4886-92fc-fcb01f4d0a7b.png">

8. Clicking `Update business details` will take you to the Stripe Express dashboard.