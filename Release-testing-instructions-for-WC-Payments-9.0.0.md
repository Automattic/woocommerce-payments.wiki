### Changes to Download Transactions Functionality

https://github.com/Automattic/woocommerce-payments/pull/10211

* Open Payments → Transactions list view and click on the Export button
* A notice as below is displayed
<img width="582" alt="image" src="https://github.com/user-attachments/assets/e887fc08-8b7d-40a8-8699-8418defa4ee2" />

* In a few seconds a file is downloaded, and an email is also received.

NOTE: The same download flow is available for single page and  multiple page downloads. If the file is extremely large, the file will not be downloaded in browser, but only emailed.

### Stripe embedded account notifications component on the Overview page

https://github.com/Automattic/woocommerce-payments/pull/10314

#### Main flow

* Reset the current account if you have one
* Navigate to Payments > Connect and kick off new onboarding process
* Pick `More than 100M` annual revenue in the MOX and other params as you prefer
* On the embedded step, write `address_line1_no_match` in Address line 1 and `1111` as last 4 digits of the SSN (to trigger certain verification conditions). You must pass in legitimate values for the `city`, `state`, and `postal_code` arguments. Leave phone number empty.

![image](https://github.com/user-attachments/assets/e9717e18-9dd1-448f-beb6-e75d8b734cf8)

* On the next screen, type `111111111` in the SSN to trigger identity mismatch.

![image](https://github.com/user-attachments/assets/ca86686c-e646-4b81-a82a-800d9cd06421)

* For bank account, type `110000000` and `000999999992` to trigger another verification.

![image](https://github.com/user-attachments/assets/c7c8897c-db84-469e-88a3-fe37a213d55e)

* Notice that the details are incomplete. Click agree and submit

![image](https://github.com/user-attachments/assets/ba919daa-34c7-419e-a273-0ea5a0876dae)

* You'll get redirected to the overview page. You will see the embedded notifications component which may look different within few minutes but eventually it'll look like this. The component loading takes few seconds, but that's how it works on https://furever.dev. Theoretically we could use some loader, but I guess it's OK like this.

![image](https://github.com/user-attachments/assets/e4d760fc-bec3-4df4-ab9c-79cc42ac81ba)

* Click Update and update the details using the component, Click continue.

![image](https://github.com/user-attachments/assets/943f8a90-d2ad-495b-93aa-9442e2c42068)
![image](https://github.com/user-attachments/assets/6cb5bf29-ffa8-40bf-9f35-930c2da7f249)

* Verify your bank account. You'll need to set up proper account for payouts. See images below.

![image](https://github.com/user-attachments/assets/aaee61c6-1445-4184-adc7-010058a97294)
![image](https://github.com/user-attachments/assets/3b36ec87-656e-4755-b40b-1d4e847ec9a9)
![OZ8XL3.png](https://github.com/user-attachments/assets/03ea01d7-1dbe-4302-9cb1-5e18b91fbca1)
![image](https://github.com/user-attachments/assets/53581ff1-181e-4948-8141-04f104474a2f)
![image](https://github.com/user-attachments/assets/334cac3b-2afc-441d-9a7b-c9c066a2d0c7)

* Now you should be good! Click confirm

![image](https://github.com/user-attachments/assets/ac2a7ce3-a788-4b26-a93a-9bad5e590017)

* The component will disappear, but unfortunately it does not reload the page. 

![image](https://github.com/user-attachments/assets/e6039afd-6317-4f8f-b5a0-40a7252a44f4)

* Reload it manually. All should be green now.

![image](https://github.com/user-attachments/assets/13d1298d-f3c9-4127-afa0-0c20e19aff11)

#### Testing progressive onboarding

* Reset the account created during steps above.
* Onboard new progressive account using the params below. Note that in JN site it can't be possible if all slots are booked.

<img width="1675" alt="image" src="https://github.com/user-attachments/assets/e9fa5cbd-c86b-4f6b-981d-5dde616939e6" />

* Fill in the needed values. Click continue. Then Agree and Submit on the next screen.

![image](https://github.com/user-attachments/assets/985b26d9-0bf1-4a50-b8a1-1791fafcd961)

* Click "Start selling" 

![image](https://github.com/user-attachments/assets/17cc9589-ff50-40fd-bd9d-50fd3549f15d)

* You should see embedded component loaded. 

![image](https://github.com/user-attachments/assets/50c145f1-d2e6-4707-9403-230c848d911d)

* Click Update on the embedded component. Add the data there. Click continue. Then enter test bank account credentials. Click confirm.

![image](https://github.com/user-attachments/assets/86e658b2-bbc6-4cb9-91ec-13aaa055a0dc)

* The notice shouldn't be there anymore. Reload the page. Should be all green now.

<img width="783" alt="image" src="https://github.com/user-attachments/assets/ecc61f92-eef8-4080-b334-fe8c50c00f1d" />

### Stripe embedded account management component on the Settings page

https://github.com/Automattic/woocommerce-payments/pull/10287

#### Main flow

* Reset the current account if you have one
* Navigate to Payments > Connect and kick off new onboarding process
* Pick `More than 100M` annual revenue in the MOX and other params as you prefer
* On the embedded step, write `address_line1_no_match` in Address line 1 and `1111` as last 4 digits of the SSN (to trigger certain verification conditions). You must pass in legitimate values for the `city`, `state`, and `postal_code` arguments. Leave phone number empty.

![image](https://github.com/user-attachments/assets/e9717e18-9dd1-448f-beb6-e75d8b734cf8)

* On the next screen, type `111111111` in the SSN to trigger identity mismatch.

![image](https://github.com/user-attachments/assets/ca86686c-e646-4b81-a82a-800d9cd06421)

* For bank account, type `110000000` and `000999999992` to trigger another verification.

![image](https://github.com/user-attachments/assets/c7c8897c-db84-469e-88a3-fe37a213d55e)

* Notice that the details are incomplete. Click **Agree and submit**

![image](https://github.com/user-attachments/assets/ba919daa-34c7-419e-a273-0ea5a0876dae)

* After being redirected to the Overview page, go to Payments > Settings. Scroll down to the **Account Details** section and confirm that a loader appears before the account management component is fully displayed.

* Verify the Account Management component is displayed successfully.

![image](https://github.com/user-attachments/assets/207e6412-9c5f-4e2a-82c0-5d1915ec7f5c)

* Click Edit button under Personal Details section.

![image](https://github.com/user-attachments/assets/6c26407d-612a-4f85-9f8f-382e35e55508)

* Fill the required fields and click Save button.

![image](https://github.com/user-attachments/assets/fe63ebb7-ea02-472f-8398-9907c81de722)

* If the section is still unverified, click the Edit button again and use Test Mode to validate the Personal ID.
* Confirm that the section is successfully verified. Then, navigate to the Overview page and ensure that Payments are Enabled and Payouts are set to Automatic.

#### Testing progressive onboarding

*Reset the account created in the previous steps.
* Start onboarding a new progressive account using the parameters below.
Note: This may not be possible on a JN site if all slots are occupied.

<img width="1675" alt="image" src="https://github.com/user-attachments/assets/e9fa5cbd-c86b-4f6b-981d-5dde616939e6" />

* Enter your details and click Continue.
* On the next screen, review the information and select Agree and Submit.
* After being redirected to the Overview page, go to Payments > Settings. Scroll down to the Account Details section and confirm that a loader appears before the account management component is fully displayed.

* Verify the Account Management component is displayed successfully.

![image](https://github.com/user-attachments/assets/207e6412-9c5f-4e2a-82c0-5d1915ec7f5c)

* Click Edit button under Personal Details section.

![image](https://github.com/user-attachments/assets/6c26407d-612a-4f85-9f8f-382e35e55508)

* Fill the required fields and click Save button.

![image](https://github.com/user-attachments/assets/fe63ebb7-ea02-472f-8398-9907c81de722)

* If the section is still unverified, click the Edit button again and use Test Mode to validate the Personal ID.
* Confirm that the section is successfully verified. Then, navigate to the Overview page and ensure that Payments are Enabled and Payouts are set to Automatic.