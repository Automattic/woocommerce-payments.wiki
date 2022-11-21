## Client secret encryption toggle

We added a new setting in **Payments > Settings** page, in the **Advanced** section, named *Enable public key encryption*, which is encryption the `public_secret` exposed in the network request made to our server.  

<img src="https://user-images.githubusercontent.com/3295/203002629-6c727441-eddc-432f-9848-0ac6b7453b28.png" width="800">

Run these tests with the setting enabled, and check if the checkout works as expected. 

### Before switching the toggle on 
> **Note:** No need to test this every time, just seeing this once will be enough before activating the toggle 
* Open network tab on chrome developer tools before you switch to the Checkout page.
* Switch to checkout page
* On the response to the `wc-ajax=create_payment_intent` or `wc-ajax=create_setup_intent` calls, you should see a `data.client_secret` key  with this pattern: `pi_xxx_secret_yyy`

### After switching the toggle: 
* The `data.client_secret` should be seen as encrypted.

### Flows that need testing after enabling the toggle
* [Checkout with normal credit card](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#checkout-with-normal-credit-card)
* [Blocks: Checkout with normal credit card](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#blocks-checkout-with-normal-credit-card)
* [UPE - Regular Checkout](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#regular-checkout)
* [UPE - Manage Payment Methods](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#manage-payment-methods)
* [UPE - Checkout with blocks](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#checkout-with-blocks)
* [Renew subscription](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#renew-subscription)
