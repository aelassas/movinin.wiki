# Table of Contents
1. [Introduction](#introduction)
2. [Prerequisites](#prerequisites)
3. [Installation Instructions](#installation-instructions)
   1. [API](#api)
   2. [Frontend](#frontend)
   3. [Backend](#backend)
4. [Apply Updates](#apply-updates)
   1. [Update API](#update-api)
   2. [Update Frontend and Backend](#update-frontend-and-backend)

## Introduction
In this walkthrough, we are going to install Movin' In on a VPS running under Ubuntu 22.04 with at least 1GB of RAM and one CPU.

We will to use Apache as a web server and MongoDB Atlas free tier as database server. The free tier provides 512MB of storage which is largely enough for testing purposes. On production, you should use your own MongoDB server or choose another plan.

Before we begin, make sure you have at least 1GB of SWAP memory on your VPS. You can add it with this [script](https://github.com/aelassas/movinin/blob/main/__scripts/swap.sh). If you add SWAP memory, you can use your own MongoDB server by installing [MongoDB Community Edition](https://www.mongodb.com/docs/manual/tutorial/install-mongodb-on-ubuntu/) on your VPS and skip MongoDB Atlas prerequisite.

## Prerequisites
1. Install [git](https://github.com/git-guides/install-git):
    ```shell
    sudo apt update
    sudo apt install git
    ```
2. Install [Node.js](https://github.com/nodesource/distributions/blob/master/README.md#debinstall):
    ```shell
    curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash - &&\
    sudo apt install -y nodejs
    ```
    Update `npm` to its latest version:
    ```shell
    sudo npm i -g npm
    ```
3. Install Apache server:
    ```shell
    sudo apt update
    sudo apt install apache2
    ```
    After letting the command run and all required packages are installed, test it out by typing in the IP address of the VPS on a web browser.
4. Create and configure MongoDB Atlas account:
  1. Create a an account or login to [MongoDB Atlas](https://account.mongodb.com/account/login)
  2. Fill out the forms and click on **Finish**
  3. Choose **M0 Free**
  4. You can change the name of the cluster or leave **Cluster0**
  5. Choose the **Provider** (AWS, Google Cloud or Azure)
  6. Choose the **Region**
  7. Click on **Create Deployment**
  8. Set **admin** as database username and save the generated password somewhere safe. You will need it later. Then, click on **Create Database User**.
  9. Click on **Choose a Connection Method** and select Node.js as **Driver**. Copy the connection string somewhere safe. We will need it later. The connection string looks like this: 
      ```
      mongodb+srv://admin:PASSWORD@cluster0.xxxxxxx.mongodb.net/?retryWrites=true&w=majority&appName=Cluster0
      ```
  10. Click on **Review setup steps** then on **Done**.
  11. On the left panel under **Security**, click on **Network Access**. Then, click on **ADD IP ADDRESS**. Then in **Access List Entry**, enter the IP address of the VPS to allow the VPS accessing MongoDB Atlas server. Finally, click on **Confirm**.

## Installation Instructions

### API
1. Clone movinin repo:
    ```shell
    cd /opt
    sudo git clone https://github.com/aelassas/movinin.git
    ```

2. Add permissions:
    ```shell
    sudo chown -R $USER:$USER /opt/movinin
    ```

3. Create movinin service:
    ```shell
    sudo cp /opt/movinin/__services/movinin.service /etc/systemd/system
    sudo systemctl enable movinin.service
    ```

4. Create `/opt/movinin/api/.env` file with the following content:
    ```
    NODE_ENV=production
    MI_PORT=4004
    MI_HTTPS=false
    MI_PRIVATE_KEY=/etc/ssl/movinin.key
    MI_CERTIFICATE=/etc/ssl/movinin.pem
    MI_DB_URI=mongodb+srv://admin:PASSWORD@cluster0.xxxxxxx.mongodb.net/movinin?retryWrites=true&w=majority&appName=Cluster0
    MI_DB_SSL=false
    MI_DB_SSL_CERT=/etc/ssl/movinin.pem
    MI_DB_SSL_CA=/etc/ssl/movinin.pem
    MI_DB_DEBUG=true
    MI_DEFAULT_LANGUAGE=en
    MI_COOKIE_SECRET=COOKIE_SECRET
    MI_AUTH_COOKIE_DOMAIN=localhost
    MI_JWT_SECRET=JWT_SECRET
    MI_JWT_EXPIRE_AT=86400
    MI_TOKEN_EXPIRE_AT=86400
    MI_SMTP_HOST=smtp.sendgrid.net
    MI_SMTP_PORT=587
    MI_SMTP_USER=apikey
    MI_SMTP_PASS=PASS
    MI_SMTP_FROM=no-reply@movinin.io
    MI_CDN_USERS=/var/www/cdn/movinin/users
    MI_CDN_TEMP_USERS=/var/www/cdn/movinin/temp/users
    MI_CDN_PROPERTIES=/var/www/cdn/movinin/properties
    MI_CDN_TEMP_PROPERTIES=/var/www/cdn/movinin/temp/properties
    MI_CDN_LOCATIONS=/var/www/cdn/movinin/locations
    MI_CDN_TEMP_LOCATIONS=/var/www/cdn/movinin/temp/locations
    MI_BACKEND_HOST=http://localhost:3003/
    MI_FRONTEND_HOST=http://localhost/
    MI_EXPO_ACCESS_TOKEN=EXPO_ACCESS_TOKEN
    MI_MINIMUM_AGE=21
    MI_STRIPE_SECRET_KEY=STRIPE_SECRET_KEY
    MI_PAYPAL_SANDBOX=true
    MI_PAYPAL_CLIENT_ID=PAYPAL_CLIENT_ID
    MI_PAYPAL_CLIENT_SECRET=PAYPAL_CLIENT_SECRET
    MI_ADMIN_EMAIL=admin@movinin.io
    MI_RECAPTCHA_SECRET=RECAPTCHA_SECRET
    MI_WEBSITE_NAME="Movin' In"
    MI_TIMEZONE=UTC # TZ identifier https://en.wikipedia.org/wiki/List_of_tz_database_time_zones
    MI_IPINFO_API_KEY=IPINFO_API_KEY # required for more than 1000 requests/day
    MI_IPINFO_DEFAULT_COUNTRY=US # ISO 3166-1 alpha-2 (two-letter country code)
    ```

    Set the following options:
    ```
    MI_DB_URI=mongodb+srv://admin:PASSWORD@cluster0.xxxxxxx.mongodb.net/movinin?retryWrites=true&w=majority&appName=Cluster0
    MI_COOKIE_SECRET=COOKIE_SECRET
    MI_AUTH_COOKIE_DOMAIN=localhost
    MI_JWT_SECRET=JWT_SECRET
    MI_SMTP_HOST=smtp.sendgrid.net
    MI_SMTP_PORT=587
    MI_SMTP_USER=apikey
    MI_SMTP_PASS=PASSWORD
    MI_SMTP_FROM=no-reply@movinin.io
    MI_BACKEND_HOST=http://localhost:3003/
    MI_FRONTEND_HOST=http://localhost/
    MI_TIMEZONE=UTC
    ```

    Put you MongoDB Atlas URI in `MI_DB_URI` and don't forget `mongodb.net/movinin`. Replace `JWT_SECRET` with a secret token of your choice. 
    `COOKIE_SECRET` and `JWT_SECRET` should at least be 32 characters long, but the longer the better. You can use an online password generator and set 
    the password length to 32 or longer.

    Finally, set the SMTP options. SMTP options are necessary for sign up. You can use [sendgrid](https://sendgrid.com/) or any other transactional email 
    provider. 

    If you choose sendgrid, create an account on [sendgrid.com](https://sendgrid.com/), login and go to the dashboard. On the left panel, click on 
    **Email API**, then on **Integration Guide**. Then, choose **SMTP Relay** and follow the steps. You will be prompted to create an API Key. Once you 
    create the API Key and verify the smtp relay, copy the API key in `MI_SMTP_PASS` in *./api/.env*. Sendgrid's free plan allows to send up to 100 
    emails/day. If you need to send more than 100 emails/day, switch to a paid plan or choose another transactional email provider.

    `MI_TIMEZONE` is used for cenverting dates from UTC to local time in emails. Must be a valid [TZ idenfidier](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones). Default is UTC.

    The following settings are very important and if they are not set properly, authentication won't work:
    ```
    MI_AUTH_COOKIE_DOMAIN=localhost
    MI_BACKEND_HOST=http://localhost:3001/
    MI_FRONTEND_HOST=http://localhost/
    ```

    Replace `localhost` with an IP or FQDN. That is if you access the backend from http://\<FQDN\>:3001/. `MI_BACKEND_HOST` should be http://\<FQDN\>:3001/. The same goes for `MI_FRONTEND_HOST`. And `MI_AUTH_COOKIE_DOMAIN` should be FQDN.

    If you want to enable push notifications in the mobile app, follow these [instructions](https://github.com/aelassas/movinin/wiki/Build-Mobile-App#configuration) and set the following option:
    ```
    MI_EXPO_ACCESS_TOKEN=EXPO_ACCESS_TOKEN
    ```

    If you want to enable stripe payment gateway, sign up for a [stripe](https://stripe.com/) account, fill the forms and save the publishable key and 
    the secret key from stripe dashboard. Then, set the secret key in the following option in *api/.env*:
    ```
    MI_STRIPE_SECRET_KEY=STRIPE_SECRET_KEY
    ```

    Don't expose stripe secret key on a website or embed it in a mobile application. It must be secret and stored securely in the server-side.

    In stripe, all accounts have a total of four API keys by default-two for test mode and two for live mode:

    * **Test mode secret key**: Use this key to authenticate requests on your server when in test mode. By default, you can use this key to perform any 
    API request without restriction.
    * **Test mode publishable key**: Use this key for testing purposes in your web or mobile app’s client-side code.
    * **Live mode secret key**: Use this key to authenticate requests on your server when in live mode. By default, you can use this key to perform any 
    API request without restriction.
    * **Live mode publishable key**: Use this key, when you’re ready to launch your app, in your web or mobile app’s client-side code.

    Use only your test API keys for testing. This ensures that you don't accidentally modify your live customers or charges.

    If you want to use PayPal payment gateway instead of Stripe, you need to set:
    ```
    MI_PAYPAL_CLIENT_ID=PAYPAL_CLIENT_ID
    MI_PAYPAL_CLIENT_SECRET=PAYPAL_CLIENT_SECRET
    ```

    If you want to test PayPal in sandbox mode, leave:
    ```
    MI_PAYPAL_SANDBOX=true
    ```

    If you want to test PayPal in [production mode](https://developer.paypal.com/api/rest/production/), set:
    ```
    MI_PAYPAL_SANDBOX=false
    ```

    If you want to enable HTTPS, you have to set the following options:
    ```
    MI_HTTPS=true
    MI_PRIVATE_KEY=/etc/ssl/movinin.io.key
    MI_CERTIFICATE=/etc/ssl/movinin.io.crt
    ```

5. Create `cdn` folder:
    ```shell
    sudo mkdir -p /var/www/cdn/movinin
    sudo chown -R $USER:$USER /var/www/cdn/movinin
    ```

6. Start movinin service:
    ```shell
    cd /opt/movinin/api
    npm install
    sudo systemctl start movinin.service
    ```

    Make sure that movinin service is running with the following command:
    ```
    sudo systemctl status movinin.service
    ```

    Make sure that the database connection is established by checking the logs with the following command:
    ```shell
    tail -f /var/log/movinin.log
    ```

    Or this one:
    ```shell
    sudo journalctl -xfu movinin.service
    ```

    Or by opening this file:
    ```shell
    tail -f /opt/movinin/api/logs/all.log
    ```

    Error logs are written in:
    ```shell
    tail -f /opt/movinin/api/logs/error.log
    ```

7. If you want to use the demo database, follow this step otherwise you can skip it.
    1. On your desktop PC, Download and install [MongoDB Command Line Database Tools](https://www.mongodb.com/try/download/database-tools).
    2. On Windows, add MongoDB Command Line Database Tools folder to `Path` environment variable.
    3. Download [movinin-db.zip](https://github.com/aelassas/movinin/releases/latest) down to your machine, unzip it and go to the unzipped folder from a terminal.
    4. Restore movinin demo db by using the following command:
    ```shell
    mongorestore --verbose --drop --gzip --uri="$URI" --nsInclude="movinin.*" --nsFrom="movinin.*" --nsTo="movinin.*" --archive=movinin.gz
    ```
    Replace `$URI` with your MongoDB Atlas URI.
    5. Copy the content of `cdn` folder in `/var/www/cdn/movinin/` on your VPS. You can use FileZilla and connect to your VPS through SFTP. `cdn` folder 
    contains the following folders:
      * `users`: This folder contains users’ avatars and suppliers’ images.
      * `properties`: This folder contains properties’ images.
      * `temp`: This folder contains temporay files.
        
      Make sure permissions are set for these folders, otherwise run the following command:
      ```shell
      sudo chown -R $USER:$USER /var/www/cdn/movinin/
      ```
### Frontend
Now, we are going to build the frontend on a desktop PC and install it on Apache server in the VPS:
  1. On your desktop PC, download the [latest version](https://github.com/aelassas/movinin) of the source code down to your machine.
  2. download and install the latest LTS version of [Node.js](https://nodejs.org/en).
  3. Open the source code with [Visual Studio Code](https://code.visualstudio.com/).
  4. Create `frontend/.env` file with the following content:
     ```
     VITE_NODE_ENV=production
     VITE_MI_API_HOST=http://localhost:4004
     VITE_MI_DEFAULT_LANGUAGE=en
     VITE_MI_PAGE_SIZE=30
     VITE_MI_PROPERTIES_PAGE_SIZE=15
     VITE_MI_BOOKINGS_PAGE_SIZE=20
     VITE_MI_BOOKINGS_MOBILE_PAGE_SIZE=10
     VITE_MI_CDN_USERS=http://localhost/cdn/movinin/users
     VITE_MI_CDN_PROPERTIES=http://localhost/cdn/movinin/properties
     VITE_MI_CDN_LOCATIONS=http://localhost/cdn/movinin/locations
     VITE_MI_AGENCY_IMAGE_WIDTH=60
     VITE_MI_AGENCY_IMAGE_HEIGHT=30
     VITE_MI_PROPERTY_IMAGE_WIDTH=300
     VITE_MI_PROPERTY_IMAGE_HEIGHT=200
     VITE_MI_MINIMUM_AGE=21
     VITE_MI_PAGINATION_MODE=classic # classic or infinite_scroll
     VITE_MI_PAYMENT_GATEWAY=Stripe # Stripe or PayPal
     VITE_MI_STRIPE_PUBLISHABLE_KEY=STRIPE_PUBLISHABLE_KEY
     VITE_MI_PAYPAL_CLIENT_ID=PAYPAL_CLIENT_ID
     VITE_MI_BASE_CURRENCY=USD
     VITE_MI_SET_LANGUAGE_FROM_IP=false
     VITE_MI_GOOGLE_ANALYTICS_ENABLED=false
     VITE_MI_GOOGLE_ANALYTICS_ID=G-XXXXXXXXXXX
     VITE_MI_FB_APP_ID=XXXXXXXXXX
     VITE_MI_APPLE_ID=XXXXXXXXXX
     VITE_MI_GG_APP_ID=XXXXXXXXXX
     VITE_MI_MIN_LOCATIONS=4
     VITE_MI_CONTACT_EMAIL=info@movinin.io
     VITE_MI_WEBSITE_NAME="Movin' In"
     VITE_MI_HIDE_AGENCIES=false
     VITE_MI_MAP_LATITUDE=36.966428 # Default map latitude
     VITE_MI_MAP_LONGITUDE=-95.844032 # Default map longitude
     VITE_MI_MAP_ZOOM=5 # Default map zoom
     ```
     Set the following options:
     ```
     VITE_MI_API_HOST=http://localhost:4004
     VITE_MI_CDN_USERS=http://localhost/cdn/movinin/users
     VITE_MI_CDN_PROPERTIES=http://localhost/cdn/movinin/properties
     VITE_MI_CDN_LOCATIONS=http://localhost/cdn/movinin/locations
     VITE_MI_STRIPE_PUBLISHABLE_KEY=STRIPE_PUBLISHABLE_KEY
     VITE_MI_BASE_CURRENCY=USD
     VITE_MI_SET_LANGUAGE_FROM_IP=false
     VITE_MI_GOOGLE_ANALYTICS_ENABLED=false
     VITE_MI_GOOGLE_ANALYTICS_ID=G-XXXXXXXXXXX
     VITE_MI_FB_APP_ID=XXXXXXXXXX
     VITE_MI_APPLE_ID=XXXXXXXXXX
     VITE_MI_GG_APP_ID=XXXXXXXXXX
     VITE_MI_CONTACT_EMAIL=info@movinin.io
     ```

     Replace `localhost` with the VPS IP or FQDN.

     For Google Auth, you need to create OAuth 2.0 client ID and add your domains [here](https://console.cloud.google.com/apis/credentials) and set `VITE_MI_GG_APP_ID`. Do the samething for `VITE_MI_APPLE_ID` [here](https://developer.apple.com/account/resources/) and `VITE_MI_FB_APP_ID` [here](https://developers.facebook.com/apps/).

     If you want to enable stripe payment gateway, set stripe publishable key in `VITE_MI_STRIPE_PUBLISHABLE_KEY`. You can retrieve it from stripe 
     dashboard.

     `VITE_MI_BASE_CURRENCY` is the three-letter ISO 4217 alphabetic currency code, e.g. "USD" or "EUR". Required for Stripe payments. Must be a supported currency: https://docs.stripe.com/currencies

     `VITE_MI_PAGINATION_MODE`: You can choose between `classic` or `infinite_scroll`. This option defaults to `classic`. If you choose `classic`, 
     you will get a classic pagination with next and previous buttons on desktop and infinite scroll on mobile. If you choose `infinite_scroll`, you will 
     get infinite scroll on desktop and mobile.

     If you want to use PayPal payment gateway instead of Stripe, you need to set this:
     ```
     VITE_MI_PAYMENT_GATEWAY=PayPal # Stripe or PayPal
     VITE_MI_PAYPAL_CLIENT_ID=PAYPAL_CLIENT_ID
     ```
     You can find PayPal client id in [PayPal Developer Dashboard](https://developer.paypal.com/dashboard).

  5. Go to `frontend` folder from a terminal and build the frontend with the following command:
     ```shell
     npm install --force
     npm run build
     ```
  6. Copy the folder `frontend/build` in `/opt/movinin/frontend/` on your VPS. You can use FileZilla and connect to your VPS through SFTP.
  7. Copy the content of `/opt/movinin/frontend/build/` in `/var/www/movinin/frontend/`:
     ```shell
     sudo mkdir -p /var/www/movinin/frontend/
     sudo cp -rf /opt/movinin/frontend/build/* /var/www/movinin/frontend/
     ```
  8. Set up the frontend VirtualHost on Apache:
     1. We start this step by going into the configuration files directory:
        ```shell
        cd /etc/apache2/sites-available/
        ```
     2. Since Apache came with a default VirtualHost file, let’s use that as a base.
        ```shell
        sudo cp 000-default.conf movinin-frontend.conf
        sudo cp 000-default.conf 000-default.conf.original
        sudo a2dissite 000-default.conf
        ```
     3. Now edit the configuration file:
        ```shell
        sudo nano movinin-frontend.conf
        ```
        The file should have the following content:
        ```
        <VirtualHost *:80>
         # The ServerName directive sets the request scheme, hostname and port that
      	 # the server uses to identify itself. This is used when creating
      	 # redirection URLs. In the context of virtual hosts, the ServerName
      	 # specifies what hostname must appear in the request's Host: header to
      	 # match this virtual host. For the default virtual host (this file) this
      	 # value is not decisive as it is used as a last resort host regardless.
      	 # However, you must set it for any further virtual host explicitly.
      	 #ServerName www.example.com
      
      	 ServerAdmin webmaster@localhost
      	 DocumentRoot /var/www/movinin/frontend
      
         Alias /cdn /var/www/cdn
      
         <Directory "/var/www/cdn">    
           allow from all
           order allow,deny
           AllowOverride All
         </Directory>
      
         <Directory "/var/www/movinin/frontend">
           RewriteEngine On
           # Don't rewrite files or directories
           RewriteCond %{REQUEST_FILENAME} -f [OR]
           RewriteCond %{REQUEST_FILENAME} -d
           RewriteRule ^ - [L]
           # Rewrite everything else to index.html to allow html5 state links
           RewriteRule ^ index.html [L]
         </Directory>
      
      	 # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
      	 # error, crit, alert, emerg.
      	 # It is also possible to configure the loglevel for particular
      	 # modules, e.g.
      	 #LogLevel info ssl:warn
      
      	 ErrorLog ${APACHE_LOG_DIR}/error.log
      	 CustomLog ${APACHE_LOG_DIR}/access.log combined
      
      	 # For most configuration files from conf-available/, which are
      	 # enabled or disabled at a global level, it is possible to
      	 # include a line for only one particular virtual host. For example the
      	 # following line enables the CGI configuration for this host only
      	 # after it has been globally disabled with "a2disconf".
      	 #Include conf-available/serve-cgi-bin.conf
        </VirtualHost>
      
        # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
        ```
        If you want to enable HTTPS, add the following configuration at the end before ``</VirtualHost>``:
        ```
        SSLEngine on
        SSLCertificateFile /path/to/ssl.cert
        SSLCertificateKeyFile /path/to/ssl.key
        SSLCACertificateFile /path/to/ssl.ca
        SSLProtocol all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
        ```
     5. Activate Apache `RewriteEngine`:
        ```shell
        sudo a2enmod rewrite
        sudo systemctl restart apache2
        ```
     6. Activate frontend VirtualHost file:
        ```shell
        sudo a2ensite movinin-frontend.conf
        ```
     7. Check that you have the following configuration in `/etc/apache2/apache2.conf`:
        ```
        <Directory /var/www/>
         Options Indexes FollowSymLinks
         AllowOverride None
         Require all granted
        </Directory>
        ```
     8. Load the frontend:
        ```shell
        sudo systemctl restart apache2
        sudo systemctl status apache2
        ```
     9. The frontend is accessible on: http://\<VPS-IP\>

### Backend
Now, we are going to build the backend on a desktop PC and install it on Apache server in the VPS:

  1. On your desktop PC, download the [latest version](https://github.com/aelassas/movinin) of the source code down to your machine.
  2. download and install the latest LTS version of [Node.js](https://nodejs.org/en).
  3. Open the source code with [Visual Studio Code](https://code.visualstudio.com/).
  4. Create `backend/.env` file with the following content:
     ```
     VITE_NODE_ENV=production
     VITE_MI_API_HOST=http://localhost:4004
     VITE_MI_DEFAULT_LANGUAGE=en
     VITE_MI_PAGE_SIZE=30
     VITE_MI_PROPERTIES_PAGE_SIZE=15
     VITE_MI_BOOKINGS_PAGE_SIZE=20
     VITE_MI_BOOKINGS_MOBILE_PAGE_SIZE=10
     VITE_MI_CDN_USERS=http://localhost/cdn/movinin/users
     VITE_MI_CDN_TEMP_USERS=http://localhost/cdn/movinin/temp/users
     VITE_MI_CDN_PROPERTIES=http://localhost/cdn/movinin/properties
     VITE_MI_CDN_TEMP_PROPERTIES=http://localhost/cdn/movinin/temp/properties
     VITE_MI_CDN_LOCATIONS=http://localhost/cdn/movinin/locations
     VITE_MI_CDN_TEMP_LOCATIONS=http://localhost/cdn/movinin/temp/locations
     VITE_MI_AGENCY_IMAGE_WIDTH=60
     VITE_MI_AGENCY_IMAGE_HEIGHT=30
     VITE_MI_PROPERTY_IMAGE_WIDTH=300
     VITE_MI_PROPERTY_IMAGE_HEIGHT=200
     VITE_MI_MINIMUM_AGE=21
     VITE_MI_PAGINATION_MODE=classic    
     VITE_MI_CURRENCY=\$
     VITE_MI_WEBSITE_NAME="Movin' In"
     ```
     Set the following options:
     ```
     VITE_MI_API_HOST=http://localhost:4004
     VITE_MI_CDN_USERS=http://localhost/cdn/movinin/users
     VITE_MI_CDN_TEMP_USERS=http://localhost/cdn/movinin/temp/users
     VITE_MI_CDN_PROPERTIES=http://localhost/cdn/movinin/properties
     VITE_MI_CDN_TEMP_PROPERTIES=http://localhost/cdn/movinin/temp/properties
     VITE_MI_CDN_LOCATIONS=http://localhost/cdn/movinin/locations
     VITE_MI_CDN_TEMP_LOCATIONS=http://localhost/cdn/movinin/temp/locations
     ```

     Replace `localhost` with the VPS IP or FQDN.

     `VITE_MI_PAGINATION_MODE`: You can choose between `classic` or `infinite_scroll`. This option defaults to `classic`. If you choose `classic`, 
     you will get a classic pagination with next and previous buttons on desktop and infinite scroll on mobile. If you choose `infinite_scroll`, you will 
     get infinite scroll on desktop and mobile.
  5. Go to `backend` folder from a terminal and build the backend with the following command:
     ```shell
     npm install --force
     npm run build
     ```
  6. Copy the folder `backend/build` in `/opt/movinin/backend/` on your VPS. You can use FileZilla and connect to your VPS through SFTP.
  7. Copy the content of `/opt/movinin/backend/build/` in `/var/www/movinin/backend/`:
     ```shell
     sudo mkdir -p /var/www/movinin/backend/
     sudo cp -rf /opt/movinin/backend/build/* /var/www/movinin/backend/
     ```
  8. Set up the backend VirtualHost on Apache:
     1. We start this step by going into the configuration files directory:
        ```shell
        cd /etc/apache2/sites-available/
        ```
     2. Let’s use the frontend configuration file as a base.
        ```shell
        sudo cp movinin-frontend.conf movinin-backend.conf
        ```
     3. Now edit the configuration file:
        ```shell
        sudo nano movinin-backend.conf
        ```
        The file should have the following content:
        ```
        Listen 3003
        <VirtualHost *:3003>
         # The ServerName directive sets the request scheme, hostname and port that
         # the server uses to identify itself. This is used when creating
         # redirection URLs. In the context of virtual hosts, the ServerName
         # specifies what hostname must appear in the request's Host: header to
         # match this virtual host. For the default virtual host (this file) this
         # value is not decisive as it is used as a last resort host regardless.
         # However, you must set it for any further virtual host explicitly.
         #ServerName www.example.com
       
         ServerAdmin webmaster@localhost
         DocumentRoot /var/www/movinin/backend
       
          <Directory "/var/www/movinin/backend">
           RewriteEngine On
           # Don't rewrite files or directories
           RewriteCond %{REQUEST_FILENAME} -f [OR]
           RewriteCond %{REQUEST_FILENAME} -d
           RewriteRule ^ - [L]
           # Rewrite everything else to index.html to allow html5 state links
           RewriteRule ^ index.html [L]
          </Directory>
         
         # Available loglevels: trace8, ..., trace1, debug, info, notice, warn,
         # error, crit, alert, emerg.
         # It is also possible to configure the loglevel for particular
         # modules, e.g.
         #LogLevel info ssl:warn
       
         ErrorLog ${APACHE_LOG_DIR}/error.log
         CustomLog ${APACHE_LOG_DIR}/access.log combined
       
         # For most configuration files from conf-available/, which are
         # enabled or disabled at a global level, it is possible to
         # include a line for only one particular virtual host. For example the
         # following line enables the CGI configuration for this host only
         # after it has been globally disabled with "a2disconf".
         #Include conf-available/serve-cgi-bin.conf
        </VirtualHost>
       
        # vim: syntax=apache ts=4 sw=4 sts=4 sr noet
        ```
        If you want to enable HTTPS, add the following configuration at the end before ``</VirtualHost>``:
        ```
        SSLEngine on
        SSLCertificateFile /path/to/ssl.cert
        SSLCertificateKeyFile /path/to/ssl.key
        SSLCACertificateFile /path/to/ssl.ca
        SSLProtocol all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
        ```
     4. Activate backend VirtualHost file:
        ```shell
        sudo a2ensite movinin-backend.conf
        ```
     5. Load the backend:
        ```shell
        sudo systemctl reload apache2
        sudo systemctl status apache2
        ```
     6. The backend is accessible on: http://\<VPS-IP\>:3003

If you decided to not use the demo database, you need to create an admin user by navigation to  http://\<VPS-IP\>:3003/sign-up and filling the form. Once the admin user is created, you need to secure the backend by commenting the following line in backend/src/App.tsx:
```
<Route exact path='/sign-up' element={<Signup />} />
```
Then you need to build the backend and run the installation process again.


### Apply Updates

#### Update API
If you want to update the API to the latest version, run the following commands:
```shell
cd /opt/movinin/api
git pull
npm install
sudo systemctl restart movinin.service
sudo systemctl status movinin.service
tail -f /opt/movinin/api/logs/all.log
```
#### Update Frontend and Backend
If you want to update the frontend and the backend to the latest version, fetch the latest version of the source code from GitHub then run the installation steps of the frontend and the backend again.