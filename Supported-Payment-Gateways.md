Movin' In supports Stripe and PayPal payment gateways. You can choose either to use Stripe or PayPal for payments.

## Supported countries
* [List of countries supported by Stripe](https://stripe.com/global)
* [List of countries supported by PayPal](https://www.paypal.com/us/webapps/mpp/country-worldwide)

If your country is not supported by Stripe, you can check if it is supported by PayPal. And if so, you can use PayPal payment gateway instead of Stripe.

## Stripe Configuration
### API
To use stripe, you need to set the following settings in api/.env:
```
MI_STRIPE_SECRET_KEY=STRIPE_SECRET_KEY
```
You can find Stripe secret key in [Stripe Developer Dashboard](https://dashboard.stripe.com/login).

### Frontend
To use stripe, you need to set the following settings in frontend/.env:
```
VITE_MI_PAYMENT_GATEWAY=Stripe # Stripe or PayPal
VITE_MI_STRIPE_PUBLISHABLE_KEY=STRIPE_PUBLISHABLE_KEY
```
You can find Stripe publishable key in [Stripe Developer Dashboard](https://dashboard.stripe.com/login).

### Mobile App
To use Stripe, you need to set the following settings in mobile/.env:
```
BC_STRIPE_PUBLISHABLE_KEY=STRIPE_PUBLISHABLE_KEY
BC_STRIPE_MERCHANT_IDENTIFIER=MERCHANT_IDENTIFIER
BC_STRIPE_COUNTRY_CODE=US
```

## Paypal Configuration
### API
To use PayPal, you need to set the following settings in api/.env:
```
MI_PAYPAL_CLIENT_ID=PAYPAL_CLIENT_ID
MI_PAYPAL_CLIENT_SECRET=PAYPAL_CLIENT_SECRET
```
You can find PayPal keys in [PayPal Developer Dashboard](https://developer.paypal.com/dashboard).

For production, once your PayPal app is [verified](https://developer.paypal.com/api/rest/production/) you need to set:
```
MI_PAYPAL_SANDBOX=false
```

### Frontend
To use PayPal, you need to set the following settings in frontend/.env:
```
VITE_MI_PAYMENT_GATEWAY=PayPal # Stripe or PayPal
VITE_MI_PAYPAL_CLIENT_ID=PAYPAL_CLIENT_ID
```

### Mobile App
The mobile app only supports Stripe. PayPal is not supported yet.