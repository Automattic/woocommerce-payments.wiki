## WooPay is auto-enabled

1. Create a new JN site with the latest WooCommerce, WCPay Dev Tools and _without_ WooPayments (here is a [direct JN create link](https://jurassic.ninja/create/?jetpack-beta&shortlived&nojetpack&woocommerce&woocommerce-payments-dev-tools))
1. Go to `Plugins` and **install** the WooPayments release zip. Activate WooPayments.
1. Go to `WooCommerce`, skip the profiler and set your store's location to US.
1. Go to `Payments` and make sure you see the top sandbox notice. Click on "Connect your store".
![Screenshot 2024-10-10 at 17 25 57](https://github.com/user-attachments/assets/46fa4420-3937-4fca-9dcc-d041cc0d316c)
1. Connect your site to your WPCOM account, go through the WooPayments MOX, and onboard a new account.
1. Once redirected to `Payments > Overview`, make sure your account's "Payments" status is enabled (at least). 
1. Go to `Payments > Settings `and make sure WooPay is enabled:
![Screenshot 2024-10-10 at 17 31 54](https://github.com/user-attachments/assets/d621df73-fb10-44f7-8cbe-fe697067d7cc)

## The WC Payments task onboarding flow goes straight to the MOX

1. Create a new Jurassic Ninja site with the latest WooCommerce and _without_ WooPayments (here is a [direct JN create link](https://jurassic.ninja/create/?jetpack-beta&shortlived&nojetpack&woocommerce))
1. Go through the WooCommerce core profiler by clicking on the `WooCommerce` main menu item (if it doesn't start automatically), skip it by clicking "Skip guided setup" in the upper right corner, and select 'US' as your store's location
1. Go to `Plugins` and **install** the WooPayments release zip. Don't activate WooPayments.
1. Go to the `Payments` main menu item and dismiss the incentive by clicking on "No thanks", then on "Just dismiss WooPayments" in the modal.
1. Go to `WooCommerce > Home` and click on the "Get paid with WooPayments" task. 
1. After WooPayments is activated, you will be redirected to set up your site's WPCOM/Jetpack connection - accept your connection.
1. After you've connected your site to WPCOM you should be redirected straight into the WooPayments MOX:
![Screenshot 2024-10-09 at 17 27 55](https://github.com/user-attachments/assets/50c6e4e7-89b3-43b0-9f93-2f0fb359614a)
1. Exit the MOX by clicking on "Cancel" in the upper right corner
1. Go to `Plugins` and deactivate WooPayments
1. Go to `Plugins > Add new`, search from "stripe" and install and activate the [WooCommerce Stripe Payment Gateway](https://wordpress.org/plugins/woocommerce-gateway-stripe/) extension 
1. Go to `WooCommerce > Settings > Payments` and click on "Finish setup" for the Stripe payment gateway. Then click on "Create or connect a test account instead" to set up the gateway and finish the Stripe KYC.
1. Go to `WooCommerce > Home` and you should see a "Get paid" task that is completed (striked out).
1. In the "Things to do next" task list you should see a "Set up additional payments options" task. Click on it and you should see the Payments task page with WooPayments at the top.
![Screenshot 2024-10-09 at 17 35 37](https://github.com/user-attachments/assets/da248818-6ff6-4cc7-88c5-cfb9e6b35425)
1. Click on "Get started" and you should see the installation/activation stepper:
![Screenshot 2024-10-09 at 17 36 33](https://github.com/user-attachments/assets/4e79852e-2541-4849-923b-1a400a437295)
1. Click on "Connect" and you should be redirected to the MOX.