http://www.dev-metal.com/enable-mod_rewrite-ubuntu-14-04-lts/

sudo a2enmod rewrite

sudo vi /etc/apache2/sites-available/000-default.conf

<Directory "/var/www/html">
    AllowOverride All
</Directory>

sudo /etc/init.d/apache2 force-reload