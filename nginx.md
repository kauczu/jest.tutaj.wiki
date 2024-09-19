In order to use it without the port number and to have encrypted communications (mandatory to make it work correctly), we going to install [nginx](https://www.nginx.com/) and [certbot](https://certbot.eff.org/)
Bash

# Install Nginx
    $ sudo apt-get install -y nginx

# Install Certbot (SSL certificates)
    $ sudo apt install -y snapd
    $ sudo snap install core; sudo snap refresh core
    $ sudo snap install --classic certbot
    $ sudo ln -s /snap/bin/certbot /usr/bin/certbot

# Configure Nginx
    $ sudo vim /etc/nginx/sites-enabled/default

Add the following:
Bash

    # HTTP — redirect all traffic to HTTPS
    server {
        listen 80;
        listen [::]:80;
        server_name your.domain.name;
    
        return 301 https://$host$request_uri;
    }

Bash

    # Test Nginx configuration
    $ sudo nginx -t
    
    # Enable HTTPS with Certbot (follow the instruction)
    $ sudo certbot certonly --nginx

    # Add Let's Encrypt configuration to Nginx
    $ sudo vim /etc/nginx/sites-enabled/default

Add the following:
Bash

    # MiroTalk P2P - HTTPS — proxy all requests to the Node app
    server {
        # Enable HTTP/2
        listen 443 ssl http2;
        listen [::]:443 ssl http2;
        server_name your.domain.name;
    
        # Use the Let’s Encrypt certificates
        ssl_certificate /etc/letsencrypt/live/your.domain.name/fullchain.pem;
        ssl_certificate_key /etc/letsencrypt/live/your.domain.name/privkey.pem;
    
        location / {
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $host;
            proxy_pass http://localhost:3000/;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
        }
    }

Bash

    # Test Nginx configuration again
    $ sudo nginx -t

    # Restart nginx
    $ service nginx restart
    $ service nginx status

    # Set up auto-renewal for SSL certificates
    $ sudo certbot renew --dry-run

    # Show certificates
    $ sudo certbot certificates