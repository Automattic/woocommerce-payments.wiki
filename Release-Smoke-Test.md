| User type | Area               | Flow Name                                                                        | Testing instructions |
|-----------|--------------------|----------------------------------------------------------------------------------|----------------------|
| Merchant  | Onboarding         | [Onboard via WooCommerce Settings - NOX in-context](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#onboard-via-woocommerce-settings---nox-in-context)                                           | ✅   |
| Merchant  | Admin              | Check pages: Overview, Payouts, Transactions, Disputes, Settings.               | ✅   |
| Merchant  | Admin              | [Execute manual subscription renewal](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#renew-subscription-manually).                                             | ✅   |
| Shopper   | Checkout           | Checkout with card on classic checkout.                                                    | ✅ |
| Shopper   | Checkout           | Checkout with card block checkout.                                                      | ✅  |
| Shopper   | Checkout           | Checkout with a UPE payment method on classic checkout.                                           | ✅   |
| Shopper   | Checkout           | Checkout with a UPE payment method on block checkout.                                             | ✅   |
| Shopper   | Checkout           | Buy a subscription product.                                                      | ✅   |
| Shopper   | Checkout           | [Checkout with saved card.](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#checkout--save-payment-method)                                                        | ✅ |
| Shopper   | Checkout           | [Payment request button checkout](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#checkout-with-payment-request).                                                 | ✅  |
| Shopper   | Account            | [Add a new payment method to an existing subscription](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#test-add-a-new-payment-method-to-an-existing-subscription)                             |   ✅   |
| Shopper   | Checkout           | [Add credit card using other payment methods](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#add-credit-card-using-other-payment-gateways)                                      | ✅   |
| Other     | Other              | Other tests you may find necessary for this release                              |  ✅  |



