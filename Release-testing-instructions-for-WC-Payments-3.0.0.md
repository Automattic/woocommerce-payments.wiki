# Test that csv files do not contain ' in front of negative numbers

#### Expected outcome: 
Cvs files containing negative numbers should not have a ' in front of the - 

#### Testing instructions:

1. As a shopper create an order for any product.
1. Complete the checkout process.
1. Complete the Refund process using WooCommerce payments method.
1. Go to Payments->Transactions.
1. Click on download
1. Open the csv file
1. Check that there is no ' in front of negative numbers


# Test explicit prices in refund sentences in Transaction Details page

#### Expected outcome: 
The prices describing refund operations were not displayed in explicit formats (i.e. $12,50 USD with the currency code appended to the end), we fixed that and now they should contain explicit prices.

#### Testing instructions:

1. As a shopper create an order for any product.
1. Complete the checkout process.
1. Go WooCommerce->Orders and click on the order created in above step.
1. Complete the Refund process using WooCommerce payments method.
1. Go to Payments->Transactions.
1. Sync the transactions from Stripe if not visible in the Transactions screen
1. Open the Transaction for above order.
1. Observe that amounts are displayed in an Explicit format for Refund transaction sentences

# Test the Download button on Deposits page

<img width="1087" alt="image" src="https://user-images.githubusercontent.com/1288616/130308640-deed93e8-1b4c-4b88-bb18-87c11cf3cdf0.png">

#### Expected outcome

On clicking the download button:

* a CSV export of the current view of deposits list gets downloaded
* the [event](https://mc.a8c.com/tracks/events/event.php?eventname=wcadmin_wcpay_deposits_download) is captured in [Tracks](PCYsg-r6P-p2) tool

#### Testing instructions

1. Visit **Payments** → **Deposits**.
2. Click the **Download** button in the right upper corner of table.
3. Adjust filters, sorting, and column display, and click Download again to ensure the changes are reflected in the exported CSV.

# Test Add currencies modal compatibility with Guttenberg plugin
1. Enable the Gutenberg plugin
2. Check that enabled currencies modal looks according to the screenshots (desktop + mobile)
3. Disable the Gutenberg plugin
4. Check that enabled currencies modal still looks according to the screenshots (desktop + mobile) 

Before
<br/>
<img height="400" alt="image" src="https://user-images.githubusercontent.com/4500952/129397653-a8645f8e-3f2a-4d34-bcd5-384299bba10c.png"/>
<img height="400" alt="image" src="https://user-images.githubusercontent.com/4500952/129397594-5e00eaf1-75df-46f2-a261-c266836e1fb0.png"/>
<br/>
After 
<br/>
Desktop <img height="400" alt="image" src="https://user-images.githubusercontent.com/79862886/131908988-9f0a9157-dcd5-47d6-a09d-0c321c26ffe8.png"/>
Mobile <img height="400" alt="image" src="https://user-images.githubusercontent.com/79862886/131980199-69deb5d1-d2e4-4b61-8a8a-ad1d56aebe0c.png"/>
<br/>

# Test currency format in admin refund button

#### Expected outcome: 
Admin order refund button should use the order currency format instead of the store one.

#### Testing instructions:

1. With the store currency in USD.
1. Edit an order in EUR
1. Click on refund and change any item QTY to show an amount greater than zero on the button.
1. Currency format should match the screenshot.

| Before | After |
| - | - |
|<img width="290" alt="Screenshot 2021-09-03 at 14 09 06" src="https://user-images.githubusercontent.com/7670276/132002894-fb3f8f40-01e9-446f-b544-f24809e9cd2b.png">|<img width="294" alt="Screenshot 2021-09-03 at 14 05 01" src="https://user-images.githubusercontent.com/7670276/132002751-ea13a622-da36-4bdb-a0dd-10cb0f5ac5d4.png">|

# Test selected currencies clear upon clicking "Close/Cancel" button on "Add enabled currencies" modal

#### Expected outcome: 
Admin selects new currencies and cancel the modal without saving. When opening the modal again, the selected currencies are not selected.

#### Testing instructions:
- Go to Payment->Setting->Multi-currency.
- Click on "Add Currencies" button.
- Select some currencies and click on "Close/Cancel" button.
- Again click on "Add Currencies" button.
- Observe that selected currencies clear upon clicking "Close/Cancel" button.
- Observe only the already enabled currencies appear as selected.


| Before | After |
| - | - |
| https://user-images.githubusercontent.com/41110392/124621999-5822c100-de98-11eb-8b27-3e0979ffffda.mp4 | https://cdn-std.droplr.net/files/acc_1185504/SumTEQ |