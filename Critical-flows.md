## WC Payments critical flows

We have identified what we consider to be our most critical user flows within WooCommerce Payments. These flows will help us focus and prioritize our testing efforts.

These flows will continually evolve as the plugin evolves with flows updated, added or re-prioritized.


| User type | Area               | Flow Name                               | Testing instructions |
|-----------|--------------------|-----------------------------------------|----------------------|
| Merchant  | Onboarding         | Onboard via WooCommerce setup wizard    | :white_check_mark:   |
| Merchant  | Onboarding         | Onboard via WooCommerce tasks list      | :white_check_mark:   |
| Merchant  | Onboarding         | Manual plugin installation and setup    | :white_check_mark:   |
| Merchant  | Onboarding         | ~Plugin update (via plugins page)~      |                      |
| Merchant  | Onboarding         | ~Switch from dev to live account~       |                      |
| Shopper   | Checkout           | Checkout with normal credit card        | :white_check_mark:   |
| Shopper   | Checkout           | Save card at checkout                   | :white_check_mark:   |
| Shopper   | Checkout           | Checkout with saved card                | :white_check_mark:   |
| Shopper   | Checkout           | Checkout with SCA card                  | :white_check_mark:   |
| Shopper   | Checkout           | Checkout failures (with various cards)  | :white_check_mark:   |
| Shopper   | Payment methods    | Add new payment method                  | :white_check_mark:   |
| Shopper   | Payment methods    | Delete payment method                   | :white_check_mark:   |
| Merchant  | Order              | Manual capture                          | :white_check_mark:   |
| Merchant  | Order              | Full refund                             | :white_check_mark:   |
| Merchant  | Order              | Partial refunds (one, several)          | :white_check_mark:   |
| Merchant  | Order              | Refund failure                          | :white_check_mark:   |
| Merchant  | Disputes           | Dispute created notifications           |                      |
| Merchant  | Disputes           | Save evidence                           |                      |
| Merchant  | Disputes           | Winning dispute                         |                      |
| Merchant  | Disputes           | Losing dispute                          |                      |
| Merchant  | Admin              | View transactions                       | :white_check_mark:   |
| Merchant  | Admin              | Filter transactions                     | :white_check_mark:   |
| Merchant  | Admin              | Search transactions                     | :white_check_mark:   |
| Merchant  | Admin              | Download transactions as CSV file       | :white_check_mark:   |
| Merchant  | Admin              | View transaction details                |                      |
| Merchant  | Admin              | View Deposits                           |                      |
| Shopper   | Subscriptions      | Purchase subscription product           |                      |
| Shopper   | Subscriptions      | Purchaser free trial subscription       |                      |
| Shopper   | Subscriptions      | Purchase multiple subscriptions         |                      |
| Shopper   | Subscriptions      | Renew subscription                      |                      |
| Shopper   | Subscriptions      | Change payment method to new card       |                      |
| Shopper   | Subscriptions      | Change payment method to saved card     |                      |
| Shopper   | Subscriptions      | Change default payment method           |                      |
| Shopper   | Subscriptions      | Set default payment method              |                      |
| Merchant  | Subscriptions      | Renew subscription manually             |                      |
| Merchant  | Subscriptions      | Renew subscription automatically        |                      |
| Shopper   | WooCommerce Blocks | Checkout with normal credit card        |                      |
| Shopper   | WooCommerce Blocks | Checkout with SCA card                  |                      |
| Shopper   | WooCommerce Blocks | Checkout failures (with various cards)  |                      |
| Shopper   | WooCommerce Blocks | ~Save card at checkout~                 |                      |
| Shopper   | WooCommerce Blocks | ~Checkout with saved card~              |                      |
| Shopper   | WooCommerce Blocks | ~Purchase subscription product~         |                      |
| Shopper   | WooCommerce Blocks | ~Purchaser free trial subscription~     |                      |
| Shopper   | WooCommerce Blocks | ~Purchase multiple subscriptions~       |                      |







