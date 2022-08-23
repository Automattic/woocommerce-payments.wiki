# Analytics: Ensure the store default currency always displays in list

1. Launch a new JN site. You can use specialops page for that, just include WooCommerce, WCPay Dev Tools and WooCommerce Payments and tick Launch single site.
2. Open the newly created site and complete WooCommerce onboarding. Choose Storefront theme so it will be convenient to test the fix.
3. Visit the `Analytics -> Orders` page, and try to Add the Customer Currency filter. You should be able to see select input with USD currency.
<img width="1579" alt="image" src="https://user-images.githubusercontent.com/79862886/183413007-0b8410ed-06ae-48bc-b3e7-6ebd9aa83a41.png">

4. Setup multi-currency by adding GBP. You’ll need to complete Stripe onboarding prior to that. Tick `Add a currency switcher to the Storefront theme on the breadcrumb section.` so it'll be easy to switch between currencies.
5. Visit the Store and create orders in USD and GBP.
6. Observe that now you can see only USD in the currency list.
<img width="1579" alt="image" src="https://user-images.githubusercontent.com/79862886/183413007-0b8410ed-06ae-48bc-b3e7-6ebd9aa83a41.png">
7. Wait 5 minutes and see that now you are able to see Pound Sterling and USD in the Customer Currency list.
<img width="1579" alt="image" src="https://user-images.githubusercontent.com/79862886/183875089-722048c0-d999-48be-b9f2-70f4edfab62f.png">