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