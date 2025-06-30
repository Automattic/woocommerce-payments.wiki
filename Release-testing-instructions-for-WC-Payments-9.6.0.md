# Onboard via Launch Your Store (LYS)

This is a new flow, available only in combination with WooCommerce 10.0.0-rc1 and further. See instructions [here](https://github.com/Automattic/woocommerce-payments/wiki/Testing-instructions-for-critical-flows#onboard-via-launch-your-store-lys)

---

# Fix payment methods logos width calculation in block editor preview

We fixed the width calculation for payment method logos in the block editor preview. Previously, the component was using window.innerWidth in all contexts, which led to incorrect width calculations when rendered inside the block editor's preview iframe. This caused the payment method logos to display incorrectly in the editor preview.

1. As a merchant, Navigate to WP Admin > Pages and edit the block based checkout page.
1. In the editor, use the View button to switch between the available modes: Desktop, Tablet, Mobile.
1. Make sure that the payment method logos do not overrun the container.
1. As a shopper, add a product and go to the block based checkout
1. Resize the page to make sure the payment method logos are rendered correctly.