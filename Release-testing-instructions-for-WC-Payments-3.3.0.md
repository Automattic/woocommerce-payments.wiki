# Add order notes and update order status when disputes are created or closed

#### Expected outcome

- An order note is created when:
  - A dispute is created
  - A dispute is closed
  - Dispute funds have been withdrawn
  - Dispute funds have been reinstated
- An orders status is changed to:
  - `on-hold` when a dispute is created
  - `completed` when a dispute is closed and the dispute is not a loss
  - `refunded` when a dispute is closed and the dispute is a loss

#### Testing Instructions

* Purchase a product using a [dispute-specific test card](https://stripe.com/docs/testing#disputes)
* Navigate to the order page as admin (WooCommerce > Orders)
* Ensure the order has been set to `on-hold` and there is an order note indicating a dispute was created and that links to the correct dispute page
* Using the dispute link in the order note, navigate to the dispute page and make sure everything looks good
* Accept the dispute
* Navigate back to the order page as admin
* Ensure there is a new order note indicating the dispute was closed and the order has an appropriate status
* Repeat steps 1-4 above
* This time Challenge the dispute, being sure to include the string winning_evidence in the Additional Information field
* Again, navigate to the order page and confirm the order status (`completed`) and note
* Repeat steps 1-4 once more
* Again, Challenge the dispute, being sure to include the string losing_evidence in the Additional Information field
* Again, navigate to the order page and confirm the order status (`refunded`) and note

___ 

# Display risk for payment methods without risk assessment
#### Expected outcome
The payments made with P24, iDEAL or Bancontact need to display `N/A` in their Risk evaluation fields. In order to test this, we can choose P24.

#### Testing instructions
* [Enable P24](https://github.com/Automattic/woocommerce-payments/wiki/Release-testing-instructions-for-WC-Payments-3.2.0#enable-p24-upe-method)
* Make a purchase paying with P24 (Needs to be using EUR or PLN for it to appear).
* Go to Payments - Transactions
* Click on the 3 dots in the upper right corner of the table and enable `Risk level` for the column to appear.
* Check the latest transaction shows `N/A` in the `Risk level` column instead of a blank space.
* Click on Download and check `N/A` is shown in the right column of the csv file.
* Click on the transaction
* Check `Risk evaluation` appears as `N/A` instead of `-`.

![image](https://user-images.githubusercontent.com/2612426/140081913-b46a9555-1515-48ea-9b6d-1728dcd5ae35.png)

![image](https://user-images.githubusercontent.com/2612426/140081658-14dca688-d125-43aa-a149-0d16699a9527.png)

![image](https://user-images.githubusercontent.com/2612426/140081777-df4f97f3-a58f-4ed2-9753-61d46a89955f.png)

___ 

# Toggle terms when saving payment methods in UPE block checkout
#### Expected outcome
In blocks checkout with UPE enabled, the legal mandate is shown 
* When saving payment methods
* When a subscription product is in cart

Additionally, 
Save payment method checkbox should not show up when a subscription product is in the cart

<img width="827" alt="Screen Shot 2021-11-11 at 4 08 55 PM" src="https://user-images.githubusercontent.com/6216000/141284690-8b9494a2-5d39-41c4-9c62-4240410c7cb3.png">

#### Testing instructions
1. Enable the UPE at checkout using the WCPay Dev Tools.
2. Add the checkout block from [WooCommerce Blocks](https://woocommerce.com/products/woocommerce-gutenberg-products-block) plugin
3. As a customer, add a subscription product to the cart and proceed to a blocks checkout. Note that the above legal mandate is present underneath the payment fields inside the UPE and the "save payment information to my account for future purchases" checkbox is not shown.
4. Remove any subscription products from the cart and add a regular product. Proceed to the blocks checkout and note that when the save payment checkbox is checked, the legal mandate appears. Confirm that this mandate disappears if the checkbox is unchecked