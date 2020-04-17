
# Basic Install

## Install letsencrypt

    sudo add-apt-repository ppa:certbot/certbot
    sudo apt-get update
    sudo apt-get install letsencrypt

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


# Add ssl to nginx config

    vim /etc/nginx/sites-enabled/default

```


server {
    listen 443 ssl;

    server_name DOMAIN;

    client_max_body_size 5M;

    ssl_certificate /etc/letsencrypt/live/DOMAIN/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/DOMAIN/privkey.pem;

    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_prefer_server_ciphers on;
    ssl_dhparam /etc/ssl/certs/dhparam.pem;
    ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA:AES:CAMELLIA:DES-CBC3-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!MD5:!PSK:!aECDH:!EDH-DSS-DES-CBC3-SHA:!EDH-RSA-DES-CBC3-SHA:!KRB5-DES-CBC3-SHA';
    ssl_session_timeout 1d;
    ssl_session_cache shared:SSL:50m;
    ssl_stapling on;
    ssl_stapling_verify on;
    add_header Strict-Transport-Security max-age=15768000;

    location / {
        proxy_set_header X-Forward-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_redirect off;
        proxy_connect_timeout 30s;
        proxy_read_timeout 300s;

        if (!-f $request_filename) {
            proxy_pass http://127.0.0.1:8000;
            break;
        }
    }

    location /static {
        autoindex on;
        alias  /home/www/project/statics/;
        expires 30d;

        gzip on;
        gzip_min_length  1100;
        gzip_buffers  4 32k;
        gzip_types   
    text/plain
    text/css
    text/js
    text/xml
    text/javascript
    application/javascript
    application/x-javascript
    application/json
    application/xml
    application/rss+xml
    image/svg+xml;
        gzip_vary on;
    }
}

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


# Set Up Auto Renewal

    sudo crontab -e
    
and edit content for 

    30 2 * * 1 /usr/bin/letsencrypt renew >> /var/log/le-renew.log && /bin/systemctl reload nginx

# Testing ssl certificat

Go to this website and add your certificat url :

(https://www.ssllabs.com/ssltest/analyze.html)
