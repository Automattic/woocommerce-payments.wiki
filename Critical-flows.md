## WC Payments critical flows

We have identified what we consider to be our most critical user flows within WooCommerce Payments. These flows will help us focus and prioritize our testing efforts.

These flows will continually evolve as the plugin evolves with flows updated, added or re-prioritized.

See also [testing instructions for each flow](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows).


| User type | Area               | Flow Name                               | Testing instructions |
|-----------|--------------------|-----------------------------------------|----------------------|
| Merchant  | Admin              | [Open admin area as non-admin](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#open-admin-area-as-non-admin)               | :white_check_mark:   |
| Merchant  | Onboarding         | Onboard via WooCommerce setup wizard       | :white_check_mark:   |
| Merchant  | Onboarding         | Onboard via WooCommerce tasks list         | :white_check_mark:   |
| Merchant  | Onboarding         | Manual plugin installation and setup       | :white_check_mark:   |
| Merchant  | Onboarding         | [Multi site] Manual plugin installation and setup       | :white_check_mark:   |
| Merchant  | Onboarding         | Plugin update (via plugins page)         | :white_check_mark:   |
| Merchant  | Onboarding         | ~Switch from dev to live account~          | --                   |
| Shopper   | Checkout           | Checkout with normal credit card           | :white_check_mark:   |
| Shopper   | Checkout           | [Multi site] Checkout with normal credit card           | :white_check_mark:   |
| Shopper   | Checkout           | Save card at checkout                      | :white_check_mark:   |
| Shopper   | Checkout           | Checkout with saved card                   | :white_check_mark:   |
| Shopper   | Checkout           | Checkout with SCA card                     | :white_check_mark:   |
| Shopper   | Checkout           | Checkout failures (with various cards)     | :white_check_mark:   |
| Shopper   | Checkout           | Checkout with Payment Request              | :white_check_mark:   |
| Shopper   | Checkout           | Checkout with Payment Request (3DS card)   | :white_check_mark:   |
| Shopper   | Payment methods    | Add new payment method                     | :white_check_mark:   |
| Shopper   | Payment methods    | Delete payment method                      | :white_check_mark:   |
| Merchant  | Order              | Manual capture                             | :white_check_mark:   |
| Merchant  | Order              | Full refund                                | :white_check_mark:   |
| Merchant  | Order              | Partial refunds (one, several)             | :white_check_mark:   |
| Merchant  | Order              | Refund failure                             | :white_check_mark:   |
| Merchant  | Disputes           | Dispute created notifications              | :white_check_mark:   |
| Merchant  | Disputes           | Update order status when disputes are created or closed              | :white_check_mark:   |
| Merchant  | Disputes           | Save evidence                              | :white_check_mark:   |
| Merchant  | Disputes           | Winning dispute                            | :white_check_mark:   |
| Merchant  | Disputes           | Losing dispute                             | :white_check_mark:   |
| Merchant  | Admin              | Transaction / Dispute / Deposit details for large dataset                             | :white_check_mark:   |
| Merchant  | Admin              | View transactions                          | :white_check_mark:   |
| Merchant  | Admin              | Filter transactions                        | :white_check_mark:   |
| Merchant  | Admin              | Search transactions                        | :white_check_mark:   |
| Merchant  | Admin              | Download transactions as CSV file          | :white_check_mark:   |
| Merchant  | Admin              | View transaction details                   | :white_check_mark:   |
| Merchant  | Admin              | View deposits                              | :white_check_mark:   |
| Merchant  | Admin              | View destinations for deposits with status "Estimated" | :white_check_mark:   |
| Merchant  | WC Pay Subscriptions | [Create a subscription product](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#create-a-subscription-product) | :white_check_mark:  |
| Merchant  | WC Pay Subscriptions | [Suspend (pause) and resume a subscription](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#suspend-pause-and-resume-a-subscription) | :white_check_mark:   |
| Merchant  | WC Pay Subscriptions | [Promote subscriptions with a discount coupon (signup, one-off, or recurring)](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#promote-subscriptions-with-a-discount-coupon-signup-one-off-or-recurring) | :white_check_mark:   |
| Shopper  | WC Pay Subscriptions | [Purchase a subscription product](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#purchase-a-subscription-product) | :white_check_mark:   |
| Shopper  | WC Pay Subscriptions | [Cancel an active subscription and re-subscribe](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#cancel-an-active-subscription-and-re-subscribe) | :white_check_mark:   |
| Shopper  | WC Pay Subscriptions | [Change payment method (card) for an active subscription](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#change-payment-method-card-for-an-active-subscription) | :white_check_mark:   |
| Shopper  | WC Pay Subscriptions | [Use a coupon when purchasing a subscription product](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#use-a-coupon-when-purchasing-a-subscription-product) | :white_check_mark:   |
| Shopper   | WC Subscriptions integration | Purchase subscription product              | :white_check_mark:   |
| Shopper   | WC Subscriptions integration | Purchase free trial subscription           | :white_check_mark:   |
| Shopper   | WC Subscriptions integration | Purchase multiple subscriptions            | :white_check_mark:   |
| Shopper   | WC Subscriptions integration | Renew subscription                         | :white_check_mark:   |
| Shopper   | WC Subscriptions integration | Change payment method to new card          | :white_check_mark:   |
| Shopper   | WC Subscriptions integration | Change payment method to saved card        | :white_check_mark:   |
| Shopper   | WC Subscriptions integration | Change default payment method              | :white_check_mark:   |
| Shopper   | WC Subscriptions integration | Set default payment method                 | :white_check_mark:   |
| Merchant  | WC Subscriptions integration | Renew subscription manually                | :white_check_mark:   |
| Merchant  | WC Subscriptions integration | Renew subscription automatically           | :white_check_mark:   |
| Merchant  | WooCommerce Blocks | Create a cart page with the Cart Block     | :white_check_mark:   |
| Merchant  | WooCommerce Blocks | Create a cart page with the Checkout Block | :white_check_mark:   |
| Shopper   | WooCommerce Blocks | Checkout with normal credit card           | :white_check_mark:   |
| Shopper   | WooCommerce Blocks | Checkout with SCA card                     | :white_check_mark:   |
| Shopper   | WooCommerce Blocks | Checkout failures (with various cards)     | :white_check_mark:   |
| Shopper   | WooCommerce Blocks | Checkout with Payment Request              | :white_check_mark:   |
| Shopper   | WooCommerce Blocks | Save card at checkout                      | :white_check_mark:   |
| Shopper   | WooCommerce Blocks | Checkout with saved card.                  | :white_check_mark:   |
| Shopper   | WooCommerce Blocks | ~Purchase subscription product~            | --                   |
| Shopper   | WooCommerce Blocks | ~Purchaser free trial subscription~        | --                   |
| Shopper   | WooCommerce Blocks | ~Purchase multiple subscriptions~          | --                   |
| Merchant   | Multi-currency | Set up | :white_check_mark:   |
| Merchant   | Multi-currency | Edit | :white_check_mark:     |
| Merchant   | Multi-currency | Add widget | :white_check_mark:   |
| Merchant   | Multi-currency | Onboarding | :white_check_mark:   |
| Merchant   | Multi-currency | Block Widget for Currency Switcher | :white_check_mark:   |
| Shopper   | Multi-currency | Checkout as a guest shopper | :white_check_mark:   |
| Shopper   | Multi-currency | Checkout as a logged-in shopper | :white_check_mark:   |
| Shopper   | Payment Methods| Add credit card using other payment methods |  :white_check_mark:   |
| Shopper | Payment Methods | Add a new payment method to an existing subscription |  :white_check_mark:   |
| Shopper | Payment Methods | Shipping cost changes when switching shipping methods |  :white_check_mark:   |
| Shopper | Stripe Link | [Saving payment details to Stripe Link and use them for the checkout](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#stripe-link) |  :white_check_mark:   |
| Shopper | WooPay | [Sign up to to WooPay and checkout with saved payment method](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#woopay) |  :white_check_mark:   |
| Shopper | UPE | Regular Checkout |  :white_check_mark:   |
| Shopper | UPE | Saved Payment Method|  :white_check_mark:   |
| Shopper | UPE | Pay for Order Flow |  :white_check_mark:   |
| Shopper | UPE | Manage Payment Methods |  :white_check_mark:   |
| Shopper | UPE | Giropay Checkout | :white_check_mark:   |
| Shopper | UPE | Sofort Checkout | :white_check_mark:   |
| Shopper | UPE | Toggle terms when saving payment methods | :white_check_mark:  |
| Shopper | UPE | Bancontact UPE method | :white_check_mark:  |
| Shopper | UPE | P24 UPE method | :white_check_mark:  |
| Shopper | UPE | iDeal UPE method | :white_check_mark:  |
| Shopper | New Deferred UPE | Regular Checkout |  :white_check_mark:   |
| Shopper | New Deferred UPE | Saved Payment Method|  :white_check_mark:   |
| Shopper | New Deferred UPE | Giropay Checkout | :white_check_mark:   |
| Shopper | New Deferred UPE | Sofort Checkout | :white_check_mark:   |
| Shopper | New Deferred UPE | Bancontact UPE method | :white_check_mark:  |
| Shopper | New Deferred UPE | P24 UPE method | :white_check_mark:  |
| Shopper | New Deferred UPE | iDeal UPE method | :white_check_mark:  |
| Shopper | New Deferred UPE | Adding a new payment method | :white_check_mark:  |
| Shopper | New Deferred UPE | Paying for order | :white_check_mark:  |
| Shopper | New Deferred UPE | Changing payment method for a subscription | :white_check_mark:  |
| Shopper | New Deferred UPE | Checkout with Blocks | :white_check_mark:  |




