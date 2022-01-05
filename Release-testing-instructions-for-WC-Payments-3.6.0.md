# Initiate transactions export in server via download button

#### Expected outcome
When the total number of WCPay transactions is less than or equal to the number of visible transactions in the transactions list, an export will immediately be downloaded. Otherwise, if the transactions list is filtered, OR the total number of transactions exceeds the number of visible transactions in the transactions list, an async export will be emailed to the merchant.

#### Testing instructions

##### Browser Exports
* Ensure there are between 1 and 100 WCPay transactions completed on the connected account
* Via WP-Admin go to Payments > Transactions
* Expand the number of rows in the list to 100, then click the download button
* Ensure a CSV containing the transactions listed in the table view immediately downloads

##### Endpoint Exports

The following tests will require syncing accounts with larger numbers of transactions

###### Below 10K transactions
* If possible, sync a connected account with between 101 and 10000 transactions
* Again, click the download button, making sure the number of visible rows is `<` the total number of transactions to be exported
* Ensure a notice appears letting you know an export will be emailed to you
* Confirm you receive an email containing a download link for an export containing transactions that meet the criteria
* Select any filter (i.e. before December 1) and click the download link
* Ensure a notice appears letting you know an export will be emailed to you
* Confirm you receive an email containing a download link for an export containing transactions that meet the criteria

###### Above 10K transactions
* If possible, sync a connected account with `> 10000` transactions
* Again, click the download button
* Ensure a confirmation window appears asking if you would like to proceed. Confirm
* Ensure a notice appears letting you know an export will be emailed to you
* Confirm you receive an email containing a download link for an export containing transactions that meet the criteria
* Select any filter (i.e. before December 1) and click the download button
* Ensure no confirmation window appears
* Ensure a notice appears letting you know an export will be emailed to you
* Confirm you receive an email containing a download link for an export containing transactions that meet the criteria

