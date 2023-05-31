{Replace with testing instructions}

## Highlighting active disputes project

### [Clarify "disputed" order note: add amount and deadline PR#6381](https://github.com/Automattic/woocommerce-payments/pull/6381)
**_NOT YET MERGED_** - remove this comment when merged

1. Purchase a product using a [dispute card number](https://stripe.com/docs/testing#disputes) e.g. 4000000000000259
  - Note that you can use different [test cards](https://stripe.com/docs/testing#disputes) to generate various kinds of dispute (fraudulent, product not received, etc).
2. View the order edit page for the order: `WooCommerce > Orders`, click order (e.g. most recent order).
3. View order notes in top-right.

<img width="427" alt="Screenshot 2023-05-31 at 1 18 32 PM" src="https://github.com/Automattic/woocommerce-payments/assets/4167300/a7150b57-cb5c-4315-92d6-fab7a7c9a4a4">


Please check the following: 

- There should be an informative order note with correct details of the dispute, for example: `Payment has been disputed for $34.00 with reason product_not_received. Response due by June 7, 2023.`
- Check the details are correct (deadline, reason/type, amount) and consistent with dispute details.
- Click the link in the order note. This should navigate to the correct dispute detail page. 