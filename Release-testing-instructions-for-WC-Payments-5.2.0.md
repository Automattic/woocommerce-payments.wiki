## When deactivating WCPay plugin, warn merchant that active WCPay Subscriptions will continue collecting payment - [PR#5169](https://github.com/Automattic/woocommerce-payments/pull/5169)

#### **Basic setup**

0. Ensure your WooCommerce site is set up and the WooCommerce Subscriptions plugin is not installed or not active. 
1. Ensure WooCommerce Payments is onboarded and set up. You will need to use USA store location to enable WCPay Subscriptions. For full details refer to this flow: [Set up store for WCPay Subscriptions](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#base)
2. [Create a WCPay subscription product](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#create-a-subscription-product)
3. [Purchase WCPay subscription as shopper](https://github.com/Automattic/woocommerce-payments/wiki/WC-Pay-Subscriptions-critical-flows-testing-instructions#purchase-a-subscription-product)

You should now have an active WCPay Subscription.

#### **Deactivate WCPay Plugin** to see the warning modal & test deactivate/cancel flow

1. Go to `Dashboard > Plugins`.
2. Scroll down to `WooCommerce Payments`.
3. Click `Deactivate`. 
   - You should see the following modal warning:

<img width="1082" alt="Screenshot 2022-11-28 at 9 29 42 AM" src="https://user-images.githubusercontent.com/4167300/204159694-7232f448-c31c-4f8f-8186-eb04fed779a9.png">

4. Click `Cancel`
   - WCPay should still be active.
5. Repeat step 3 - click `Deactivate`.
6. Click `Yes, deactivate WooCommerce Payments` - you accept that subscriptions will continue renewing, you have a plan for how to handle that (e.g. reactivate plugin, this is temporary).
   - Plugin should deactivate as normal.

#### **Repeat test with no WCPay Subscriptions active**

Reactivate WCPay & ensure you have an active subscription (`Basic setup` above).

1. Go to `Dashboard > WooCommerce > Subscriptions`. 
2. Find active subscriptions - should have green `Active` status.

<img width="1148" alt="Screenshot 2022-11-28 at 10 06 18 AM" src="https://user-images.githubusercontent.com/4167300/204159755-1a876e50-d21d-4218-855c-df81da77cd5d.png">

3. In status column, click `Suspend` link.
4. Repeat **`Deactivate WCPay Plugin`** test steps. The modal should not be displayed.

## Ensure Currency Rates are getting pulled correctly from the server - [PR#2737](https://github.com/Automattic/woocommerce-payments-server/pull/2737)

A small change was made to how currency rates are fetched from the server. This will ensure they are still working correctly.

1. Using a new store, onboard a new WCPay account.
2. Go to `WooCommerce > Settings > General` and set the `Currency` to United State Dollars (`USD`).
3. After onboarding is complete, go to `WooCommerce > Settings > Multi-Currency`. Click `Add currencies`, and add a few different currencies (e.g. Japanese Yen, Euros, British Pounds, Australian Dollars). Save the change. You should see all of the currencies you selected in the `Enabled currencies` section, along with their exchange rate. Verify that the exchange rate looks sensible for each, based on the conversion rate from USD into the currency. (You can use a currency exchange site to check the current rate. It doesn't need to be exact, because the rates are cached and there are fluctuations. But if the current rate of USD -> EUR is 0.94671102, we'd expect the value displayed in WCPay to be correct to 2DP (0.94 or 0.95 in this case).

<img width="1050" alt="Screenshot 2022-12-12 at 10 50 31" src="https://user-images.githubusercontent.com/11770181/207027009-c660c169-16c8-4abe-a213-0b9c95fd5e4f.png">

