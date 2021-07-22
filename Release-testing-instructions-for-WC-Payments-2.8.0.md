## Test UPE "early-access" flow

The feature consists on providing merchants an early access to the UPE checkout.  
They can enable/disable the feature, which allows to enable/disable the UPE checkout flow.  
Merchants can opt-in to get early access to UPE checkout by either:
- WooCommerce > Home > "Boost your sales by accepting new payment methods" inbox notice
- WooCommerce > Home, "Things to do next" > "Boost your sales by accepting new payment methods" onboarding task
- WooCommerce > Settings > Payments > WCPay > "Payments accepted on checkout" section

**PLEASE NOTE**: enabling/disabling UPE via the WCPay Dev tool (or manually via `wp_options`) _could_ cause some issues where the settings might not save due to invalid payment methods added. We recommend using the UI to enable UPE in order to have the best consistent state.

### WCPay settings > "Payments accepted on checkout" section
https://d.pr/i/2aCFpr
- Displays in 2 different ways when UPE is enabled/disabled
- On first installation, it allows to enable UPE through the "Enable in your store" CTA, which redirects to the onboarding step
- Once UPE is enabled
  - The checkout experience is updated with the selected payment methods (see "Test UPE" section of the testing instructions)
  - Merchant can add payment methods via the "Add payment methods" button
    - The payment methods in the modal show the correct fees
  - Merchant can remove payment methods via the "trash" icon on each payment method
  - At least one payment method needs to be enabled in order for the trash icon to be present
  - After a payment method has been added/removed, settings need to be saved
  - Merchant can leave feedback via survey or can disable UPE via hamburger menu at the top right of the section
    - Feel free to submit the survey with "test" in the comments
  - Disabling UPE allows merchant to also leave feedback
    - Feel free to submit the survey with "test" in the comments
  - Disabling UPE removes all the non-UPE payment methods, only leaving "card" enabled
  - Disabling UPE restores the checkout experience
  - Disabling UPE allows to re-enable it via the "Enable in your store" CTA

### Inbox notice
https://d.pr/i/2jFGpg
- It is present on new installation or on upgrade
- It does not display if the merchant enabled UPE checkout
- Clicking "Enable on your store" enables UPE and redirects to the second step of the onboarding task

### Onboarding task
https://d.pr/i/4lD9QT
- It is marked as "completed" when the merchant has reached the third step and UPE has been enabled
- If UPE is enabled > disabled again, task is marked as not completed, and starts from step 1
- When opened:
  - It goes to the first step if UPE has not been enabled yet (either through settings or through inbox notice)
  - It goes to the second step if UPE has been enabled (either through settings or through inbox notice) or the merchant has already completed the task
  - It never goes directly to the third step
- The second step pre-selects all the available EU payment methods
  - The payment methods show the correct fees
- On the second step, if a payment method has been un-selected (but it was added before), it is removed from checkout
- It allows to complete the second step only when at least one payment method has been selected

## Test UPE
All of the following scenarios are to test the new UPE from Stripe. All of the tests will require UPE to be enabled. The easiest way to do this is with the WCPay Dev plugin. Visit the WCPay dev plugin page and check the Enable UPE checkout option and submit. Alternatively, in the database, add `_wcpay_feature_upe` with a value of 1, to the `wp_options` table. In addition to having UPE enabled, the tests require at least one regular product and one subscription product in the store.

**Regular Checkout**
* Add regular product to cart and go to checkout as a guest.
* Confirm that UPE fields are displayed.
* Attempt submitting with missing credit card fields and confirm errors are displayed.
* Attempt to submit with invalid credit card fields and confirm errors are displayed.
* Provide complete and accurate credit card fields and checkout.
* Confirm order complete page is shown.
* In the admin area, under WooCommerce > Orders, confirm that the latest order was created successfully.
* Under transactions, confirm that the transaction details are recorded successfully. 

**Saved Payment Method**
* Add regular item to cart and go to checkout as a logged in user.
* Confirm that UPE fields are displayed.
* Provide complete and accurate credit card fields.
* Check the save payment method option and checkout.
* Confirm order complete page is shown.
* In the admin area, under WooCommerce > Orders, confirm that the latest order was created successfully.
* Under transactions, confirm that the transaction details are recorded successfully. (There is a known issue here that customer data is not recorded.)
* Back as a customer, add another item to cart and go to checkout to confirm that the saved payment method is displayed.
* Confirm you can successfully checkout with that saved payment method.

**Pay for Order Flow**
* Create an order from WooCommerce > Orders > New Order. Or change an existing order to 'Pending Payment'
* Click on 'Customer Payment Page', You should see UPE form.
* Note: There is a bug here, not related to UPE that always show the form, even when 'Use a new payment method' is not selected.
* Select 'Use a new payment method', fill the form but do not fill some of the inputs.
* Click on 'Pay for Order', check that you see the errors displayed.
* Fill out the form, check the box 'Save payment information to my account for future purchases.', click on 'Pay for Order', verify the order is placed.
* Check that the payment method has been saved, for example from My Account > Payment Methods.
* Set the order again to Pending Payment and test with a card that requires confirmation (4000002500003155).
* Test without saving the payment method.

**Subscription with UPE**
* Install and enable the Subscriptions plugin.
* Create a subscription product.
* Add the subscription product to the cart and continue with checkout.
* Checkout and confirm the subscription was successfully processed in the admin area.
* Confirm that the subscription was processed successfully from the customer's My Account > Subscriptions area.
* Check ability to renew now on subscription.
* Change renewal date to be sooner if desired (min of 1 hour ahead) and confirm subscription automatically renews.

