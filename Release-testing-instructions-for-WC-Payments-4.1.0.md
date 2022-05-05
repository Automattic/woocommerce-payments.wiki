## Test Stripe Link payment method

A new payment method ( [Stripe Link](https://stripe.com/docs/payments/link/accept-a-payment), this link might not be available for everyone but it's not necessary to follow the testing instructions below ) is added. 

In admin panel, `WooCommerce Payments -> Express checkout` we need to add an option to enable Stripe Link Payment method.

![](https://user-images.githubusercontent.com/82826872/163114655-3d5f2942-b587-46f7-b529-ad14b7ed6a07.png)

**Testing instructions**

* go to `WooCommerce Payments`
* If `Enable the new WooCommerce Payments checkout experience` and `Enable in your store` button shows on, enable one of the additional payment method.
* check Credit card payment method -> Link payment method should be shown under express checkout section
* uncheck Credit card payment method -> Link payment method should NOT be shown under express checkout section
* enable Link payment method
* create an order, go to checkout page and complete all checkout fields. Select also 1click payment under credit card fields
* finish the order
* create another order, go to checkout page and complete the email
* a pop-up should be shown to type the pin ( 0 0 0 0 0 0 for tests )
* all checkout billing fields should be completed
* the order should be completed without errors
* check transaction list and transaction details page. The Link icon should be displayed as payment method.
![](https://user-images.githubusercontent.com/12542046/163197046-84cc7b1f-69d5-441b-afb7-2a17afe92af0.png)


Note: The link payment method type only supports USD currency.

## VAT invoices for processing fees

Some merchants need an invoice for the processing fees we charge them for using our platform, even if we don’t collect taxes on them. Stripe doesn’t offer these invoices for express accounts, so we want to enable merchants to download such invoices without our manual intervention. 

To do so, we have added a new Documents page in WooCommerce Payments — which allows merchants to be notified of and access platform-generated documents —, and the actual VAT invoices — which include the merchant's tax-related data, and the fee data based on the transactions they processed.

Both of these features are only enabled for merchants from Austria, Belgium, Switzerland, Germany, Spain, France, the UK, Ireland, Italy, Netherlands, Poland, and Portugal.

### Testing instructions

Before running the tests outlined here:
1. Make sure you are using an account from one of the countries listed above
1. Reach out to @shendz and request an invoice to be created for your account. Please include your Stripe account ID in the request

#### Documents page

1. Check that a new "Documents" link is available under the "Payments" menu
    1. If using an account from a country other than the listed above, make sure the menu is not displayed and switch to an account from a supported country
1. Click on that link and make sure the Documents page is loaded
    1. If your invoice hasn't been created yet, you should see a "No data to display" notice
    1. If your invoice has already been created, you should see it listed in this page
        1. Check that its type is "VAT Invoice" and its description is "VAT invoice for May 1, 2022 to May 31, 2022"
1. Select the "Advanced filters" option under the "Show" dropdown
1. Make sure the "Date" and "Type" filters are working correctly

#### Providing VAT details and downloading an invoice

1. Once your invoice is created, go to the "Documents" page
1. Click on the "Download" link next to the invoice
1. Make sure a "VAT details" modal opens up with a form
1. Click on the "I’m registered for a VAT number" checkbox and check that a new input shows up with the country prefix already filled
1. Provide an invalid VAT number, like 1234567890, and click on "Continue"
1. Make sure the "The provided VAT number failed validation" error message is displayed
1. Update the VAT number to a valid one and click on "Continue"
    1. Here's some valid VAT numbers for some countries:
        1. GB: 177596254 (VIRGIN GALACTIC LTD)
        1. IE: 6388047V (GOOGLE IRELAND LIMITED)
        1. CH: 116.281.710 MWST (Groupe TVA, Nestlé S.A.)
        1. FR: 92542014428 (SAS NESTLE FRANCE)
1. Check that the first step of the form was completed, and the second step has "Business name" and "Address" pre-filled with the information from the VAT number provided
    1. Some countries, like Switzerland, do not provide the company name and address as part of the VAT check. In such cases the fields on the second step should be blank
1. Provide a "Business name" and "Address" and click on "Confirm"
    1. If the form had some pre-filled values, feel free to edit or keep them
    1. Once this form is submitted, all invoices will be generated with the values provided here. It's not possible to resubmit the VAT details for an account
1. Make sure the modal closes after the form is submitted, and a new tab opens with the invoice
1. Check that the invoice tab automatically opens the print dialog
1. Save the invoice as PDF and check that it matches the example below
    1. Depending on the browser, the invoice may have a header or footer, which can usually be disabled on the print dialog before saving the file
    1. If no transactions have been processed for your account, you should see a "No transactions were processed during this period" message in the invoice instead of the values in the example
    1. If transactions have been settled in multiple currencies, the invoice should list one line item and total per currency
    1. Make sure that the information provided in the "VAT details" form is used in the invoice under "Provided to"

<details>
 <summary>Example invoice</summary>
 <img width="901" alt="example-invoice" src="https://user-images.githubusercontent.com/7714042/165765406-4690d178-e113-4bfc-8670-cb2b92e7d7d0.png">
</details>

#### Stored VAT details

1. After going through the previous steps, close the invoice tab
2. Click on the "Download" button for the invoice and make sure it opens without asking for the VAT details
3. Close the invoice tab again, and refresh the "Documents" page
4. Click on the "Download" button for the invoice and make sure it opens without asking for the VAT details

#### Invoice notification

1. Once your invoice has been created, you should receive an email notifying you about it
1. Open that email and check that it matches the template and copy provided below
1. Click on the "Documents dashboard" link from the email and make sure it takes you to the "Document" page
1. Click on the "View report" button and make sure the invoice is generated
1. Click on the "unsubscribe from future notifications about VAT Invoice documents" link and make sure you've been unsubscribed successfully
1. After unsubscribing, ask @shendz to create another invoice for your account and make sure you receive no emails about it
1. Check that the new invoice shows up in the "Documents" page

<details>
 <summary>Example notification</summary>
 <img width="1105" alt="example-email" src="https://user-images.githubusercontent.com/7714042/165766210-b5590b80-0829-4041-aded-4cec5a25070b.png">
</details>

***

## Test UPE payment form appearance on Classic & WC Blocks checkout

### On Classic Checkout

1. Enable UPE checkout using Dev Tools.
2. Add any product to cart and go to Classic Checkout.
3. Confirm that fonts & input element styles on the checkout page matches the UPE payment form. (Refer screenshots section below)
4. Try changing the theme to a different one and confirm that the new styles are added to the UPE payment form. (Refer screenshots section below)

### On WC Blocks Checkout

1. Enable UPE checkout using Dev Tools.
2. Install `WooCommerce Blocks` and setup a page for Block Checkout. 
3. Add any product to cart and go to Block Checkout.
4. Confirm that fonts & input element styles on the block checkout page matches the UPE payment form. (Refer screenshots section below)
5. Try changing the theme to a different one and confirm that the new styles are added to the block checkout UPE payment form. (Refer screenshots section below)


<details>
 <summary>Screenshots</summary>

 ### On Storefront theme:

 ![Storefront - Classic Checkout](https://camo.githubusercontent.com/1e74a8d16ad0aedf895db0c7cde458297e31a119968fc40e8411db8ebab682dd/68747470733a2f2f63646e2d7374642e64726f706c722e6e65742f66696c65732f6163635f313130343230362f777a31355547)

 ![Storefront - Blocks Checkout](https://camo.githubusercontent.com/a1c31833aee6292cd44c48342590e9639f4bf5d66c97483da4aefaf9ccc86e41/68747470733a2f2f63646e2d7374642e64726f706c722e6e65742f66696c65732f6163635f313130343230362f4d55336b7444)

 ***

 ### On Twenty Twenty-One theme:

 ![Twenty Twenty-One - Classic Checkout](https://camo.githubusercontent.com/af13af159911c5c0404496d21e3e4281b2fdeb7bf772fc17bcbe25dd6a67160d/68747470733a2f2f63646e2d7374642e64726f706c722e6e65742f66696c65732f6163635f313130343230362f6a3065746550)

 ![Twenty Twenty-One - Blocks Checkout](https://camo.githubusercontent.com/1b2c1288fa67cd91c703890946098a73c3ac3ae300a7804cebe60a05a03e44f2/68747470733a2f2f63646e2d7374642e64726f706c722e6e65742f66696c65732f6163635f313130343230362f6d7235666377)

 ***

 ### On Deli theme:

 ![Deli - Classic Checkout](https://camo.githubusercontent.com/ce4188cbf6f59592c1af3269e25858ffce5976350cdf34f350230be399b5d7bd/68747470733a2f2f63646e2d7374642e64726f706c722e6e65742f66696c65732f6163635f313130343230362f4f4e6f4f526e)

 ![Deli - Block Checkout](https://camo.githubusercontent.com/a38154b7a8a20b6ab2518870aa74f019d4930e74d4ac0e02071f7e86bcc83f9c/68747470733a2f2f63646e2d7374642e64726f706c722e6e65742f66696c65732f6163635f313130343230362f543649556732)

</details>

## Remove the color fields and icon on receipt settings page

We are removing Stripe specific branding options from the Card Readers page.

### Testing instructions:

1. Go to Payments > Card Readers > Receipt Details
1. Check that the icon upload and color picker controllers are no longer present
1. Check that the text below Branding section is updated.
1. Check that settings can be updated/saved without errors

### Screenshots

![](https://user-images.githubusercontent.com/1553182/164744171-c8f9f736-789d-4976-8b50-d8d1918a5134.png)

