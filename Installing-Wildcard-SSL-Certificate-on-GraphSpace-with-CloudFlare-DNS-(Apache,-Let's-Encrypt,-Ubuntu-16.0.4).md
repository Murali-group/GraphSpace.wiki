GraphSpace is using Apache Web Server on Ubuntu 16.0.4. We install Wildcard SSL certificate from [Let's Encrypt](https://letsencrypt.org/) Certificate Authority (CA). 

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
3. Activate the environment:
`source ./certbot/venv/bin/activate`
4. Create cloudflare credential file:
```
mkdir /etc/letsencrypt/.secrets
sudo vim /etc/letsencrypt/.secrets/graphspace.org.ini
```
And add the required credential inside the file:
```
# CloudFlare API key information
dns_cloudflare_api_key = xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
dns_cloudflare_email = graphspace@vt.edu
```
5. Edit the default cli.ini file of letsencrypt:
`sudo vim /etc/letsencrypt/cli.ini`. Add the following codes to it:
```
# Let's Encrypt site-wide configuration
dns-cloudflare-credentials = /etc/letsencrypt/domain.tld.ini
# Use the ACME v2 staging URI for testing things
#server = https://acme-staging-v02.api.letsencrypt.org/directory
# Production ACME v2 API endpoint
server = https://acme-v02.api.letsencrypt.org/directory
```
6. Create new SSL certificates:
```
sudo env "PATH=$PATH" certbot certonly --dns-cloudflare --agree-tos --dns-cloudflare-propagation-seconds 60 -d graphspace.org -d *.graphspace.org
```
7. Let's Encrypt offers certificates with 90 lifetimes. We recommend that subscribers renew every 60 days. 
`sudo env "PATH=$PATH" certbot renew`