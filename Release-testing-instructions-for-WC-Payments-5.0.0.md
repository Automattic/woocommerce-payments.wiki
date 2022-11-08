## Stripe Link Payment Method

[Stripe Link](https://woocommerce.com/document/payments/#express-checkouts) payment method should work only for US-based accounts

### StripeLink: Inbox notification

<img width="693" alt="Screenshot 2022-11-03 at 08 33 47" src="https://user-images.githubusercontent.com/82826872/199659957-cca2a4e6-8676-4eee-b592-92a1f8c41cfc.png">


Case 1

* Verify Stripe Link payment method is available
* Disable Stripe Link payment method if already enabled
* Verify the note is added to the Inbox section on `WooCommerce -> Home`

Case 2

* Delete the notification records with name `wc-payments-notes-set-up-stripe-link` from `wp_wc_admin_note_actions ` and `wp_wc_admin_notes ` in the database
* Disable UPE
* Verify the note is not added to the Inbox section on `WooCommerce -> Home`

Case 3

* Delete the notification records with name `wc-payments-notes-set-up-stripe-link` from `wp_wc_admin_note_actions ` and `wp_wc_admin_notes ` in the database
* Enable UPE
* Enable Stripe Link
* Verify the note is not added to the Inbox section on `WooCommerce -> Home`


### StripeLink: Settings wording tweaks

Make sure the phrasing in the express checkout section matches the following screenshot:

| Old | New |
|:---:|:---:|
| <img width="1051" alt="Screenshot 2022-10-26 at 17 43 48" src="https://user-images.githubusercontent.com/82826872/193993541-0aa3a6f1-aae5-4836-ab34-a92a117a6ae0.png"> | <img width="1046" alt="Screenshot 2022-10-26 at 17 34 42" src="https://user-images.githubusercontent.com/82826872/199661867-9eea9b7d-14c4-4b54-bfb6-ddea07171fcd.png"> |


## Refund Confirmation Modal

### Basic Testing
* Place an order and navigate to the 'Edit Order' screen.
* Change the status to 'Refunded' in the Status: dropdown.
* The Refund Confirmation Modal is displayed.
* 'Cancel' will dismiss the modal and return the order to the previous state.
* 'Refund' refunds the order successfully on Stripe and WCPay.

### Special Cases
* Test for Partial Refund
* Try to refund an already refunded order
* Try to refund an already refunded order, after changing its status
* Test for non-US stores.