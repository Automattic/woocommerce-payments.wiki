## Add support phone and email in the admin settings page [PR #5471](https://github.com/Automattic/woocommerce-payments/pull/5471)

### Testing steps

Test 1: 

- Visit wp-admin > Payments > Settings.
- See two new inputs like [this screenshot](https://user-images.githubusercontent.com/10045087/215711742-72bc4215-4399-4e69-ac25-24a114a5004f.png).
- Update them with a valid phone and a valid number. 
- Expectation: if an error message is displayed for either inputs, the `Save Changes` button is disabled. When both inputs have no error, the `Save Changes` button is enabled.

Test 2:

- After having valid saved values for either inputs, try to reload the settings page.
- Empty the input that has already had a valid value.
- Expectation: See the error message for that input like this: `Support email/phone cannot be empty once it has been set before, please specify`.

Reason for the behavior in test 2: Stripe does not require these fields when [creating](https://stripe.com/docs/api/accounts/create#create_account-business_profile-support_phone) or [updating](https://stripe.com/docs/api/accounts/update#update_account-business_profile-support_phone) an account, but also does not allow to unset them when they have already had some values (more details in [this discussion in the PR](https://github.com/Automattic/woocommerce-payments/pull/5471#discussion_r1094401446)).