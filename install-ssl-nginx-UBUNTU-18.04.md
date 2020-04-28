## Install

> sudo add-apt-repository ppa:certbot/certbot

> sudo apt install python-certbot-nginx

## Update nginx config

Default config for project :

    vim /etc/nginx/sites-enabled/default

```

server {
  listen 80 default_server;

  # Necessary for Let's Encrypt Domain Name ownership validation
  location /.well-known/ {
      alias /home/www/cert/.well-known/;
  }
  location / {
    return 301 https://$host$request_uri;
  }
}

```

    sudo service nginx restart

# Config cert

    mkdir /home/www/cert
    sudo letsencrypt certonly -a webroot --webroot-path=/home/www/cert -d DOMAIN
    sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048

