## Test Fraud and Risk tools

### 1. Create site
Create a new site, complete the setup wizard, and select USD as the store currency and LA, USA as the store address. 

### 2. Enable the fraud protection feature by running 
`npm run wp option update wcpay_fraud_protection_settings_active 1`

### 3. Discoverability banner view (Release only, will be removed when moved over)
Go to payments and check if you can see the discoverability banner. Click on it should take you to settings. 

### 4.  Fraud tools welcome tour (Release only, will be removed when moved over)

On  Payments > Settings
Check if the tour modal should appear with: “Enhanced fraud protection as title”.

You should be able to navigate through it by clicking next and watch the modals popup next to the items it describes. 

At the end click on “Got it”. This should hide the popup and only show you the settings screen.

After clicking “Got It”, relaoding the page should not show the modal gain.

You can close the modal by pressing the "X" button or clicking on the "Got it" button at the end


Repeat the above steps on a mobile device, making sure there are no obvious issues with the flow.

### 5. Feature shows

<img width="795" alt="Screenshot 2023-03-22 at 07 50 35" src="https://user-images.githubusercontent.com/1713474/226813975-9bb7271e-9d0c-497d-b279-f179faa1b2d9.png">




### x. Main Settings panel

### x. Advanced modal
Enable the fraud protection feature by running npm run wp option update wcpay_fraud_protection_settings_active 1
Go to WCPay Settings, and you should see the Fraud Protection section on the end of the form, before the Advanced link.
Check if the section contains the "Advanced" checkbox, with the description matching the Figma design.
Check if the "Configure" button is only enabled when the advanced protection level is selected.
Check if the "Configure" button when clicked sends you to the Advanced protection settings page.
Check if the design of Advanced protection settings matches with the Figma design (Don't bother about the container width's and text breaking on different parts, because that's designed for different screen sizes).
Check if enabling/disabling some settings are saved when you click the "Save Changes" button, and not immediately saved by changing the values.
Check the save isn't triggered when there are some validation errors on forms containing extra fields, such as "Order velocity", "Purchase price threshold" and "Order item count" rules. The warnings will display a yellow box, and the errors will display a red box as stated in the figma.



Regular flow weekly testing.
Will be tested next.
