
## Prerequisites

Before beginning the installation, ensure you have completed the following steps:

* **Expo Account**: Create an account at [expo.dev](https://expo.dev) if you do not have one.
* **Authentication**: Navigate to the `./mobile` folder and run the following command to log in to your Expo account:
```bash
npx expo login

```


* **Project Setup**:
1. Log in to [expo.dev](https://expo.dev).
2. Navigate to **Projects** and select **Create a Project**.
3. Name the project **Movin' In** and click **Create**.


* **Project ID**:
1. Copy the **project ID** from the Movin' In project dashboard.
2. Open `./mobile/app.json` and paste the ID into the `extra.eas.projectId` field.




## Configuration

To run the mobile application, create a file named `.env` in the `./mobile` directory with the following content:

```text
MI_API_HOST=https://movinin.io:4002
MI_DEFAULT_LANGUAGE=en
MI_PAGE_SIZE=20
MI_PROPERTIES_PAGE_SIZE=8
MI_BOOKINGS_PAGE_SIZE=8
MI_CDN_USERS=https://movinin.io/cdn/movinin/users
MI_CDN_PROPERTIES=https://movinin.io/cdn/movinin/properties
MI_AGENCY_IMAGE_WIDTH=60
MI_AGENCY_IMAGE_HEIGHT=30
MI_PROPERTY_IMAGE_WIDTH=300
MI_PROPERTY_IMAGE_HEIGHT=200
MI_MINIMUM_AGE=21
MI_STRIPE_PUBLISHABLE_KEY=STRIPE_PUBLISHABLE_KEY
MI_STRIPE_MERCHANT_IDENTIFIER=MERCHANT_IDENTIFIER
MI_STRIPE_COUNTRY_CODE=US
MI_BASE_CURRENCY=USD
MI_WEBSITE_NAME="Movin' In"
MI_GOOGLE_WEB_CLIENT_ID=GOOGLE_WEB_CLIENT_ID

```

### Parameter Details

| Variable | Description |
| --- | --- |
| **MI_API_HOST** | The API endpoint. Replace `https://movinin.io` with your specific IP, hostname, or FQDN. |
| **MI_STRIPE_PUBLISHABLE_KEY** | Your Stripe publishable key from the Stripe dashboard. Use test mode for development. |
| **MI_STRIPE_MERCHANT_IDENTIFIER** | The merchant identifier registered with Apple for Apple Pay integration. |
| **MI_STRIPE_COUNTRY_CODE** | Two-letter ISO 3166 code (e.g., "US"). Required for Stripe payments. |
| **MI_BASE_CURRENCY** | Three-letter ISO 4217 alphabetic currency code (e.g., "USD" or "EUR"). |
| **MI_GOOGLE_WEB_CLIENT_ID** | Required for Google Sign-In. Refer to the [Social Login Documentation](https://github.com/aelassas/movinin/wiki/Social-Login-Setup#mobile-app). |


## Backend and Database Setup

1. **Database**: Install the demo database by following the [Demo Database Instructions](https://github.com/aelassas/movinin/wiki/Demo-Database).
2. **Backend Configuration**: Configure the `./backend` directory by following the [Run from Code](https://github.com/aelassas/movinin/wiki/Run-from-Code) guide.
3. **Start Backend**:
```bash
cd ./backend
npm run dev

```




## Running the Application

### Important Usage Note

The mobile application **cannot run using Expo Go**. It relies on native libraries and modules (such as Google Sign-In) that are not supported by the standard Expo Go client. You must use a custom development build (Expo Dev Client) or a native build via Android Studio or Xcode.

### Android

```bash
cd ./mobile
npm install
npm run android

```

### iOS

```bash
cd ./mobile
npm install
npm run ios

```


## Push Notifications

To enable push notifications for Movin' In:

1. Download the `google-services.json` file from the [Firebase Console](https://console.firebase.google.com/).
2. Place the file in the `./mobile` root directory.
3. Configure the file path in `./mobile/app.json` via the `googleServicesFile` setting.
4. Generate a new [private key](https://docs.expo.dev/push-notifications/fcm-credentials/) in Firebase and upload the resulting JSON file to your [Expo dashboard](https://expo.dev/).


## macOS iOS Support

For additional details on running the iOS application specifically on macOS, refer to the [ios.sh](https://github.com/aelassas/movinin/blob/main/mobile/ios.sh) script and instructions.

