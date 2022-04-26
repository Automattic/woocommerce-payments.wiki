## Test Stripe Link payment method

A new payment method ( [Stripe Link](https://stripe.com/docs/payments/link/accept-a-payment) ) is added. 

In admin panel, `WooCommerce Payments -> Express checkout` we need to add an option to enable Stripe Link Payment method.

![](https://user-images.githubusercontent.com/82826872/163114655-3d5f2942-b587-46f7-b529-ad14b7ed6a07.png)

**Testing instructions**

* go to `WooCommerce Payments`
* check Credit card payment method -> Link payment method should be shown under express checkout section
* uncheck Credit card payment method -> Link payment method should NOT be shown under express checkout section
* enable Link payment method
* create an order, go to checkout page and complete all checkout fields. Select also 1click payment under credit card fields
* finish the order
* create another order, go to checkout page and complete the email
* a pop-up should be shown to type the pin ( 0 0 0 0 0 0 for tests )
* all checkout billing fields should be completed
* the order should be completed without errors

Note: The link payment method type only supports USD currency.