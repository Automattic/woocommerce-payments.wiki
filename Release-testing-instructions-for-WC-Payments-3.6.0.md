# Initiate transactions export in server via download button

#### Notes

- It would be best to run these tests last as it requires having completed transactions on the connected account.

#### Expected outcome
When the total number of WCPay transactions is less than or equal to the number of visible transactions in the transactions list, an export will immediately be downloaded. Otherwise, if the transactions list is filtered, OR the total number of transactions exceeds the number of visible transactions in the transactions list, an async export will be emailed to the merchant.

#### Testing instructions

##### Browser Exports
* Ensure there are between 1 and 100 WCPay transactions completed on the connected account
* Via WP-Admin go to Payments > Transactions
* Expand the number of rows in the list to 100, then click the download button
* Ensure a CSV containing the transactions listed in the table view immediately downloads

##### Endpoint Exports (< 10000 Transactions)
* Access the following JN test site: https://civilian-partridge.jurassic.ninja/wp-admin (details on retrieving the password will be provided by release lead)
* Via WP-Admin go to Payments > Transactions
* Expand the number of rows in the list to 100, then click the download button
* Ensure a notification appears indicating an export will be emailed to the email address associated with the WCPay connected account.

##### Endpoint Exports (> 10000 Transactions)
As there are currently no test accounts containing `> 10000` transactions, it's not possible to test this case.
