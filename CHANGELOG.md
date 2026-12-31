# Changelog

## 1.0.1

- Testnet payments are refused when the shop is in live mode
- The payment method is hidden until the IPN secret is set. Check it before updating
- Checkout parameters are now signed with your IPN secret, so changes made in the customer's browser can be detected
- Orders shown in another currency are charged in the store's base currency, so their payments are no longer refused
- Orders whose total has fractions of a cent are no longer refused because of rounding

## 1.0.0

- Marketplace / EQP readiness: add `composer.json`, ACL, GPL-3.0 license, README, and i18n
- Make user-facing strings translatable (PHP, JS, Knockout, admin config XML)
- Fix invalid `module.xml` sequence declaration
- Harden IPN handling (HMAC validation, no ObjectManager, repository/invoice services)
- Stop exposing IPN secret to the storefront
- Encrypt-friendly obscure admin fields for Merchant ID and IPN Secret
- Escape redirect payload output and remove XSS-prone HTML bindings
- Controllers implement `HttpGetActionInterface`; payment disabled by default until configured
- Default paid order status set to processing; debug logging gated by config
