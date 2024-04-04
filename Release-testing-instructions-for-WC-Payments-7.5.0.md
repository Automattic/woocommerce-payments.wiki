## Make sure an actionable error is reported when trying to buy a subscription through Stripe Billing with a different currency from your active subscriptions

### As the merchant (configuration)

1. Make sure your store is set up with a US-based address, otherwise the Stripe Billing option in (4) won't be available.
2. Make sure you have WC Subscriptions installed on your test store.
3. Make sure you have a subscription product available, a simple subscription is sufficient.
4. Go to **Payments &rarr; Settings**, scroll down to **Advanced Settings**, and tick **Enable Stripe Billing for future subscriptions**.

<img width="1079" alt="image" src="https://github.com/Automattic/woocommerce-payments/assets/13835680/fa569cee-9e18-452a-94ba-58e5ee14d04e">

5. Go to **Payments &rarr; Settings**, scroll down to **Advanced Settings**, and tick **Enable multi-currency**.

<img width="1079" alt="image" src="https://github.com/Automattic/woocommerce-payments/assets/13835680/f52a5f00-bf7b-4ba1-8257-cb12adb2fafe">

6. Go to **WooCommerce &rarr; Settings &rarr; Multi-Currency** and add at least 2 currencies (e.g. USD and EUR).

### As the shopper (testing)

7. Add a subscription product to your cart, and checkout with any card, `4242 4242 4242 4242` is sufficient.
8. The checkout should succeed.
9. Change the currency.
    * You can do this either by using the currency switching widget if you're using the Storefront theme or by visiting any store page with `?currency=<currency_code>`, e.g. `?currency=EUR`.
10. Add the same subscription product to your cart and checkout with any card, e.g. the card that was saved after checking out in (1).
11. Make sure the error message informs the customer that they must use the same currency as their other active subscriptions:

<img width="936" alt="image" src="https://github.com/Automattic/woocommerce-payments/assets/13835680/6cda32d7-6dca-45b1-9316-f73b3a7a2f14">
