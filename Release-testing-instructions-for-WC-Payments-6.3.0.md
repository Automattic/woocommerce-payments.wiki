## Fraud and Risk Tools Welcome Tour Display Updates

The Fraud and Risk Tools welcome tour has been updated to only display on the settings page if it hasn't already been dismissed ***and*** the merchant clicked on the Learn More button on the Fraud and Risk Tools discoverability banner.

**Testing instructions:**

1. After onboarding a new account on a new test site, visit the WooPayments settings page.
2. After the page loads, the screen should not become inactive, nor smooth scroll to the bottom of the page, and the welcome tour should not show.
3. Visit the WooPayments overview page.
4. Click the 'Learn more' button on the Fraud and Risk Tools discoverability banner at the top of the page.

![frt-banner-new](https://github.com/Automattic/woocommerce-payments/assets/60988591/0fe1953f-50be-4690-a0ac-03ff59264af5)

5. Upon page load, the screen should become inactive, and smooth scroll to the bottom of the settings page where the Fraud Protection section is. You should see the welcome tour card.

![frt-welcome-tour](https://github.com/Automattic/woocommerce-payments/assets/60988591/60a696c0-92f4-4214-ba4e-dea574cfffcf)

6. Dismiss the tour card by clicking the X in the top right or clicking through the four tour steps.
7. Go back to the WooPayments overview page. Click the learn more button once more.
8. Upon page load the screen should remain active, the page should smooth scroll to the Fraud Protection section, but the welcome tour should not re-appear.
