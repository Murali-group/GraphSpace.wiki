GraphSpace is using Apache Web Server on Ubuntu 16.0.4. We install SSL certificate from [Let's Encrypt](https://letsencrypt.org/) Certificate Authority (CA). 

1. Follow below comments to install the let's encrypt client:

'sudo add-apt-repository ppa:certbot/certbot'
'sudo apt-get update'
'sudo apt-get install python-certbot-apache'

2. Add virtual host file (Example:graphspace.org.conf) of the domain (Example: www.graphspace.com) by copying the default virtual host file called 000-default.conf:
   `sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/graphspace.org.conf`
3. Open the virtual host file: `sudo vim /etc/apache2/sites-available/graphspace.org.conf`
4. Edit the virtual host file as this:
'''
 <VirtualHost *:80>
    ServerAdmin admin@graphspace.org  #The email that site administrator can receive emails through
    ServerName graphspace.org         #The base domain
    ServerAlias www.graphspace.org    #The domain name with subdomain
    DocumentRoot /home/ubuntu/GraphSpace #The directory of your website or web app
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
'''
5. Use the `a2ensite` tool to enable the site: `sudo a2ensite graphspace.org.conf`
6. Disable the default site defined in `000-default.conf`: `sudo a2dissite 000-default.conf`
7. Restart Apache to make these changes take effect: `sudo service apache2 restart`
8. Set up the SSL certificate: `sudo certbot --apache -d www.graphspace.org`. Now you can download the certificate files at `/etc/letsencrypt/live`, and verify the status of SSL certificate from `https://www.ssllabs.com/ssltest/analyze.html?d=www.graphspace.org&latest`.
9. Make SSL auto-renew: `sudo certbot renew --dry-run'.

Because let's encrypt does not support wildcard certificate yet, we need to repeat the steps 2-9 to security any subdomain.

