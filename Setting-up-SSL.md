Activate SSL:

`sudo a2enmod ssl`

Restart the server:

`sudo service apache2 restart`

Create a self signed certificate:

`sudo mkdir /etc/apache2/ssl`

`sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/apache.key -out /etc/apache2/ssl/apache.crt`

And to finish is create a virtualhost to configure apache to use SSL.

Remember to activate the conf

`sudo a2ensite default-ssl.conf`

`sudo service apache2 restart`

In some cases, or however you use the box file system, you may need to change the directory

`sudo nano /etc/apache2/sites-enabled/default-ssl.conf`
