We install SSL certificate on GraphSpace from [Let's Encrypt](https://letsencrypt.org/) Certificate Authority (CA). 

1. Add virtual host file of GraphSpace domain by copying the default virtual host file called `000-default.conf`:
   `sudo cp /etc/apache2/sites-available/000-default.conf /etc/apache2/sites-available/example.com.conf`
2.