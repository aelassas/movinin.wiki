Here you can find a list of questions and answers relating to Movin' In.

## Is Movin' In free to use, or are certain features restricted?

Movin' In is free and open source. Movin' In is licensed under the [MIT License](https://github.com/aelassas/movinin/blob/main/LICENSE). The license is permissive. This means that you have lots of permission and few restrictions. You have permission to use the code, to modify it, to publish it, make something with it and sell it, etc.

There are no locked or restricted features. If you deploy Movin' In on your server, you can access all features available.

On demo links provided on GitHub, some features are locked. If you want to unlock these features, contact the [project owner](https://github.com/aelassas) by email.

## Is there a link to make donations?

Yes, of course. You can donate through [GitHub Sponsorship](https://github.com/sponsors/aelassas) (one-time or monthly), [PayPal](https://www.paypal.me/aelassaspp), or [Buy Me a Coffee](https://buymeacoffee.com/aelassas). Even a simple star on the [GitHub repository](https://github.com/aelassas/movinin) helps spread the word and is greatly appreciated.

## How can I hide agencies from the frontend?

`VITE_MI_HIDE_AGENCIES` setting allows to toggle agency visibility in the frontend.

To hide agencies from the frontend, simply set it to `true` in *frontend/.env*:
```
VITE_MI_HIDE_AGENCIES=true
```

Then re-run the frontend if you are in a development environment or redeploy the frontend if you are in a production environment.

## How do I set up brevo as email provider?

First sign up on brevo: https://www.brevo.com/products/transactional-email/

Second, enter your information, check "I don't have a website" if you don't have one.

Third, enter your address.

Fourth, enter info about your organization and check "I don’t want to receive product updates, marketing tips, or promotional content from Brevo. "

Fifth, enter and validate your phone number.

Finally, you will enter the brevo dashboard.

Click on your organization name on the top right corner, then SMTP & API.

Copy your STMP login email (ex: 8627f6003@smtp-brevo.com), and your master password.

Paste your smtp login and master password in api/.env:

```
BC_SMTP_HOST=smtp-relay.brevo.com
BC_SMTP_PORT=587
BC_SMTP_USER=your-smtp-login@smtp-brevo.com
BC_SMTP_PASS=YOUR_MASTER_PASSWORD
BC_SMTP_FROM=your-email-used-in-sign-up@gmail.com

```

Once you finished with .env, restart movinin.service:

```
sudo systemctl restart movinin.service
```

## How to create admin account?

Once you install everything, go the following page on the admin dashboard: http://your-domain:3003/sign-up and create your admin from there. Make sure your smtp settings in api/.env are working because you will receive an email to validate your admin account.

Once you create your admin user, disable the sign up page of the admin dashboard by commenting the following line in backend/src/App.tsx like so:
```jsx
{/* <Route path="/sign-up" element={<SignUp />} /> */}
```

And re-deploy the backend.