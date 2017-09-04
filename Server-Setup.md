# Server Setup

Reference Link:
https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-14-04

## Create a user:

To create a new user, enter the below command in terminal:
```
adduser amt
```
### To provide sudo privilege:
```
gpasswd -a amt sudo
```

## Update your local package index and then install the packages by typing:
```
sudo apt-get update
sudo apt-get install python3-pip python3-dev nginx
sudo apt-get install libpq-dev
sudo apt-get install postgresql
sudo pip install virtualenv
```

## Now, we can make a parent directory for our Flask project. Move into the directory after you create it:
```
mkdir ~/<folder name>
cd ~/<folder name>
```

## Clone mt2414 repo to server:
```
git clone https://github.com/friendsofagape/mt2414.git
```

## Create virtual environment and acctivate it:
```
virtualenv -p /usr/bin/python3.5 venv3
source venv3/bin/activate
```

## Install application dependencies:
```
python setup.py develop
```
## Create Postgress db
```
sudo su postgres
psql
```
This will open the Postgres prompt. Give the following command to create a new database user.
```
postgres=# CREATE USER <username> WITH SUPERUSER PASSWORD '<password>'
```
## In New Terminal:
```
createdb <db name>
```
## Run the below command to create the all the tables required in the folder where '.sql' file exists.
```
psql -d mt2414 -f ./db.sql
```
## Set Environment variables:
The next step is to set the Environment Variables. Edit the ~/.bashrc file and add the following commands to set the environment variables. You don't need to add the comments on the next k

```
nano
export MT2414_SENDINBLUE_KEY="<send in blue key>"   <!-- Email server key required to send emails to user. For more info check https://www.sendinblue.com/ -->
export MT2414_HS256_SECRET="<jwt algorithm key>"    <!-- Jwt HS256 algorithm key required to use HS256 algorithm. For more info check https://jwt.io/ -->
export MT2414_POSTGRES_HOST="<host name>"           <!-- Enter the host name -->
export MT2414_POSTGRES_PORT="<port number>"         <!-- Enter the port number -->
export MT2414_POSTGRES_USER="<user name>"           <!-- Enter the username of the Postgress user -->
export MT2414_POSTGRES_PASSWORD="<password>"        <!-- Enter the password of the Postgress user -->
export MT2414_POSTGRES_DATABASE="<db name>"         <!-- Enter the db name -->
```

## Create new folder "mt2414conf" inside cloned folder to store config files for gunicorn and nginx:

### Create gunicorn.service file

[Unit]
Description=gunicorn daemon
After=network.target

[Service]
User=mt2414
Group=www-data
WorkingDirectory=/home/<user name>/mt2414/mt2414
Environment="MT2414_SENDINBLUE_KEY=<send in blue key>"
Environment="MT2414_HS256_SECRET=<jwt algorithm key>"
Environment="MT2414_POSTGRES_USER=<port number>"
Environment="MT2414_POSTGRES_PASSWORD=<password>"
Environment="MT2414_POSTGRES_DATABASE=<db name>"
ExecStart=/home/<user name>/mt2414/venv/bin/gunicorn --workers 3 --bind unix:/home/<user name>/mt2414/mt2414.sock mt2414.main:app

[Install]
WantedBy=multi-user.target

### Create nginx.conf file:

server {
    listen 443;
    server_name ip address;

       location ~ /.well-known {
                allow all;
        }


       ssl_certificate /etc/letsencrypt/live/mt2414.in/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/mt2414.in/privkey.pem;

       ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
        ssl_prefer_server_ciphers on;
        ssl_dhparam /etc/ssl/certs/dhparam.pem;
        ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-D$
        ssl_session_timeout 1d;
        ssl_session_cache shared:SSL:50m;
        ssl_stapling on;
        ssl_stapling_verify on;
        add_header Strict-Transport-Security max-age=15768000;


   location = /favicon.ico { access_log off; log_not_found off; }

   location / {
        include proxy_params;
        proxy_pass http://unix:/home/<user name>/mt2414/mt2414.sock;
    }
}

## Link gunicorn.service and nginx.conf:

ln -s /home/<user name>/mt2414/mt2414conf/gunicorn.service /etc/systemd/system/gunicorn.service
ln -s /home/<user name>/mt2414/mt2414conf/nginx.conf /etc/nginx/sites-available/api.stagingmt.bridgeconn.com

## Run gunicorn as a background process:
gunicorn mt2414.main:app --bind 192.168.2.236:8000&