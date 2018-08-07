Installing SSL Certificate on GraphSpace (Apache, Let's Encrypt, Ubuntu 16.0.4) 
GraphSpace is using Apache Web Server on Ubuntu 16.0.4. We install SSL certificate from [Let's Encrypt](https://letsencrypt.org/) Certificate Authority (CA).

1. Obain the latest release source of certbot:
```
git clone https://github.com/certbot/certbot
cd certbot
git checkout v0.22.0
```

2. Install operating system dependencies and environment in ./certbot/venv/:
```
sudo ./certbot-auto --os-packages-only
./tools/venv.sh
```

3. Activate the environment: `source ./certbot/venv/bin/activate`

4. Obtain the SSL certificate. It is valid for all domain and subdomains that are currently configured in your Apache setup as either virtual hosts or aliases. `sudo env "PATH=$PATH" certbot --apache`

5. Let's Encrypt offers certificates with 90 lifetimes. We recommend that subscribers renew every 60 days. 
`sudo env "PATH=$PATH" certbot renew`