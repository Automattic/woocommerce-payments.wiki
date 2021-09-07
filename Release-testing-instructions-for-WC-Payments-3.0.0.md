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