# Warn about dev mode enabled on new onboarding flow choice

## Testing instructions
- Check that Dev mode and Progressive Onboarding flag are **enabled** in dev tools, enable if not
- Start onboarding new account (payments/connect -> finish setup)
- Verify that you see the notice explaining how dev mode works
<img width="298" alt="image" src="https://github.com/Automattic/woocommerce-payments/assets/79862886/71d152c3-6915-47bf-90b7-cbdbf4ea9a31">

- Onboard new builder account (second radiobutton)
- After onboarding and getting redirected to overview page, click _Set up live payments_ button
- You'll be onboarding again, now fill all the data and pass Stripe KYC (it'll be test because of dev mode though)
- Onboarding should pass successfully (you're redirected to the overview page)