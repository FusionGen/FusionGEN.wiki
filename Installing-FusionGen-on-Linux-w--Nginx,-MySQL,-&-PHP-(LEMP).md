# FusionGen + LEMP = ❤️ 
Installing FusionGen on a LEMP stack is extremely easy and only takes 6 simple steps. 
 
##### What this guide covers (and doesn't)
This guide will not cover installing LEMP on your machine or other aspects other than setting up FusionGen to work on a LEMP Stack and assumes you have all the necessary applications and modules.
 
This guide also assumes that you, as the end user, know basic Linux functions and commands. 

#### What is LEMP?
LEMP is a variation of the ubiquitous LAMP stack used for developing and deploying web applications. Traditionally, LAMP consists of Linux, Apache, MySQL, and PHP. Due to its modular nature, the components can easily be swapped out. With LEMP, Apache is replaced with the lightweight yet powerful Nginx. We use the abbreviation LEMP due to the pronunciation for Nginx: Engine-X (en-juhn-ecks). 

## Set Up Guide

#### Step-by-Step Directions
1. Setup Nginx server settings *(see below for recipe)*
    * *path example /etc/nginx/conf.d/*  
2. Clone the [Repository][fgen_repo]

3. Change ownership settings of files to include the group of Nginx *(This may require elevated privileges)*.
    * `chown -R {user}:{group} {FusionGen Directory}`
    * Example: *chown -R jiinx:www-data /var/www/fgen*
4. Change persmissions on directory to allow group write
    * `chmod -R {fusionGEN Directory} 775`
    * Example: *chmod -R /var/www/fgen 775*
5. Using your web browser head to your FQDN and run the installer
    * http://example.com/install
6. Set $config['base_url'] with FQDN (application/config/config.php)
    * Example: *config['base_url'] =  'http://example.com/';*


#### Nginx recipe for FusionGEN
     server {
        listen 80;
        server_name {FQDN};
        root {/this/is/your/directory};
        # Common location example /var/www/html/
        
        index index.html index.php;

        location / {
                index index.html index.php;
                try_files $uri $uri/ /index.php;
                expires 30d;
        }

        location ~ \.php$ {
                try_files $uri =404;
                include /etc/nginx/fastcgi.conf;
                fastcgi_pass unix:/run/php/php7.0-fpm.sock;
        }

        location ~ \.tpl$ {
                deny all;
        }

        location ~ (\.(bak|config|dist|fla|inc|ini|log|psd|sh|sql|swp)|~)$ {
                deny all;
        }
    } 
*NOTE: This is a basic recipe for general use; your needs may vary*


[//]: # 

   [fgen_repo]: <https://github.com/fusiongen/fusiongen>