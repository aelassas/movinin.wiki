## Windows, Linux and macOS

* Download and install [MongoDB Command Line Database Tools](https://www.mongodb.com/try/download/database-tools).
* On Windows, add MongoDB Command Line Database Tools folder to `Path` environment variable.
* Download [movinin-db.zip](https://github.com/aelassas/movinin/releases/latest) down to your machine, unzip it and go to the unzipped folder from a terminal.
* Restore Movin' In demo db by using the following command:
```
mongorestore --verbose --drop --gzip --host=127.0.0.1 --port=27017 --username=admin --password=$PASSWORD --authenticationDatabase=admin --nsInclude="movinin.*" --archive=movinin.gz
```

Replace **$PASSWORD** with your MongoDB password.

If you are using MongoDB Atlas, put your MongoDB Atlas URI in `--uri=` command line argument:
```
mongorestore --verbose --drop --gzip --uri=mongodb://admin:$PASSWORD@127.0.0.1:27017/movinin?authSource=admin&appName=movinin --nsInclude="movinin.*" --nsFrom="movinin.*" --nsTo="movinin.*" --archive=movinin.gz
```

Copy the content of `cdn` folder on your web server so that the files will be accessible through http://localhost/cdn/movinin/

`cdn` folder contains the following folders:

* `users`: This folder contains users’ avatars and suppliers’ images.
* `properties`: This folder contains properties’ images.
* `temp`: This folder contains temporary files.

If you want to run Movin' In from the source code or install it on Windows or Linux without using Docker, proceed as follow:

* On Windows, install IIS and copy the content of `cdn` folder in `C:\inetpub\wwwroot\cdn\movinin`. Finally, add full access permissions to the user who is running Movin' In API on `C:\inetpub\wwwroot\cdn\movinin`.

* On Linux, install NGINX and copy content of `cdn` folder in `/var/www/cdn/movinin`. Then, update `/etc/nginx/sites-enabled/default` as follows:
```
server {
    listen 80 default_server;
    server_name _;
    
    ...

    location /cdn {
      alias /var/www/cdn;
    }
}
```

Finally, add full access permissions to the user who is running Movin' In API on `/var/www/cdn/movinin`.

Backend credentials:
* **Username:** admin@movinin.io<br>
* **Password:** M00vinin<br>

Frontend and mobile app credentials:
* **Username:** jdoe@movinin.io<br>
* **Password:** M00vinin<br>

## Docker

To restore Movin' In demo database in Docker container, proceed as follow:

1. Make sure that the ports 80, 3001, 4002 and 27017 are not used by any application.
2. Download and install <a href="https://www.mongodb.com/try/download/database-tools">MongoDB Command Line Database Tools</a> on your local machine.
3. Add MongoDB Command Line Database Tools folder to <code>Path</code> environment variable in your local machine.
4. Download <a href="https://github.com/aelassas/movinin/releases/latest">movinin-db.zip</a> down to your local machine and unzip it.
5. Run the compose:<pre lang="Shell">docker compose up</pre>
6. Go to <i>movinin-db</i> folder and restore the demo database with the following command: <pre lang="Shell">mongorestore --verbose --drop --gzip --host=127.0.0.1 --port=27017 --username=admin --password=$PASSWORD --authenticationDatabase=admin --nsInclude="movinin.*" --archive=movinin.gz</pre>
Replace <code>$PASSWORD</code> with your MongoDB password set in your docker-compose.yml
7. Get API Docker container name with the following command:<pre lang="Shell">docker container ls</pre>
The name should be something like this: <code>src-mi-api-1</code>
8. Go to <i>movinin-db/cdn</i> folder and copy the content of the folder in API container with the following commands: <pre lang="Shell">docker cp ./cdn/users src-mi-api-1:/var/www/cdn/movinin
docker cp ./cdn/properties src-api-1:/var/www/cdn/movinin</pre>
Replace <code>src-api-1</code> with your API container name.
9. Go to the backend http://localhost:3001 and login with the following credentials:<br>
<b>Username</b>: admin@movinin.io<br>
<b>Password</b>: M00vinin
10. Go to the frontend http://localhost and login with the following credentials:<br>
<b>Username</b>: jdoe@movinin.io<br>
<b>Password</b>: M00vinin
