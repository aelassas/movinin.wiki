## Prerequisites

To build the Movin' In mobile application, ensure the following tools are installed on your machine:

* **Node.js LTS release**
* **Git**
* **eas-cli**: Install this globally using the following command:
```bash
npm i -g eas-cli
```




## Configuration

### Firebase and Expo Setup

1. **Google Services**: Download the `google-services.json` file from your Firebase project and place it in the `./mobile` root directory. The application will not build without this file.
2. **Firebase Server Key**: In the [Expo dashboard](https://expo.dev), navigate to **Credentials > Service Credentials > Google Cloud Messaging Token** and set your Firebase Server key as required.
3. **Expo Account**: Create an account at [expo.dev](https://expo.dev) if you do not have one.
4. **Project Creation**:
* Log in to the Expo dashboard.
* Click **Projects**, then **Create a Project**.
* Set the project name to **Movin' In** and click **Create**.


5. **Project Identification**:
* Copy the **Project ID** from the Movin' In project dashboard.
* Open `./mobile/app.json` and paste the ID into the `extra.eas.projectId` field.
* Update the `owner` field with your Expo username.


6. **Authentication**: Log in to the Expo CLI by running:
```bash
npx expo login

```


7. **Access Token**: Generate an Expo Access Token in **Account Settings > Access Tokens**. Add this to your `api/.env` file:
```text
MI_EXPO_ACCESS_TOKEN=YOUR_EXPO_ACCESS_TOKEN
```



### Environment Variables

Create a file named `.env` in the `./mobile` directory. Use the following configuration and replace placeholder values with your specific data:

```text
MI_API_HOST=https://movinin.io:4004
MI_DEFAULT_LANGUAGE=en
MI_PAGE_SIZE=20
MI_PROPERTIES_PAGE_SIZE=8
MI_BOOKINGS_PAGE_SIZE=8
MI_CDN_USERS=https://movinin.io:4002/cdn/movinin/users
MI_CDN_PROPERTIES=https://movinin.io:4002/cdn/movinin/properties
MI_AGENCY_IMAGE_WIDTH=60
MI_AGENCY_IMAGE_HEIGHT=30
MI_PROPERTY_IMAGE_WIDTH=300
MI_PROPERTY_IMAGE_HEIGHT=200
MI_MINIMUM_AGE=21
MI_STRIPE_PUBLISHABLE_KEY=STRIPE_PUBLISHABLE_KEY
MI_STRIPE_MERCHANT_IDENTIFIER=MERCHANT_IDENTIFIER
MI_STRIPE_COUNTRY_CODE=US
MI_STRIPE_CURRENCY_CODE=USD
MI_WEBSITE_NAME="Movin' In"
MI_GOOGLE_WEB_CLIENT_ID=GOOGLE_WEB_CLIENT_ID
```

| Variable | Description |
| --- | --- |
| `MI_API_HOST` | The API endpoint. Replace `https://movinin.io` with your specific IP or FQDN. |
| `MI_STRIPE_PUBLISHABLE_KEY` | Your Stripe publishable key from the Stripe dashboard. Use test mode for development. |
| `MI_STRIPE_MERCHANT_IDENTIFIER` | The merchant identifier registered with Apple for Apple Pay integration. |
| `MI_STRIPE_COUNTRY_CODE` | Two-letter ISO 3166 code (e.g., "US"). Required for Stripe payments. |
| `MI_BASE_CURRENCY` | Three-letter ISO 4217 alphabetic currency code (e.g., "USD" or "EUR"). |
| `MI_GOOGLE_WEB_CLIENT_ID` | Required for Google Sign-In. Refer to the [Social Login Documentation](https://github.com/aelassas/movinin/wiki/Social-Login-Setup#mobile-app). |


## Production Build

To prepare the application for a production environment:

1. **Security**: Use HTTPS for the Movin' In API.
2. **Network Configuration**: Open `./mobile/app.json` and remove the line `"./plugins/usesCleartextTraffic"` from the `plugins` section to disable cleartext traffic.


## Build Instructions

### Initialization

1. Clone the repository:
```bash
git clone https://github.com/aelassas/movinin.git
```


2. Navigate to the mobile directory and install dependencies:
```bash
cd ./mobile
npm install
```



### Android Build

* **EAS Build (Cloud)**: To build the Android app using the EAS hosted service, run:
```bash
npm run build:android
```


* **Local Build**: Requires macOS or Linux. You must install Android Studio and openjdk-17, then set the `ANDROID_HOME` and `JAVA_HOME` environment variables. Run:
```bash
npm run build:android:local
```



If you encounter issues on macOS during a local build, verify that your environment variables are correctly defined in `./mobile/eas.json`.

### iOS Build

A **paid Apple Developer account** is required for both EAS and local iOS builds.

* **EAS Build (Cloud)**: To build the iOS app using the EAS hosted service, run:
```bash
npm run build:ios
```


* **Local Build**: Requires macOS with fastlane and CocoaPods installed. Run:
```bash
npm run build:ios:local
```



