## Test Fraud and Risk tools

### 1. Create site
Create a new site, complete the setup wizard, and select USD as the store currency and LA, USA as the store address. 

### 2. Enable the fraud protection feature by running 
`npm run wp option update wcpay_fraud_protection_settings_active 1`

### 3. Discoverability banner view (Release only, will be removed when moved over)
1. Navigate to the WCPay Overview page: /wp-admin/admin.php?page=wc-admin&path=%2Fpayments%2Foverview.
1. Inspect the banner. It should look like this:
![](https://user-images.githubusercontent.com/60988591/225720197-e4241ac2-5099-4af2-8326-e2a4150385a5.png)
1. Click the 'Learn more' button. You should be directed to the WCPay settings screen. Once the components finish loading, you should see the screen smoothly scroll down to the Fraud Protection section.
1. Go back to the WCPay Overview page: /wp-admin/admin.php?page=wc-admin&path=%2Fpayments%2Foverview.
1. Click 'Remind me later'. The banner should disappear.
1. The patch sets the reminder timestamp to one minute in the future. So quickly click the Deposits link just below the Overview link in the left sidebar. Once the Deposits screen loads, click back to the Overview screen. The banner should not appear. Now click back to the 9. 10. Deposits screen and wait until the minute has fully elapsed.
1. After 3 days has passed, click the Overview link in the sidebar. The banner should appear.
1. Once you visit the Overview screen after clicking the 'Remind me later' button three times, the banner should appear, but this time it should include a 'Don't show me this again' button. The banner should look like this:

![](https://user-images.githubusercontent.com/60988591/225721579-14a14ed6-e028-4b97-bcd5-0c974d756c06.png)

10. Click the 'Don't show me this again' button. The banner should disappear. Now click around to different admin screens and the Overview screen periodically for the next minute. You should not see the banner render on the Overview screen any more.

#### Mobile testing
Delete the banner's option from the database: `npm run wp option delete wcpay_frt_discover_banner_settings`
Visit your site on mobile and log into the admin.
Navigate to the WCPay Overview page: /wp-admin/admin.php?page=wc-admin&path=%2Fpayments%2Foverview.
Inspect the banner. It should look something like this:

1. ![](https://user-images.githubusercontent.com/60988591/225724298-bf63e5bd-6894-4b76-af82-0c2fea125cd9.png)
1. Click the 'Learn more' button. You should be directed to the WCPay settings screen. Once the components finish loading, you should see the screen smoothly scroll down to the Fraud Protection section.
1. Go back to the WCPay Overview page: /wp-admin/admin.php?page=wc-admin&path=%2Fpayments%2Foverview.
1. Click 'Remind me later'. The banner should disappear.
1. The patch sets the remindMeAt timestamp to one minute in the future. So quickly click the Deposits link just below the Overview link in the left sidebar. Once the Deposits screen loads, click back to the Overview screen. The banner should not appear. Now click back to the Deposits screen and wait until the minute has fully elapsed.
1. After 3 days has passed, click the Overview link in the sidebar. The banner should appear.
1. Repeat steps 5 through 7, two more times.
1. Once you visit the Overview screen after clicking the 'Remind me later' button three times, the banner should appear, but this time it should include a 'Don't show me this again' button. The banner should look like this:

![](https://user-images.githubusercontent.com/60988591/225725361-5c939b87-9732-41ce-a413-6b70d0aee295.png)

8. Click the 'Don't show me this again' button. The banner should disappear. Now click around to different admin screens and the Overview screen periodically for the next minute. You should not see the banner render on the Overview screen any more.

### 4.  Fraud tools welcome tour (Release only, will be removed when moved over)
1. Go to Payments > Settings
1. The welcome tour should pop up
1. Go through the tour steps and finish it – or click on the close button
1. Refresh the page – it shouldn't pop up again
1. Check the welcome tour flag by running `npm run wp option get wcpay_fraud_protection_welcome_tour_dismissed` – it should return 1
1. If you want to test it again, run the following command: `npm run wp option update wcpay_fraud_protection_welcome_tour_dismissed 0`
1. Refresh the page – the tour should pop up again.


### 5. Main feature setting panel
Login into the admin of your site and visit the WCPay settings screen: `/wp-admin/admin.php?page=wc-settings&tab=checkout&section=woocommerce_payments`

The fraud protection section should now be rendered below the deposits section.
<img width="795" alt="Screenshot 2023-03-22 at 07 50 35" src="https://user-images.githubusercontent.com/1713474/226813975-9bb7271e-9d0c-497d-b279-f179faa1b2d9.png">

Check that there are no errors in the browser console.
Check the text and layout in the fraud protection section looks fine.
Click the question mark icon beside each option under the payment risk level to ensure that the correct modal displays.
Ensure that modals close when clicking 'Got it' button, 'X' close button, and clicking outside of the modal.

#### Currency changes are reflected
Navigate to the WooCommerce general settings page and change you currency to a currency other than USD.

Navigate back to the WCPay settings page and open each fraud protection modal by clicking on the question mark symbol '?'. The rule referencing $1,000.00 should now show a slightly modified text mentioning the equivalent of $1,000.00 in $store_currency.

#### Check the section on mobile. 

Tunnel your local client site to reach it via the public internet.

Visit your client site on your smartphone and login as the administrator.

Navigate to the WCPay settings screen and scroll to the bottom of the page.

Evaluate the section on mobile:
- Check the text and layout for issues.
- Click the question mark icon beside each option to ensure the correct modal displays.
- Ensure that modals close when clicking 'Got it' button and the 'X' close button.

### 6. Advanced section
1. Go to WCPay Settings, and you should see the Fraud Protection section at the bottom of the page (before the advance link).
1. Check if the section contains the "Advanced" checkbox, with the description matching the Figma design.
1. Check if the "Configure" button is only enabled when the advanced protection level is selected.
1. Check if the "Configure" button when clicked sends you to the Advanced protection settings page.
1. Check if the design of Advanced protection settings matches with the Figma design (Don't bother about the container width's and text breaking on different parts, because that's designed for different screen sizes).
1. Check if enabling/disabling some settings are saved when you click the "Save Changes" button, and not immediately saved by changing the values.
1. Check the save isn't triggered when there are some validation errors on forms containing extra fields, such as "Order velocity", "Purchase price threshold" and "Order item count" rules. The warnings will display a yellow box, and the errors will display a red box at the top of the page.

### 7. New tabs on the transactions page
1. Perform some payments that should be blocked or put on hold by the rule engine
1. Go to Payments > Transactions
1. You should see 4 tabs: "Transactions", "Uncaptured", "Risk review", and "Blocked"
![](https://user-images.githubusercontent.com/16882226/226800597-e687aa2b-580a-45bf-bc32-373ea7835034.png)

4. Explore both "Risk review" and "Blocked" tabs
- You can tweak the per_page query param in order to trick the pagination
- It is possible to search by order id and customer name
- Try to sort columns
- Click on the download button
- Make sure the pagination works

## Test Cancel Confirmation Modal

1. Test Cancel Confirmation Modal
1. Place an order.
2. On the admin dashboard 'Edit Order' screen, select "Cancelled" from the Order Status dropdown
3. A confirmation modal should be displayed with the option to "Do Nothing" or "Cancel Order", which warns the merchant that Cancel order will not refund the customer.
4. On click of Do Nothing, the order status dropdown is reset back to its previous status, on click of Cancel Order, it is retained as Cancelled.
5. If the order does not have any amount to be refunded (not successfully placed/ already refunded), the modal should not be displayed.

2. Regression testing of Refund Confirmation Modal
- When user clicks on Refund, the refund Confirmation Modal should be displayed as before and user can Cancel or choose to Refund the order before changing status to Refund
- If the order is already refunded, show an error. (styling of error message is changed)


