# Install Prerequisites
## Install tasksel to install the LAMP Stack.

`sudo apt install tasksel`

`sudo tasksel install lamp-server`

Enter the prompt for a MySQL root password. See the steps below for Apache configurations, creating a virtual host, and installation of PHP modules for WordPress installation.

For a more in-depth instructions to install LAMP, [see this tutorial.](https://www.linode.com/docs/web-servers/lamp/install-lamp-stack-on-ubuntu-18-04/).

 Install git.

`sudo apt install git`

 Add your user to the www-data group

`sudo user mod -a -G www-data USERNAME`

***
## SSH into your server to install the things

Navigate to the www directory

`cd /var/www`

Clone the repo into the html directory

`git clone https://github.com/betamax2021/Muximux2.git html`

Set the ownership and permissions

`sudo chown www-data:www-data -R html`

`sudo chmod 644 -R html`

Navigate to local Ip

`http://192.168.1.x/`

`http://10.0.0.x/`



