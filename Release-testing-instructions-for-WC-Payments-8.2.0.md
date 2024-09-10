# Embedded KYC Testing

## Onboard using the Embedded KYC

1. Create _a fresh site_ with WooCommerce and the WCPay Dev Tools plugin ([link to latest zip](https://github.com/Automattic/woocommerce-payments-dev-tools-ci/releases/download/latest/woocommerce-payments-dev-tools-trunk.zip)) - (here is a [direct Jurassic Ninja create link](https://jurassic.ninja/create/?jetpack-beta&shortlived&nojetpack&woocommerce&woocommerce-payments-dev-tools)). Go to the site's WordPress admin dashboard.
1. Make sure the WCPay Dev Tools plugin is activated and that `dev mode` is enabled when clicking on the WCPay Dev main menu item:
![LZZ9k7.png](https://github.com/user-attachments/assets/6a0094ca-72ba-4cb1-9a71-a96433d55d43)
1. On the same page, make sure the `Enable Embedded KYC` flag is enabled, and click `Save Changes`: ![EnableKYC.png](https://github.com/user-attachments/assets/35516bdc-9861-4d5f-bc83-da0888da59cc)
1. Click on the "WooCommerce" main menu item and you will be redirected to the WooCommerce setup wizard. Click on the "Skip guided setup" link:
![K4vYGL.png](https://github.com/user-attachments/assets/7037634a-b290-4065-9f94-51fbc2f6e8ca)
1. Choose "United States" as your business location (the region doesn't matter) and click on "Go to my store":
![ReHN2w.png](https://github.com/user-attachments/assets/e612c231-83de-4396-8531-d63d0054e2b5)
1. Go to **Plugins > Add New** on your WordPress site. Click on **Upload plugin** and upload the current WooPayments testing plugin .zip file. Activate the installed WooPayments plugin.
1. Click on the **Payments** menu item to go to the **Payments Connect** page. Make sure you see a notice that "Sandbox mode is enabled, only test accounts will be created."
1. Click on the **Connect your store** button, and you should be asked to connect your site to your WordPress.com account (you may need to login and/or create a WordPress.com account):
![qEOpdG.png](https://github.com/user-attachments/assets/838f65ec-9b1e-4c8f-8065-653062ab7b63)
1. Once you approved your site WPCOM connection, you will be redirected to the WooPayments setup wizard:
![1wTptN.png](https://github.com/user-attachments/assets/bb8d852b-0a05-4ece-930f-5430cf959711)
1. You should now see the step asking for business details, such as country, business type and business industry. Some fields might be prefilled. Fill in all the fields and make sure that for the business legal structure field (labeled **What type of legal entity is your business?**) you choose the **Individual** select option. Click on **Continue**.
![Onboarding Wizard - business details](https://github.com/Automattic/woocommerce-payments/assets/11770181/9a339dec-6fa9-4b5e-8ecf-ac27b6132afd)
1. You should now see the final step of the wizard asking for an estimated annual Ecommerce revenue and timeline for taking your store live. Choose the **Less than 250k** option for the select field labeled with **What is your estimated annual Ecommerce revenue (USD)?**, and **Within 1 month** for the select field labeled with **What is the estimated timeline for taking your store live?**. Click on **Continue**.
![Onboarding Wizard - final step](https://github.com/Automattic/woocommerce-payments/assets/11770181/48680dc9-e035-42c1-b341-2080c37feb97)
1. You should see a loading step and then the following screen:
![kyc - 1](https://github.com/user-attachments/assets/df4c6b76-219f-4b92-a12c-7f8dd35125f9)
1. Click `Add Information`. A pop-up should appear. Enter the test phone number, an email address, and then use the test 2FA code. After clicking continue, the pop-up will close and you should see a screen similar to the following as part of the WooPayments onboarding:
![kyc - 2](https://github.com/user-attachments/assets/cbf3944d-1661-4473-827e-9041b4de359c)
1. Click the `X` in the top right corner to exit the onboarding early.
1. You will be redirected to the **Payments Connect** page. Click on "Finish business details verifications" and you will be redirected to the onboarding page again:
![connect page - finish verifications](https://github.com/user-attachments/assets/0365cf26-f8cd-4294-bad9-595f16e58971)
![kyc - 2](https://github.com/user-attachments/assets/cbf3944d-1661-4473-827e-9041b4de359c)
1. Complete the onboarding by entering the details (legal name, email, and date of birth).
1. Click on **Continue**, and you will be taken _directly_ to the last step of the Stripe KYC with an **Agree and submit** button. You _should not be required_ to provide bank account details or other documents, even if on "Payout details" it might say "Information required" for the bank account.
1. Click on the **Agree and submit** button, and you will see "Thanks for adding information to set up your account..." notice and then in a few seconds get redirected to the **Payments > Overview** page (with the menu 'Payments' active).
1. You will see a popup window asking you if you want to setup payments and deposits or just enable payments. Click on "Start selling" and the popup window will close:
![pwtS5K.png](https://github.com/user-attachments/assets/da010adb-53e1-4a85-930e-1d571093b21d)
1. Go to the **Account details** page section and make sure that **Payments** are **enabled**.
![JFGmnJ.png](https://github.com/user-attachments/assets/f9be76bd-e9fa-42a1-85fc-5fab6a334a7d)
1. Click on the "Start receiving deposits" button from the "Verify your bank account to start receiving deposits" task, and you should be redirected to the Stripe KYC again (this time not embedded, but redirect to connect.stripe.com - it's expected):
![6Y51Qf.png](https://github.com/user-attachments/assets/3bf3c53a-4838-4e91-8a09-c48740b61ee2)
1. Provide all the details asked during the Stripe KYC, such as full address, phone number, social security number, test bank account, etc. On the last step, wait for all verifications to finish (they have "Verifying" loading badges) and then click the "Confirm" button.
1. You should be redirected to the Payments > Overview page. Check that both Payments and Deposits are enabled. Please note that it may take around 30 seconds to a minute for platform webhooks to arrive at your test store; in that case, you need to wait and refresh the page.
![CZ2nuE.png](https://github.com/user-attachments/assets/98018ede-64af-4828-a6d1-07a95db0418a)
