<!---
# Support Platform Checkout from Checkout Blocks
- Firstly ensure that everything works fine on the shortcode checkout page.
- Edit your `Checkout` page and instead of `shortcode-checkout` select the `Checkout` block.
- Go to the merchant store, add some products to the cart and go to the checkout page (having Checkout Blocks)
- Enter an existing Platform Checkout user email, it should prompt the OTP modal. Filling in the correct OTP should redirect to the Platform Checkout page.
- Entering a non-existing Platform Checkout user email should do nothing.
-->

# Display analytics orders in customer currency
You'll need a store with more than one currency added and orders in at least 2 different currencies.

- Go to **Analytics → Orders**.
- The new **Customer Currency** filter should be there with value `All currencies`.
- Select a **Date range** where you have orders in more than one currency.
- Select your store currency in the **Customer Currency** filter.
  - Only orders in your store currency should be visible.
- Select a different currency in the filter.
  - Only orders in this currency should be visible.
  - All amounts should be converted and use the correct currency symbol and store format.
  - Ensure all the conversions are good including **Net sales** and **Average order value**, and there is no rounding issues between the order amounts and totals.
- Disable

| Currency options | All currencies | EUR | ISK |
|-|-|-|-|
|<img width="325" alt="4446-currency-options" src="https://user-images.githubusercontent.com/7670276/194829950-2e44537b-4f32-4048-b42a-468d550533f7.png">|<img width="1225" alt="4446-all-currencies" src="https://user-images.githubusercontent.com/7670276/194829960-15e7af5a-22bb-414f-916c-d05ec11f0015.png">|<img width="1224" alt="4446-eur" src="https://user-images.githubusercontent.com/7670276/194829975-1991ca64-daf7-407b-b2dc-06beea01365a.png">|<img width="1221" alt="4446-isk" src="https://user-images.githubusercontent.com/7670276/194829984-7ee02f4c-e5a7-46a5-9d63-30e3d1077d75.png">|