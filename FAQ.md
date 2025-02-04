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