**Manage Payment Methods**
* As a logged in user, go to My Account > Manage Payments > Add Payment Method
* Select WooCommerce Payments, verify UPE iFrame is displayed
* Enter all the fields, click on Add Payment Method. 
* Check that you are redirected to Manage Payments, there is a notice indicating the Payment Method was added and that you see it on the list.
* Check that you can checkout using the newly saved payment method. 
* Go back to Manage Payment Methods, check that you can set the payment method as default and delete it. 

**Giropay Checkout**
* Change store currency to Euros
* Add Giropay payment method from WooCommerce > Settings > Payments > Payment Methods
* Add a regular product to cart
* Go to checkout, confirm UPE fields are displayed with option to select Giropay.
* Select Giropay and checkout
* Approve the transaction from the Stripe test page
* Confirm order complete page is shown.
* In the admin area, under WooCommerce > Orders, confirm that the latest order was created successfully.
* Under transactions, confirm that the transaction details are recorded successfully.

**Sofort Checkout**
* Change store currency to Euros
* Add Sofort payment method from WooCommerce > Settings > Payments > Payment Methods
* Add a regular product to cart
* Go to checkout, confirm UPE fields are displayed with option to select Sofort.
* Select Sofort and a valid country and checkout
* Approve the transaction from the Stripe test page
* Confirm order complete page is shown.
* In the admin area, under WooCommerce > Orders, confirm that the latest order was created successfully.
* Under transactions, confirm that the transaction details are recorded successfully.


## Ensure Payment Request Buttons are hidden when there are unsupported items in the cart

> **Note:** This test requires the [Advanced Shipping Packages plugin](https://woocommerce.com/products/woocommerce-advanced-shipping-packages/). You'll find instructions on how to install it in the WooCommerce Payments v2.8.0 call for testing.

There are several steps to performing this test:

1. [Create 2 different shipping methods](#create-2-different-shipping-methods)
1. [Create 2 different shipping classes](#create-2-different-shipping-classes)
1. [Create 2 different shipping packages](#create-2-different-shipping-packages)
1. [Assign shipping classes to 2 distinct products](#assign-shipping-classes-to-2-distinct-products)
1. [Ensure Payment Request Buttons are hidden under the right conditions](#ensure-payment-request-buttons-are-hidden-under-the-right-conditions)

### Create 2 different shipping methods

1. Navigate to **WooCommerce > Settings > Shipping**.
1. Create a new Shipping Zone if one does not exist, otherwise modify a shipping zone that already exists.
1. Click the **Add shipping method** button and create a **Free shipping** shipping method.
1. Click the **Add shipping method** button and create a **Flat rate** shipping method. The rate can be any value greater than 0.

Example result:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/13835680/126429401-efffa11d-c977-4f90-a5e1-46b68fd37aab.png">

### Create 2 different shipping classes

1. Navigate to **WooCommerce > Settings > Shipping > Shipping Classes**.
1. Click **Add shipping class**.
1. Choose any name, slug, and description.
1. Add another shipping class by repeating steps 2 and 3.
1. Click **Save shipping classes**.

Example result:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/13835680/126429648-c9e2f069-939d-4b5e-b295-e66eee7c8556.png">

### Create 2 different shipping packages

1. Navigate to **WooCommerce > Settings > Shipping > Packages**.
2. Click **Add shipping package**.
3. Fill in the **title** with any value.
4. Add a **Shipping package condition** where _[Contains shipping class] [Equal to] [<shipping_class>]_
5. Fill in the **Package name** with any value.
6. Add a **Shipping package settings & content condition** where _[Shipping class] [Equal to] [<shipping_class>]_. Make sure the value of `<shipping_class>` here is the same as in the previous condition.
7. Click **Publish**.

<img width="700" alt="image" src="https://user-images.githubusercontent.com/13835680/126429962-d5fd8c35-f1ad-4a1e-9a32-9bd622fe0c8f.png">

8. Now repeat the process and create a second shipping package, but make sure you use a different value for `<shipping_class>`.

Example result:

<img width="700" alt="image" src="https://user-images.githubusercontent.com/13835680/126429735-a0985f2d-0f67-43c9-bcd0-8a1cffbef7a2.png">

### Assign shipping classes to 2 distinct products

1. Navigate to **Products > All Products**.
1. Choose 2 different products (e.g. Beanie and Sunglasses)
1. Assign each product a different shipping class (you'll find this under **Product Details > Shipping**)

<img width="700" alt="image" src="https://user-images.githubusercontent.com/13835680/126430503-d373f6ef-95bd-4a97-a557-184c898e1270.png">

4. Click **Update** after you've assigned a product its shipping class.

### Ensure Payment Request Buttons are hidden under the right conditions

1. Add both products with the shipping classes you just created to the cart.
1. Navigate to the Cart page.
1. Make sure that no PRBs are visible.
1. Navigate to the product page of one of the products with one of the shipping classes you created.
1. Make sure that the PRB is visible.
1. Remove 1 of the items from the cart.
1. Reload the product page you're currently on.
1. Make sure the PRB is visible.
1. Navigate to the cart page.
1. Make sure the PRB is visible.
1. Remove the last item from the cart.
1. Add 1 or more items to the cart that you **did not** associate with a shipping package.
1. Navigate the cart page.
1. Make sure the PRB is visible.