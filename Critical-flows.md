## WC Payments critical flows

We have identified what we consider to be our most critical user flows within WooCommerce Payments. These flows will help us focus and prioritize our testing efforts.

These flows will continually evolve as the plugin evolves with flows updated, added or re-prioritized.

See also [testing instructions for each flow](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows).


| User type | Area               | Flow Name                               | Testing instructions |
|-----------|--------------------|-----------------------------------------|----------------------|
| Merchant  | Onboarding         | Onboard via WooCommerce setup wizard       | :white_check_mark:   |
| Merchant  | Onboarding         | Onboard via WooCommerce tasks list         | :white_check_mark:   |
| Merchant  | Onboarding         | Manual plugin installation and setup       | :white_check_mark:   |
| Merchant  | Onboarding         | ~Plugin update (via plugins page)~         | --                   |
| Merchant  | Onboarding         | ~Switch from dev to live account~          | --                   |
| Shopper   | Checkout           | Checkout with normal credit card           | :white_check_mark:   |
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
| Merchant  | Disputes           | Save evidence                              | :white_check_mark:   |
| Merchant  | Disputes           | Winning dispute                            | :white_check_mark:   |
| Merchant  | Disputes           | Losing dispute                             | :white_check_mark:   |
| Merchant  | Admin              | View transactions                          | :white_check_mark:   |
| Merchant  | Admin              | Filter transactions                        | :white_check_mark:   |
| Merchant  | Admin              | Search transactions                        | :white_check_mark:   |
| Merchant  | Admin              | Download transactions as CSV file          | :white_check_mark:   |
| Merchant  | Admin              | View transaction details                   | :white_check_mark:   |
| Merchant  | Admin              | View Deposits                              | :white_check_mark:   |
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







