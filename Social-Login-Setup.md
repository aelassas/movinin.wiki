### Social Login Setup (Google, Apple, Facebook)

Movin' In supports social login integration through **Google**, **Apple**, and **Facebook**. To enable these authentication providers, you need to create developer credentials for each provider and configure your `frontend/.env` file accordingly.

#### Prerequisites

Before to begin, make sure these settings are correctly configured with your domain in `backend/.env`:
```env
MI_AUTH_COOKIE_DOMAIN=localhost
MI_ADMIN_HOST=http://localhost:3003/
MI_FRONTEND_HOST=http://localhost/
```

#### 1. Google Authentication

To enable Google Sign-In:

1. Go to the [Google Cloud Console](https://console.cloud.google.com/apis/credentials).
2. Create a new **OAuth 2.0 Client ID** under **APIs & Services > Credentials**.
3. Choose **Web Application** as the application type.
4. Add your **authorized JavaScript origins** and **redirect URIs** (e.g., `https://yourdomain.com`).
5. Copy the **Client ID** and set it in your `frontend/.env` file:
   ```env
   VITE_MI_GG_APP_ID=your-google-client-id
   ```
6. Make sure the OAuth consent screen is properly configured and published for external use.

#### 2. Apple Authentication

To enable Apple Sign-In:

1. Go to the [Apple Developer Account Portal](https://developer.apple.com/account/resources/).
2. Register a new **Service ID** and enable **Sign in with Apple**.
3. Configure your **Web Authentication** settings:
   - Add your domain.
   - Add a return URL (e.g., `https://yourdomain.com/apple/callback`).
4. Generate a **key** for the service:
   - Save your **Client ID**, **Team ID**, **Key ID**, and **Private Key (.p8 file)**.
5. Set the Apple Service ID in your `frontend/.env` file:
   ```env
   VITE_MI_APPLE_ID=your-apple-service-id
   ```
6. You may need to configure backend Apple token verification using the private key.


#### 3. Facebook Authentication

To enable Facebook Login:

1. Go to the [Facebook Developers Console](https://developers.facebook.com/apps/).
2. Create a new app and choose **Consumer** as the app type.
3. In the app dashboard, add **Facebook Login** as a product.
4. Under **Facebook Login > Settings**, configure:
   - Your **redirect URI** (e.g., `https://yourdomain.com/facebook/callback`)
   - Your **valid OAuth redirect URIs**
   - Your **app domain**
5. Copy the **App ID** and set it in your `frontend/.env` file:
   ```env
   VITE_MI_FB_APP_ID=your-facebook-app-id
   ```
6. Set the app to **Live Mode** to allow login from external users (non-admin/test users).

#### Notes

- Restart the development server after updating any `.env` values.
- On production, restart backend server (movinin service) and re-deploy frontend after updating any `.env` values.
- Make sure your OAuth domains are secured with **HTTPS** and match the configured URIs for each provider.
