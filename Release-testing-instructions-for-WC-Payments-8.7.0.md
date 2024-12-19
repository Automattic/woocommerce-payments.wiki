# Add seller_message to failed order notes 

[PR #9934](https://github.com/Automattic/woocommerce-payments/pull/9934)

* Use card `4000 0000 0000 0002` for testing. 
* In the checkout, as a shopper, you will still see the generic decline `Your card was declined.`
* However, as a merchant, in the order note, you can see more details like this: 
![Markup on 2024-12-18 at 15:34:41](https://github.com/user-attachments/assets/89e333a7-46c5-4b75-8c34-b1140984391a)

