# Test Currency switcher shouldn't affect Order confirmation screen prices

#### Expected outcome
Currency switcher shouldn't affect screen prices on `My account -> Orders -> View order` and `Order received` pages.

#### Testing instructions

- Ensure you have three currencies: EUR, USD, and JPY.
- Go to the store, switch the currency to Euro and buy some product.
- On the order received page, try switching the currency to USD and JPY. Order price format (short and explicit) should not change.
- Go to My account -> Orders. Select the order and click to go to the view order page.
- On the view order page, try switching the currency to USD and JPY. Price format (short and explicit) should not change at the order details section.