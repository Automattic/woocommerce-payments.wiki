# Validate Pricing display on Payment Request pop-ups

- In WooCommerce > Settings > Tax, set up tax rate with and without shipping tax
- Set up different combinations of the Tax options  
  - Prices entered with tax (Exclusive / Inclusive)
  - Display prices in the shop (Excluding Tax / Including Tax)
  - Display prices during cart and checkout (Excluding Tax / Including Tax)
- Validate the pricing displayed in Apple Pay and Google Pay Payment Request pop-ups in Product, Cart and Checkout Page
- The prices displayed should be consistent and accurate, avoid confusion.

# Validate explicit currency format in admin

- Go to **WooCommerce > Settings** scroll to **Currency Options** and config it like:
  - **Currency**: `United States (US) dollar ($)`
  - **Currency position**: `Left`
  - **Thousand separator**: `,`
  - **Decimal separator**: `.`
  - **Number of decimals**: `2`
- Add `MOP` and `EUR` in **WooCommerce > Settings > MultiCurrency**.
- Place an order over `1,000.00` with each currency.
- Price formats should match the following table:

| Price | USD | MOP | EUR |
|-|-|-|-|
| **WooCommerce > Orders** `Total` | $1,234.56 USD | 1,234.56 P MOP | 1,234.56 € EUR |
| **Payments > Transactions** `Amount (tooltip for not USD)` | $1,234.56 USD | P1,234.56 MOP | €1,234.56 EUR |

- Remove all currencies from **WooCommerce > Settings > MultiCurrency**.
- Price formats should match the following table now:

| Price | USD | MOP | EUR |
|-|-|-|-|
| **WooCommerce > Orders** `Total` | $1,234.56 | P1,234.56 | €1,234.56 |
| **Payments > Transactions** `Amount (tooltip for not USD)` | $1,234.56 | P1,234.56 | €1,234.56 |