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

## Ensure Currency Rates are getting pulled correctly from the server - [PR#2737](2737-gh-Automattic/woocommerce-payments-server)

A small change was made to how currency rates are fetched from the server. This will ensure they are still working correctly.

1. Using a new store, onboard a new WCPay account.
2. Go to `WooCommerce > Settings > General` and set the `Currency` to United State Dollars (`USD`).
3. After onboarding is complete, go to `WooCommerce > Settings > Multi-Currency`. Click `Add currencies`, and add a few different currencies (e.g. Japanese Yen, Euros, British Pounds, Australian Dollars). Save the change. You should see all of the currencies you selected in the `Enabled currencies` section, along with their exchange rate. Verify that the exchange rate looks sensible for each, based on the conversion rate from USD into the currency. (You can use a currency exchange site to check the current rate. It doesn't need to be exact, because the rates are cached and there are fluctuations. But if the current rate of USD -> EUR is 0.94671102, we'd expect the value displayed in WCPay to be correct to 2DP (0.94 or 0.95 in this case).

<img width="1050" alt="Screenshot 2022-12-12 at 10 50 31" src="https://user-images.githubusercontent.com/11770181/207027009-c660c169-16c8-4abe-a213-0b9c95fd5e4f.png">

## Fix recurring payments on Indian CCs – [PR##3011](https://github.com/Automattic/woocommerce-payments/pull/3011)

> **Note**: Stripe simulates the async nature of the renewal process delaying 5-10 minutes both success and failure responses.

#### Requirements
- Place orders in `INR` using Multi-currency or updating your store currency.
- Be sure you're listening to Stripe webhooks as the implementation relies on them. (`npm run listen`)
- Create a subscription product below `₹15,000 INR` and another one over it.

#### WC Subscriptions – Single subscription
- Enable WooCommerce Subscriptions and be sure you have early renewals enabled.
- Place and order with the following cards and subscription amounts.
  - 4000003560000123 – **less than** ₹15k
  - 4000003560000123 – **greater than** ₹15k
  - 4000003560000297 – any amount
  - 4000003560000248 – any amount
  - 4000003560000263 – any amount
- Wait a minute for the mandate to be active.
- Go to **WooCommerce → Status → Scheduled Actions → Pending** and filter by `woocommerce_scheduled_subscription_payment`.
- Run all the hooks where `subscription_id` matches the 5 subscriptions you have just created.
- Wait patiently for Stripe webhook 🕙.
- Order notes should match the following table.

| *123 <15k | *123 >15k | *297 | *248 | *263 |
| - | - | - | - | - |
|<img width="272" alt="success" src="https://user-images.githubusercontent.com/7670276/203037793-eb468ead-0ac7-4925-82dd-a06a01684d49.png">|<img width="270" alt="success-over-15k" src="https://user-images.githubusercontent.com/7670276/203037780-3c213e65-9875-4b3a-b6b9-b8337d6c4feb.png">|<img width="272" alt="fail-cancel-pause-297" src="https://user-images.githubusercontent.com/7670276/203037788-532b47ca-7bc6-4fa3-b50d-e7c762ce5f32.png">|<img width="270" alt="fail-notification-248" src="https://user-images.githubusercontent.com/7670276/203037795-2c153421-3354-4c63-95f0-11bc9b719876.png">|<img width="270" alt="fail-mandate-cancelled-263" src="https://user-images.githubusercontent.com/7670276/203037797-0f5a4ad5-9a1c-4dbe-b53e-e155664dc590.png">|

#### WC Subscriptions – Multiple subscriptions
- Enable WooCommerce Subscriptions and be sure you have early renewals enabled.
- Place an order using card `4000003560000123` with multiple subscriptions with:
  - Same interval.
  - Different interval.
- Wait a minute for the mandate to be active.
- Go to **WooCommerce → Status → Scheduled Actions → Pending** and filter by `woocommerce_scheduled_subscription_payment`.
- Run all the hooks where `subscription_id` matches the 2 subscriptions you have just created.
- Wait patiently for Stripe webhook 🕙.
- Renewals should succeed.

#### UPE vs classic checkout
The previous testing instructions should work for both UPE and classic checkout. Please test it using the missing one.

#### WCPay Subscriptions
Does not apply.

## Stripe Link is enabled for merchants outside the US - [PR#5276](https://github.com/Automattic/woocommerce-payments/issues/5276)

####**The issue could be replicated only with a non-US account with an `active` Stripe Link capability.

#### How to replicate?
- Connect to a non-US account with an `active` Stripe Link capability.
- Notice Stripe Link is unavailable on `Payments` -> `Settings`.
- Notice the email field on the checkout page is on the top, and Stripe Link is an available payment method.

#### Verify the fix
- Connect to a non-US account with an `active` Stripe Link capability.
- Verify the Stripe Link is unavailable on `Payments` -> `Settings`.
- Verify the email field on the checkout page is NOT on the top.
- Verify the Stripe Link is NOT an available payment method on the checkout page.

